# Desempenho

Guia para identificar **riscos evidentes de desempenho** no diff: o que escala mal com o volume de dados, multiplica idas ao banco ou à rede, prende recursos ou pesa no carregamento da tela. **Não é auditoria de performance:** sem medição, não exija otimização fina.

**Regra de ouro:** aponte o que é **claramente** ineficiente ou **escala mal** e descreva o custo em números ("com 200 itens, são 200 consultas"). Para ganho incerto, **peça a medição** em vez de exigir a mudança. Otimização prematura também é um problema (ver `antipadroes.md`).

**Severidade de referência (resumo):** 🔴 cresce com o volume em caminho quente (consulta ou chamada por item, resultado sem limite), vazamento, bloqueio de threads sob carga, operação que pode derrubar o serviço; 🟡 ineficiência clara com solução simples, ou risco em caminho frio com volume realista; 🟢 melhoria opcional; 💡 otimização que depende de medição.

---

## 0. Antes de apontar: descubra o contexto

| Pergunta | Por que muda a severidade |
|---|---|
| **Quantos itens** no caso típico e no pior caso? | Laço O(n²) com 10 itens é irrelevante; com 50 mil, derruba a tela |
| **Caminho quente ou frio?** (tela aberta a todo momento, endpoint chamado por fila, job noturno, tela administrativa) | O mesmo custo é 🔴 no quente e 🟢 no frio |
| **Quem chama e com que frequência?** (usuário, atualização automática, fila, agendador, outro serviço) | Atualização a cada 30 s multiplica qualquer custo |
| **Como roda em produção?** (vários servidores, IIS, contêiner, *serverless*) | Cache em memória por instância diverge entre servidores |
| **Há monitoramento?** (APM, RUM, logs de consulta) | Permite pedir o número real em vez de supor |
| **Como é o build do front?** (otimização, AOT, orçamentos de tamanho) | Medir em build de desenvolvimento engana |
| **O projeto tem limites ou metas?** (tempo de resposta, tamanho de pacote) | Dão a régua para o comentário |

### Modelo mental de custo

Em ordem de grandeza, **uma ida ao banco ou à rede custa milissegundos**; uma operação em memória custa nanossegundos. Por isso, quase sempre, o ganho está em **reduzir o número de idas e o volume trafegado**, e não em micro-otimizar laços.

> custo ≈ (nº de idas × latência de cada ida) + volume transferido + trabalho por item × nº de itens

---

## 1. Algoritmos e complexidade

- **Laços aninhados** sobre coleções grandes (O(n²) ou pior): indexar em mapa/conjunto para busca em tempo constante.
- **Busca linear repetida** (`find`, `indexOf`, `includes`, `FirstOrDefault`, `Any`) dentro de laço: montar o índice antes.
- **Ordenação, cópia, conversão ou expressão regular** criadas dentro do laço, quando poderiam ser feitas uma vez.
- **Concatenação de texto em laço:** `StringBuilder`/`string.Join`/`array.join`.
- **Recursão** sem limite ou sem caso base claro; recursão profunda sobre árvore grande.
- **Cálculo repetido** do mesmo valor: guardar em variável, calcular uma vez ou memorizar.
- **Enumeração repetida** de consulta LINQ adiada (`IEnumerable` enumerado várias vezes).
- **Perguntar:** "Qual é o tamanho típico e o máximo desta coleção?"

## 2. Acesso a dados

### Número de consultas
- **N+1 de leitura:** uma consulta por item de uma lista. Usar consulta em lote (`WHERE id IN (...)`), `JOIN`/`Include` ou projeção única.
- **N+1 de escrita:** `await` de gravação, remoção ou log **dentro de `foreach`**, um item por vez. Em lote pequeno e com regra por item dentro de transação, pode ser aceitável; em centenas de itens ou em caminho quente, agrupar (inserção em lote, uma única instrução, `SaveChanges` ao final).
- **`SaveChanges` dentro de laço:** agrupar.
- **Mesma consulta repetida** na mesma requisição (por serviços diferentes): reaproveitar o resultado.

### Volume
- **Resultado sem limite** (*Unbounded Result Set*): lista sem paginação nem teto. 🔴 em tabela que cresce.
- **Trazer dados demais:** todas as colunas, entidades inteiras quando só alguns campos são usados; projetar com `Select`.
- **`Include` em excesso** (coleções aninhadas): explosão cartesiana; considerar `AsSplitQuery` ou projeção.
- **`ToList()` cedo demais** e filtro em memória do que o banco filtraria.
- **`AsNoTracking()`** em consultas somente leitura.
- **`COUNT(*)` para saber se existe:** usar `EXISTS`/`Any()`.

### Uso de índice (SQL)
- **Filtro que impede o uso de índice** (*non-SARGable*): função sobre a coluna (`YEAR(data) = 2024`, `UPPER(nome)`), `LIKE '%texto'` com curinga no início, conversão implícita de tipo, `OR` entre colunas diferentes. Reescrever como intervalo (`data >= '2024-01-01' AND data < '2025-01-01'`).
- **Coluna filtrada ou ordenada com frequência** sem índice: sugerir a revisão do plano de execução.
- **Consultas entre bancos e *linked server*:** podem trazer a tabela remota inteira antes de filtrar; conferir o plano.
- **Paginação por `OFFSET` alto** em tabela grande: considerar paginação por chave (*keyset*), se o volume justificar.

### Transações e bloqueios
- **Transação longa** (abrange chamada HTTP, e-mail ou laço grande): segura *locks* e bloqueia outros usuários. Fazer o trabalho externo fora dela.
- **Transação por requisição** em endpoint de lote: considerar fatiar.

## 3. Rede e integrações

- **Chamada HTTP por item** (N+1 distribuído) para outra API: pedir endpoint em lote ou enviar a lista.
- **Chamadas sequenciais independentes:** podem ser paralelas (`forkJoin`, `Promise.all`, `Task.WhenAll`), **com limite de concorrência** e sem compartilhar objetos não *thread-safe* (`DbContext`).
- **Chamadas repetidas** ao mesmo recurso (mesma tela abrindo duas vezes o mesmo catálogo): cache, `shareReplay` ou reaproveitamento.
- **Sem tempo limite:** dependência lenta prende threads e conexões; definir *timeout*.
- **Repetição sem controle** (*Retry Storm*): espera crescente, *jitter* e número máximo.
- **Payload grande:** campos desnecessários, listas inteiras, imagens em base64 no JSON; compressão habilitada.
- **Atualização automática (*polling*)** com intervalo curto e sem cancelamento: multiplica a carga em todos os usuários; conferir o intervalo, o cancelamento ao sair da tela e se a resposta anterior é descartada (`switchMap`).

## 4. Cache

- **Dado que muda pouco** buscado a cada abertura de tela ou requisição: considerar cache com validade.
- **Cache sem limite** de tamanho ou de validade: vira vazamento.
- **Cache sem estratégia de invalidação:** dado velho exibido como atual.
- **Cache em memória com vários servidores:** cada instância tem a sua cópia; uma invalidação não chega à outra. Aceitar a defasagem ou usar cache distribuído.
- **Avalanche (*cache stampede*):** muitos pedidos simultâneos recalculando a mesma chave quando ela expira.
- **Cache de dado por usuário** sem chave por usuário: vazamento de informação (🔴, ver `seguranca.md`).

## 5. Memória e recursos

- **Assinaturas, ouvintes, temporizadores e conexões** não encerrados; **referências** em estruturas globais que crescem sem limite.
- **Leitura inteira de arquivos ou respostas grandes:** processar em fluxo (*stream*).
- **Objetos grandes** copiados repetidamente; alocação em laço quente.
- **Recursos descartáveis** sem `using`/`finally`; `HttpClient` criado por chamada.
- Aprofundamento: `memoria-e-gc.md`.

## 6. Front-end

### Renderização
- **Listas grandes** sem `trackBy`/`track`, sem virtualização (*virtual scroll*) ou sem paginação.
- **Paginação no cliente** de milhares de registros que a API poderia paginar.
- **Funções no template** executadas a cada ciclo de detecção de mudanças; *getters* caros.
- **Detecção de mudanças:** `OnPush` quando o padrão do projeto permitir; `detectChanges` em laço.
- **Atualização em cascata** que redesenha a tela várias vezes; **layout forçado** (ler e escrever medidas do DOM alternadamente em laço).
- **Trabalho pesado** na *thread* principal (gerar planilha, processar arquivo grande): Web Worker ou execução em partes.

### Requisições
- **Eventos de alta frequência** (digitação, rolagem, redimensionamento) sem `debounceTime`/`throttle`.
- **Requisições não canceladas** quando o usuário dispara outra: carga dobrada e resposta velha sobrescrevendo a nova.
- **Chamadas duplicadas** na abertura da tela (componente pai e filho buscando o mesmo dado).

### Carregamento e tamanho do pacote
- **Import de barril** (`from 'biblioteca'` em vez de `from 'biblioteca/modulo'`): puxa a biblioteca inteira.
- **Bibliotecas pesadas** carregadas no início (geração de planilhas, PDF, gráficos, editores, datas com todos os idiomas): importar sob demanda (`import()` dinâmico) ou trocar por alternativa leve.
- **Dependência nova:** quanto pesa no pacote? Já existe algo equivalente?
- **Módulos de feature** sem *lazy loading*; `PreloadAllModules` baixa tudo após o carregamento inicial (decisão consciente ou acidente?).
- **Orçamentos (`budgets`)** frouxos ou ausentes no `angular.json`: o crescimento do pacote passa despercebido.
- **Imagens e fontes:** tamanho, formato (WebP/AVIF), dimensões explícitas e carregamento tardio.
- **Métricas web (Core Web Vitals):** o PR afeta o carregamento inicial (LCP), a estabilidade visual (CLS) ou a responsividade (INP)?

## 7. Back-end: concorrência e I/O

- **Bloqueio de threads** em código assíncrono (`.Result`, `.Wait()`, `Thread.Sleep`): sob carga, esgota o *pool* de threads. Conferir o tipo antes de apontar (`Response.Result` de framework não é `Task`).
- **I/O síncrono** em caminho de requisição (arquivo, rede, banco).
- **Bloqueios (*locks*) amplos** que serializam o trabalho; `lock` em torno de chamada de rede.
- **Trabalho demorado dentro da requisição** (e-mail, PDF, integração): fila ou processamento em segundo plano.
- **Log excessivo:** payload inteiro em `Information`, log dentro de laço grande; custa I/O e armazenamento (e pode expor dados pessoais).
- **Serialização** de objetos grandes ou com ciclos; serializador lento em caminho quente.

## 8. Lotes, jobs e importações

- **Processar em partes** (*chunks*), com tamanho configurável, em vez de carregar tudo em memória.
- **Uma transação para o lote inteiro** (bloqueia por muito tempo) x **uma por item** (lento e sem atomicidade): escolher de forma consciente; registrar falhas parciais.
- **Reinício idempotente:** se o job cair no meio, recomeça sem duplicar.
- **Tempo limite da requisição** em endpoint de lote chamado por agendador: mover para fila ou fatiar.
- **Concorrência entre execuções** do mesmo job (duas instâncias ao mesmo tempo).

## 9. Quando e como pedir medição

- **Quando:** mudança justificada por "fica mais rápido" sem número; otimização que piora a legibilidade; risco provável, mas dependente do volume real.
- **Que número pedir:** tempo de resposta (p95, e não só a média), número de consultas por requisição, volume trafegado, tamanho do pacote antes e depois, uso de memória.
- **Ferramentas de front-end:** DevTools (abas *Performance*, *Network* e *Memory*), Lighthouse, análise de pacote (`ng build --stats-json` + analisador), RUM do monitoramento. **Medir em build de produção**, nunca no de desenvolvimento (sem otimização nem AOT).
- **Ferramentas de back-end:** APM (rastreamento por requisição), log das consultas do ORM, plano de execução e `SET STATISTICS IO, TIME` no SQL Server, `dotnet-counters`, BenchmarkDotNet para micro-medições, testes de carga (k6, JMeter).
- **Otimização que complica o código** só entra com ganho comprovado.

## 10. O que não apontar e calibragem em legado

- **Micro-otimizações** sem medição (`for` x `forEach`, LINQ x laço, `var`).
- **Caminho frio** com volume pequeno e conhecido.
- **Código lento que o diff não tocou:** observação, no máximo; sugerir tarefa separada.
- **Padrão vizinho antigo** (gravação item a item em transação, cache por instância): não exigir reescrita, mas **não ampliar** o padrão para volumes maiores nem para caminhos quentes novos.
- **Resultado sem limite e N+1 em caminho quente novo** continuam valendo mesmo em base legada.

---

## Perguntas úteis para o PR

- Quantas consultas ou chamadas esta operação faz com 1, 10 e 1000 itens?
- Este laço roda sobre quantos elementos no pior caso? Este caminho é chamado com que frequência?
- Esta consulta usa índice? Tem limite ou paginação?
- Este dado precisa ser buscado de novo, ou dá para reaproveitar?
- Esta assinatura, este temporizador ou esta atualização automática é encerrado quando a tela sai?
- Quanto o pacote cresceu com esta dependência?
- O ganho foi medido, ou é só uma suposição?

## Como apontar no parecer

```
🟡 [importante] src/app/agenda/agenda.service.ts:44-58
Consulta dentro de laço (N+1): para cada compromisso, o código chama `buscarSala(id)`.
Com 200 compromissos, são 200 chamadas HTTP. Sugestão: buscar as salas em lote
(`buscarSalas(ids)`) e montar um mapa por `id` antes do laço.

🟡 [importante] src/Domain/Services/ServicoAgenda.cs:315-330
Gravação item a item: para cada agenda do horário, há remoção, exclusão e log com `await`
dentro do `foreach`, uma ida ao banco por operação. Com um horário de 60 aulas, são
cerca de 180 idas na mesma requisição. Sugestão: remover em lote (`WHERE id IN (...)`)
e registrar o log em uma única inserção. Se o volume típico for pequeno, vale registrar
e medir antes de mudar.

🟡 [importante] src/Infrastructure/Repositories/RepositorioCarta.cs:609
Filtro que impede o uso de índice: `YEAR(dt_inicio) IN (...)` aplica função à coluna, e o
banco percorre a tabela inteira. Sugestão: reescrever como intervalo de datas
(`dt_inicio >= @inicio AND dt_inicio < @fim`), passando os valores como parâmetros.

🟢 [nit] src/app/relatorio/relatorio.component.ts:3
Biblioteca pesada no carregamento inicial: a geração de planilha é importada no topo,
mas só é usada ao clicar em "Exportar". Sugestão: `import('xlsx')` dentro do método de
exportação, para tirar a biblioteca do pacote inicial.
```
