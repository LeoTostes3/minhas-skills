# Concorrência e assincronia

Guia transversal para revisar **código que roda ao mesmo tempo que outro código**: chamadas assíncronas, tarefas em paralelo, *workers* em segundo plano, consumidores de fila, *timers*, *cache* compartilhado e fluxos RxJS. O problema típico não aparece no teste nem na máquina do autor: aparece com dois usuários, dois *pods* ou uma resposta lenta. Baseia-se em *Concurrency in C#* (Stephen Cleary), *Release It!* (Michael Nygard), na documentação de assincronia e de *hosted services* do .NET e na documentação do RxJS.

**Regra de ouro:** para cada trecho concorrente do diff, pergunte **"e se isto rodar duas vezes ao mesmo tempo, ou fora de ordem, ou nunca terminar?"**. Aponte apenas o que o diff introduz ou piora; siga o mecanismo que o projeto já usa (`SemaphoreSlim`, `ConcurrentDictionary`, sinal entre *workers*, operador RxJS).

Este guia é o **ponto de encontro** do tema. Itens que já têm dono ficam lá, e aqui aparecem só como remissão:

| Tema | Guia dono |
|---|---|
| `.Result`/`.Wait()`, `async void`, `ConfigureAwait`, `DbContext` em paralelo | `csharp-dotnet.md` (seção 1) |
| Operadores RxJS (`switchMap`, `exhaustMap`, `forkJoin`), `subscribe` aninhado | `angular.md` e `typescript.md` |
| Verificar e depois usar (TOCTOU), duplo envio, atualização perdida | `bugs-comuns.md` (seção 5) e `banco-de-dados.md` (seção 4) |
| Assinatura, *timer* e `CancellationTokenSource` não liberados | `memoria-e-gc.md` |
| Chamadas sequenciais que poderiam ser paralelas, *polling* | `desempenho.md` |
| Idempotência, *dead-letter* e ordem na mensageria | `contratos-de-api.md` |

### Resumo de severidade

| Severidade | Quando |
|---|---|
| 🔴 bloqueante | Estado compartilhado mutável sem proteção em código que roda em paralelo (coleção comum em *singleton*/`static` gravada por várias requisições) **em regra de negócio**; tarefa disparada sem `await` dentro da requisição que usa objeto de escopo (`DbContext`, usuário) e pode rodar depois de ele ser descartado; *worker* cujo laço morre na primeira exceção e para a integração em silêncio; paralelismo sem limite contra banco ou API externa em volume (derruba o vizinho) |
| 🟡 importante | Operação de rede sem *timeout*; `CancellationToken` recebido e não repassado em fluxo longo novo; `lock` com chamada lenta ou `await` simulado dentro; inicialização ou renovação de *cache* sem trava (vários recarregam juntos); `Task.WhenAll`/`forkJoin` sem tratar falha parcial; *retry* sem limite ou sem espera crescente; *job* que pode rodar em duas instâncias ao mesmo tempo sem proteção |
| 🟢 nit | Nome que esconde que o método é assíncrono (fora do padrão do projeto); `Task.Run` para embrulhar código já assíncrono; trava declarada mas mais larga que o necessário |
| 💡 sugestão | Concorrência estruturada (grupo de tarefas com cancelamento comum); canal ou fila interna em vez de lista com trava; política de resiliência centralizada |

---

## 0. Antes de apontar: descubra o modelo de execução do projeto

| O que descobrir | Onde olhar | Por que muda o parecer |
|---|---|---|
| **Onde há concorrência real** | API (várias requisições ao mesmo tempo), *workers* (`BackgroundService`, `IHostedService`), consumidores de fila, *jobs* agendados, SPA (vários fluxos assíncronos na mesma tela) | Código que só roda numa requisição isolada não tem disputa de memória; o mesmo código num *singleton* tem |
| **Instâncias** | Quantos *pods*, réplicas ou servidores; *web farm* no IIS | Trava em memória (`lock`, `SemaphoreSlim`) protege **uma** instância; entre instâncias, só banco, fila ou *lock* distribuído |
| **Tempo de vida na DI** | `AddSingleton`, `AddScoped`, `static`, `providedIn: 'root'` | *Singleton* e `static` são compartilhados entre requisições: todo campo mutável ali é suspeito |
| **Mecanismos já usados** | `SemaphoreSlim` em serviço de *token*, `ConcurrentDictionary`, sinal entre *workers*, `MaxConcurrentCalls` no consumidor, Polly, operadores RxJS | Peça o mecanismo do projeto, não um novo |
| **Padrão de *worker*** | Laço com `stoppingToken`, `try/catch` por rodada, escopo criado por rodada (`CreateScope`) | Define o que é desvio: *worker* novo sem o padrão do vizinho é 🟡 ou 🔴 |
| **Ordem exigida** | Consumidor com concorrência 1 por exigência de ordem; regra que depende de sequência | Paralelizar o que precisa de ordem é bug, não otimização |
| **Resiliência** | *Timeout* configurado no `HttpClient`, política de *retry*, *circuit breaker* | Sem padrão no projeto, *timeout* ausente em integração nova é 🟡 |

---

## 1. Estado compartilhado

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Coleção comum gravada em paralelo** | `Dictionary`, `List`, `HashSet` em campo `static` ou de *singleton* com `Add`/`Remove`/indexador fora de trava | `ConcurrentDictionary` (`GetOrAdd`, `AddOrUpdate`), coleção imutável trocada por inteiro, ou trava | 🔴 em regra de negócio; 🟡 em *cache* auxiliar |
| **Campo por requisição em serviço compartilhado** | *Singleton* que guarda usuário, filtro ou resultado da requisição atual em campo | Passar por parâmetro ou mudar o tempo de vida para *scoped* | 🔴 (uma requisição vê dado da outra) |
| **Lista estática só de leitura** | `static readonly` preenchida na carga e nunca alterada | Não é achado; no máximo 🟢 pedindo `IReadOnlyList`/`ReadOnlyDictionary` | — |
| **Inicialização preguiçosa** | `if (_valor == null) _valor = Carregar();` em código compartilhado | `Lazy<T>`, inicialização na carga, ou verificação dupla com trava | 🟡 |
| **Estado de tela compartilhado** | Serviço `providedIn: 'root'` guardando filtro ou seleção de uma tela, lido por outra | Estado local da tela ou fluxo explícito (`BehaviorSubject`) com dono claro | 🟡 se uma tela sobrescreve a outra |

## 2. Travas e sincronização

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **`lock` com trabalho lento dentro** | Chamada de rede, banco ou arquivo dentro do `lock` | Trazer o dado antes e travar só a troca de estado | 🟡 |
| **`lock` em código assíncrono** | Tentativa de `await` dentro de `lock` (o compilador recusa) contornada com `.Result` | `SemaphoreSlim.WaitAsync` com `Release` no `finally` | 🟡 (🔴 se o contorno bloqueia thread em caminho quente) |
| **Trava sem `finally`** | `WaitAsync()` seguido de código que pode lançar antes do `Release()` | `try/finally` sempre | 🔴 (a próxima chamada espera para sempre) |
| **Objeto da trava errado** | `lock (this)`, `lock` em `string` ou em objeto público; um `SemaphoreSlim` novo por chamada | Campo privado e dedicado, criado uma vez | 🟡 |
| **Ordem de travas diferente** | Dois fluxos que pegam as travas A e B em ordens opostas | Ordem fixa ou uma trava só | 🟡 (*deadlock*) |
| **Trava em memória para regra entre instâncias** | `lock`/`SemaphoreSlim` "garantindo" que só um processa o registro, com mais de uma instância | Restrição no banco, `UPDATE ... WHERE` condicional, *lease* ou fila | 🔴 quando a regra é crítica (ver `banco-de-dados.md`) |
| ***Cache* renovado por todos ao mesmo tempo** | *Token* ou configuração vencida e várias requisições recarregando juntas | Trava com verificação dupla (ver o padrão de serviço de *token* do projeto), margem antes do vencimento | 🟡 |

## 3. Tarefas, paralelismo e limites

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Disparar e esquecer** | `_ = FazerAsync()`, `Task.Run(...)` sem `await`, `subscribe` sem tratar erro, dentro da requisição | `await`; se precisa sobreviver à requisição, fila ou *worker* com escopo próprio | 🔴 se usa objeto de escopo ou se a falha some; 🟡 nos demais |
| **Paralelismo sem limite** | `Task.WhenAll(lista.Select(...))`, `Parallel.ForEach`, `forkJoin`/`Promise.all` sobre lista de tamanho variável chamando banco ou API | Lotes, `SemaphoreSlim` com limite, `Parallel.ForEachAsync` com `MaxDegreeOfParallelism`, `mergeMap(…, n)` | 🟡; 🔴 em volume contra sistema externo |
| **Falha parcial ignorada** | `Task.WhenAll` em que uma falha esconde o resultado das outras; `forkJoin` que cancela tudo na primeira falha | Tratar por item e consolidar sucesso e falha; `catchError` por item | 🟡 |
| **`Task.Run` em servidor** | Código assíncrono embrulhado em `Task.Run` dentro da API | Chamar direto com `await`; `Task.Run` só para CPU pesada fora do caminho da requisição | 🟢 (🟡 em volume) |
| **`Parallel.For` com I/O** | `Parallel.ForEach` chamando métodos assíncronos com `.Result` | `Parallel.ForEachAsync` ou lotes com `Task.WhenAll` | 🟡 |
| **Paralelizar o que tem ordem** | Processamento sequencial por exigência (saldo, numeração, eventos por entidade) trocado por paralelo | Manter sequencial ou particionar por entidade | 🔴 se a ordem é regra |

## 4. Cancelamento e *timeout*

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Chamada externa sem *timeout*** | `HttpClient` novo sem `Timeout` e sem política; consulta longa sem `CommandTimeout` | *Timeout* explícito coerente com o chamador | 🟡 |
| ***Token* recebido e não repassado** | Método recebe `CancellationToken` e chama banco/HTTP sem ele | Repassar até a ponta | 🟡 em fluxo longo novo; 🟢 nos demais (ver `csharp-dotnet.md`) |
| **Cancelamento tratado como erro** | `OperationCanceledException` logada como falha ou devolvendo 500 quando o cliente desistiu | Filtro `when (token.IsCancellationRequested)` e saída silenciosa | 🟢 |
| **Fluxo de tela que não cancela** | Requisição ou *timer* que continua depois que o usuário saiu da tela ou trocou o filtro | `switchMap`, `takeUntil`/`unsubscribe` no `ngOnDestroy` (ver `angular.md`) | 🟡 |
| ***Retry* sem freio** | Repetição imediata, infinita ou sobre erro que não é transitório (400, regra de negócio) | Limite, espera crescente com variação aleatória, só para erros transitórios e operações idempotentes | 🟡 (🔴 se repete gravação não idempotente) |

## 5. *Workers*, *jobs* e consumidores de fila

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Laço que morre na primeira exceção** | `ExecuteAsync` sem `try/catch` por rodada | `try/catch` por rodada com log e espera antes de tentar de novo | 🔴 (o processo segue vivo e a integração para em silêncio) |
| **Escopo da DI no *worker*** | *Worker* (*singleton*) recebendo serviço *scoped* ou `DbContext` no construtor | `IServiceScopeFactory.CreateScope()` por rodada ou por item | 🔴 |
| **Parada ignorada** | Laço sem `stoppingToken`, `Task.Delay` sem *token* | Repassar o `stoppingToken` em esperas e chamadas | 🟡 |
| **Execução duplicada** | *Job* agendado em várias instâncias, ou rodada nova começando antes da anterior terminar | Trava no banco, *lease*, item "em processamento" com dono e prazo, rotina de recuperação de itens presos | 🟡 (🔴 se gera efeito duplicado) |
| **Item preso** | Registro marcado "em processamento" que nunca volta quando o processo cai | Prazo de expiração e rotina que devolve o item à fila | 🟡 |
| **Concorrência do consumidor** | `MaxConcurrentCalls`/`PrefetchCount` alterado sem olhar ordem e idempotência | Justificar no PR; manter 1 onde a ordem importa | 🟡 |

## 6. Assincronia no navegador

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Resposta fora de ordem** | Busca ou filtro que dispara a cada mudança sem descartar a anterior | `switchMap` ou descarte por identificador (ver `typescript.md`) | 🟡 |
| ***Timer* duplicado** | `setInterval`/`interval` iniciado a cada `ngOnInit` ou a cada clique sem limpar o anterior | Guardar e limpar; um único fluxo por tela | 🟡 |
| **Estado lido antes da resposta** | Código após o `subscribe` que usa o dado que só chega no *callback* | Mover para dentro do fluxo ou encadear | 🔴 se grava ou decide com o dado errado |
| **Duas abas ou janelas** | `localStorage`/`sessionStorage` usado como fonte da verdade entre abas | Reler do servidor; não confiar no armazenamento local para regra | 🟡 |

---

## 7. O que não apontar

- `ConfigureAwait(false)` ausente em código de aplicação ASP.NET Core.
- `static readonly` de consulta (tabela fixa de valores) preenchido uma vez.
- Código sequencial que poderia ser paralelo, quando o volume é pequeno ou a ordem importa (no máximo 💡, em `desempenho.md`).
- Falta de `CancellationToken` em toda a base, quando o projeto não adota: aponte só em fluxo longo novo.
- Mecanismo de concorrência sofisticado (canais, atores) como exigência, se o problema se resolve com o que o projeto já usa.

## 8. Calibragem em projeto legado

Bases antigas misturam código síncrono e assíncrono, usam `.Result` em centenas de pontos, mantêm listas `static` de apoio e têm consumidores de fila escritos antes dos *hosted services*.

- **Padrão perigoso copiado** (`.Result` novo, coleção `static` gravada por requisição): aponte no trecho novo; o legado vai para tarefa separada.
- **Workers novos** seguem o padrão mais recente do projeto (escopo por rodada, `try/catch` por rodada, `stoppingToken`): desvio é 🟡 ou 🔴, mesmo com *workers* antigos fora do padrão.
- **Concorrência entre instâncias:** se o projeto roda numa instância só, registre o risco como 💡 em vez de 🔴, citando o que muda ao escalar.

---

## Perguntas úteis para o PR

- E se isto rodar duas vezes ao mesmo tempo? E em duas instâncias?
- Este campo é lido e gravado por mais de uma requisição?
- O que acontece se a chamada externa demorar dois minutos ou nunca responder?
- Se uma das tarefas paralelas falhar, o que acontece com as outras e com o usuário?
- Quantas chamadas simultâneas esta lista pode gerar no pior caso?
- Se o processo cair no meio, o item fica preso ou é reprocessado?
- A ordem importa aqui?

## Como apontar no parecer

```
🔴 [bloqueante] src/Servicos/ServicoCotacao.cs:31-48
Estado compartilhado sem proteção: o serviço é registrado como singleton e guarda as
cotações num `Dictionary` que é gravado por todas as requisições. Duas gravações ao
mesmo tempo podem corromper o dicionário ou lançar exceção. Sugestão:
`ConcurrentDictionary.GetOrAdd`, ou mover o cache para o `IMemoryCache` do projeto.

🔴 [bloqueante] src/Workers/WorkerExportacao.cs:40-62
Laço do worker sem tratamento por rodada: a primeira exceção encerra o
`ExecuteAsync`, o processo continua no ar e a exportação para sem alerta. Sugestão:
`try/catch` dentro do `while`, com log e espera antes da próxima rodada, como no
worker de importação do projeto.

🟡 [importante] src/Servicos/ServicoNotificacao.cs:77
Paralelismo sem limite: `Task.WhenAll` dispara uma chamada à API de e-mail por
destinatário, e a lista pode ter milhares de itens. Sugestão: lotes de 20 com
`SemaphoreSlim` ou `Parallel.ForEachAsync` com `MaxDegreeOfParallelism`.

🟡 [importante] src/app/relatorio/relatorio.component.ts:54-60
Timer duplicado: `setInterval` é criado em cada troca de filtro sem limpar o anterior;
depois de algumas trocas, a tela faz várias consultas por ciclo. Sugestão: um único
`interval` com `switchMap`, encerrado no `ngOnDestroy`.
```

---

## Referências

- Stephen Cleary, *Concurrency in C# Cookbook* (2.ª ed., 2019), e os artigos do autor sobre `async`/`await` e *deadlocks*.
- Michael Nygard, *Release It!* (2.ª ed., 2018): *timeouts*, *bulkheads*, *circuit breaker*, *retry* com espera crescente.
- Microsoft: documentação de programação assíncrona em C#, `BackgroundService` e *hosted services*, `Parallel.ForEachAsync`, `HttpClient` e resiliência (Polly).
- RxJS: documentação dos operadores de achatamento (`switchMap`, `concatMap`, `mergeMap`, `exhaustMap`) e de cancelamento.
- Brian Goetz et al., *Java Concurrency in Practice* (2006): conceitos de segurança de threads independentes de linguagem.
