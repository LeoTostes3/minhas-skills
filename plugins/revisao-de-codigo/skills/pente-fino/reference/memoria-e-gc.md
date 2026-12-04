# Memória e Garbage Collection

Aprofundamento de `desempenho.md` (seção "Memória e recursos"). Foco em **vazamentos, retenção indevida, recursos não liberados e pressão sobre o coletor de lixo**, em .NET e em JavaScript/Angular.

**Regra de ouro:** o coletor de lixo libera o que **não é mais alcançável**. Um "vazamento" quase sempre é uma **referência esquecida** que mantém vivo um objeto que deveria morrer. Só aponte quando conseguir descrever **a cadeia de retenção** ("o `document` guarda o manipulador, que guarda o componente") ou o recurso que não é devolvido. Para alocação sem sinal de problema, peça medição em vez de exigir a mudança.

**Severidade de referência (resumo):** 🔴 vazamento em caminho comum (tela aberta e fechada muitas vezes, requisição frequente), recurso do sistema não liberado (conexão, *socket*, arquivo), retenção que causa **efeito funcional** (ação repetida, chamada HTTP duplicada, dado de outro usuário); 🟡 retenção provável ou alocação evitável em caminho quente; 🟢 micro-otimização ou risco em caminho raro; 💡 melhoria que depende de medição.

---

## 0. Antes de apontar: descubra o contexto

| Pergunta | Por que muda a severidade |
|---|---|
| **Quanto tempo o processo vive?** (SPA aberta o dia todo, servidor que recicla o *pool* toda noite, função de curta duração) | Vazamento pequeno vira grande em processo longo; reciclagem frequente **mascara** o problema, mas não o resolve |
| **A tela é aberta e fechada muitas vezes?** | Cada abertura acumula o que não foi liberado |
| **A fonte termina sozinha?** (ver tabela da seção 2) | Assinatura de fonte que completa sozinha é baixo risco |
| **Onde o ouvinte está pendurado?** (elemento do próprio componente x `document`/`window`/serviço *root*) | Elemento removido leva o ouvinte junto; `document` e `window` vivem para sempre |
| **Qual é o padrão de limpeza do projeto?** (`Subscription` + `unsubscribe`, `takeUntil`, `takeUntilDestroyed`, `async` pipe, *decorator*, `using`) | Sugerir a forma que o projeto já usa |
| **Quantas instâncias do servidor?** | Cache e estado estático são por instância |

### Modelo mental: quem segura quem

O coletor parte das **raízes** e mantém vivo tudo o que elas alcançam. Raízes comuns:

- **.NET:** campos `static`, serviços `Singleton`, eventos de objetos de vida longa, *timers* ativos, tarefas em execução, *handles* nativos.
- **Navegador:** `window`, `document`, variáveis globais, serviços `providedIn: 'root'`, *timers* ativos, ouvintes registrados em `document`/`window`, *closures* guardadas por qualquer um desses.

Um vazamento é **um caminho de uma raiz até um objeto que deveria ter morrido**. O comentário fica útil quando nomeia esse caminho.

---

## 1. .NET

### Recursos descartáveis
- **`IDisposable` sem `using`/`await using`:** conexões, `SqlConnection`/`IDbConnection` do Dapper, `Stream`, `StreamReader`, `HttpResponseMessage`, `CancellationTokenSource`, `Timer`. Conferir a liberação **também no caminho de erro**.
- **`HttpClient` criado por chamada** (`new HttpClient()` com `Dispose` a cada uso, ou `BaseAddress` redefinido por chamada): esgota *sockets* sob carga. Usar `IHttpClientFactory`/*typed client*. **Não** envolver em `using` um `HttpClient` injetado pela *factory*.
- **Padrão `Dispose`:** classe que guarda recurso descartável deve implementar `IDisposable`, e quem a cria deve descartá-la.
- **Finalizador (`~Classe`)** só para recurso **não gerenciado** próprio; custa caro ao coletor. Quando existe, padrão completo com `GC.SuppressFinalize`.
- **`GC.Collect()` manual:** quase sempre errado; pedir justificativa e medição.

### Retenção por referência
- **Campos `static` mutáveis** (listas, dicionários, caches caseiros) que crescem sem limite. **Atenção ao falso positivo:** método `static` que **devolve** uma lista não guarda nada; só campo `static` retém.
- **Eventos sem `-=`:** o publicador de vida longa mantém o assinante vivo.
- **Tempo de vida errado na DI:** `Singleton` que captura `Scoped` (por exemplo um `DbContext`) mantém o contexto e tudo o que ele rastreou vivos para sempre, além de causar erro de concorrência. Em projeto com validação de escopo desligada, o erro não aparece na inicialização.
- **Cache em memória** (`IMemoryCache` ou dicionário) sem expiração **ou** sem limite de tamanho (`SizeLimit`/`SetSize`): com chaves que variam (por usuário, por filtro), cresce sem teto.
- ***Closures* (lambdas)** que capturam objetos grandes ou `this` e vão para estruturas de vida longa (eventos, caches, tarefas em segundo plano).
- **Tarefa em segundo plano** que guarda referência ao contexto da requisição (`HttpContext`, serviços `Scoped`).
- **`DbContext` de vida longa** ou com rastreamento de milhares de entidades: usar `AsNoTracking` e contexto curto.

### Pressão sobre o coletor
- **Alocação em laço quente:** objetos pequenos em milhões de iterações; considerar reaproveitar, `Span<T>`, `ArrayPool<T>`.
- **Concatenação de texto em laço** (`+=`): `StringBuilder` ou `string.Join`. Em montagem de SQL com meia dúzia de condições, o custo é desprezível (a preocupação ali é **injeção**, ver `seguranca.md`).
- ***Boxing*** de valores em caminho quente; LINQ que cria listas intermediárias e `ToList()` desnecessário.
- **Large Object Heap:** arrays e textos acima de ~85 KB criados e descartados com frequência fragmentam a memória; reaproveitar *buffers*.
- **Leitura completa** de arquivo ou resposta grande (`ReadAsStringAsync`, `MemoryStream` inteiro, `ToList()` de milhões de linhas): processar em fluxo (*stream*) e em partes.

## 2. JavaScript, TypeScript e Angular

### Assinaturas: a fonte termina sozinha?

| Fonte | Completa sozinha? | Risco se não cancelar |
|---|---|---|
| `HttpClient` (GET, POST...) | Sim, após a resposta | Baixo; mas a resposta pode chegar com a tela já destruída |
| `of`, `from`, `timer(n)` | Sim | Baixo |
| `interval`, `timer(n, m)` | **Não** | 🔴 roda para sempre |
| `fromEvent`, `valueChanges`, `statusChanges` | **Não** | 🟡/🔴 conforme a vida do emissor |
| `ActivatedRoute.params`, `Router.events` | Rota: o Angular encerra; `Router.events`: **não** | `Router.events` 🔴 |
| `Subject`/`BehaviorSubject` de serviço *root*, *store* | **Não** | 🔴 o serviço guarda o componente |

- **Cancelar com o padrão do projeto:** `Subscription` + `unsubscribe()` no `ngOnDestroy`, `takeUntil`, `takeUntilDestroyed` (16+), `async` pipe ou *decorator*.
- **Dependência de limpeza declarada e não usada** (biblioteca de auto-cancelamento no `package.json` sem nenhum uso): decidir um padrão e remover o resto.

### Ouvintes de evento
- **`addEventListener`/`$(...).on(...)` em `document`, `window` ou `body`** sem `removeEventListener`/`.off` no `ngOnDestroy`: 🔴. O manipulador e o componente ficam presos à raiz, e **cada abertura da tela acrescenta mais um**: o clique passa a executar a ação várias vezes.
- **Ouvinte em elemento do próprio componente:** é removido com o elemento; risco baixo.
- **Preferir as APIs do Angular** (`@HostListener`, `Renderer2.listen`, que devolve a função de remoção, ou `fromEvent` com cancelamento).
- **Plugins de DOM** (calendário, gráfico, editor, *datepicker* jQuery): chamar o `destroy` do plugin ao sair da tela; ouvintes delegados do plugin também precisam de `.off`.

### Temporizadores e observadores
- **`setInterval`** sem `clearInterval`: 🔴.
- **`setTimeout`** curto e único: baixo risco; **`setTimeout` recursivo** (atualização automática) sem parada: 🔴.
- **`ResizeObserver`, `IntersectionObserver`, `MutationObserver`** sem `disconnect`.
- **`requestAnimationFrame`** em laço sem cancelamento.

### Retenção
- **Variáveis globais, `window.x`, `sessionStorage`/`localStorage`** usados como depósito que cresce.
- **Serviço `providedIn: 'root'`** guardando listas, componentes ou *callbacks* de telas já fechadas.
- **Referências a elementos do DOM removidos** (`ElementRef` ou `querySelector` guardados em serviço): DOM "descolado" (*detached*) que não é coletado.
- **Modais e componentes dinâmicos** sem `close()`/`ComponentRef.destroy()`.
- **Listas que só crescem** (log em memória, histórico de mensagens, *cache* de páginas já visitadas).
- **Mapas usados como cache de objetos:** considerar `WeakMap` quando a chave é um objeto.
- **`URL.createObjectURL`** sem `URL.revokeObjectURL`.

### Pressão sobre o navegador
- **Listas grandes** sem `trackBy`/`track`, virtualização ou paginação.
- **Cópias profundas repetidas** (`JSON.parse(JSON.stringify())`, `structuredClone`) em laço ou a cada ciclo de detecção.
- **Funções no template** que alocam objetos ou listas a cada ciclo.
- **Arquivos grandes** lidos inteiros (`FileReader`, `Blob`, planilhas).

## 3. Como confirmar (e como pedir a prova)

### Navegador
1. Abrir a tela, fechá-la e repetir 10 a 20 vezes.
2. **DevTools → Memory → Heap snapshot** antes e depois; comparar (*Comparison*): instâncias do componente que deveriam ser zero, nós *Detached*, número de `EventListener`.
3. **DevTools → Performance monitor:** *JS heap size*, *DOM Nodes* e *JS event listeners* subindo a cada abertura.
4. No console: `getEventListeners(document)` mostra os manipuladores acumulados.

### .NET
- `dotnet-counters monitor` (tamanho do *heap*, coletas da geração 2, *threads*, conexões).
- `dotnet-gcdump`/`dotnet-dump` para ver **quem segura** os objetos.
- Métricas de memória do APM e **frequência de reciclagem** do *pool* do IIS (reciclagem por memória é sintoma).

### No comentário
- Nomear **a cadeia de retenção** e o **cenário observável** ("após abrir e fechar a agenda 20 vezes, o clique dispara 20 vezes").
- Quando houver dúvida, pedir o *snapshot* antes e depois, em vez de afirmar.

## 4. O que não apontar

- `subscribe` de **HTTP** que completa sozinho, quando a tela não depende da resposta após destruída (no máximo 🟢; 🟡 se a resposta atualiza estado de tela já fechada).
- Ouvinte em elemento do **próprio** componente, removido junto com ele.
- **Método** `static` que devolve lista (não é estado).
- `+=` em texto curto, fora de laço grande.
- Micro-alocação sem medição (LINQ x laço, `var`, *records*).
- `using` em `HttpClient` **injetado**: não acrescentar (a *factory* gerencia o ciclo de vida).

## 5. Calibragem em projeto legado

Bases antigas têm centenas de `subscribe` sem cancelamento e ouvintes nunca removidos. Se o revisor comentar tudo, o parecer vira ruído.

- Apontar o que o diff **introduz**: assinatura nova de fonte que **não completa** sozinha, ouvinte novo em `document`/`window`, temporizador novo, cache novo sem limite.
- Agrupar as ocorrências do mesmo arquivo em **um** comentário.
- Sugerir **um padrão único** de limpeza para o projeto (e a remoção da dependência sem uso) como **tarefa separada**.
- **Vazamento com efeito funcional** (clique repetido, chamada duplicada, dado de outro usuário) vale mesmo no legado, se o PR toca a tela.

---

## Perguntas úteis para o PR

- Quem mais guarda uma referência a este objeto depois que a tela ou a requisição termina?
- Esta fonte termina sozinha? Se não, onde a assinatura é encerrada?
- Este ouvinte está em `document`/`window`? Onde é removido? O que acontece na segunda abertura da tela?
- Este recurso descartável é liberado também quando acontece um erro?
- Este cache tem limite de tamanho **e** de validade? A chave varia por usuário ou filtro?
- Este serviço tem o tempo de vida certo para o que ele guarda?

## Como apontar no parecer

```
🔴 [bloqueante] src/app/agenda/agenda.component.ts:158, 687
Ouvintes acumulados: `$(document).on('click', ...)` e `$('div.scroller').on('scroll', ...)`
são registrados ao abrir a tela e nunca removidos. O `document` passa a segurar o componente
antigo e, a cada nova abertura, mais um manipulador é somado: depois de três visitas, o
clique executa a ação três vezes. Sugestão: remover com `.off(...)` (de preferência com
*namespace*, como `click.agenda`) no `ngOnDestroy`, junto com o `destroy` do plugin.

🟡 [importante] src/app/cadastro/cadastro.component.ts:120, 134, 151
Assinaturas sem encerramento: três `valueChanges` são assinados no `ngOnInit` e não são
cancelados; o formulário e o componente continuam reagindo após a saída da tela. Sugestão:
guardar as `Subscription` e cancelá-las no `ngOnDestroy` (ou `takeUntil`, conforme o
padrão do projeto).

🟡 [importante] src/Infrastructure/DependencyInjection.cs:42
Tempo de vida capturado: `ServicoCatalogo` é registrado como `Singleton`, mas recebe o
`DbContext` (`Scoped`). O mesmo contexto passa a ser compartilhado entre requisições,
acumula entidades rastreadas e não é *thread-safe*. Sugestão: registrar como `Scoped`, ou
injetar `IServiceScopeFactory` e criar o escopo por operação.

🟢 [nit] src/Domain/Services/ServicoRelatorio.cs:88
Cache sem limite de tamanho: `IMemoryCache` com chave por filtro e só expiração absoluta.
Com muitos filtros diferentes, cresce até expirar. Sugestão: definir `SizeLimit` e `Size`
por entrada, ou restringir as chaves cacheadas.
```
