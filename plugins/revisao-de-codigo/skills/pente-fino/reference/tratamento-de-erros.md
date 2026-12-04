# Tratamento de erros

Guia para revisar como o código **detecta, propaga, registra e comunica** falhas, no backend e no frontend. Erro bem tratado é a diferença entre um problema diagnosticado em minutos e um mistério em produção. Baseia-se em *Release It!* (Michael Nygard), *Clean Code* (cap. 7), nas diretrizes de exceções da Microsoft para .NET, na RFC 9457 (*Problem Details*) e nas *Cheat Sheets* de *Error Handling* e *Logging* da OWASP.

**Regra de ouro:** **siga o modelo de erro do projeto** (exceções, objeto de resultado, notificações, erro como valor) e cobre o que faz a falha **sumir, mentir ou deixar o sistema inconsistente**. Trocar de modelo não é assunto de PR de funcionalidade. Aponte o que o diff introduz ou agrava.

Temas vizinhos: dados pessoais em log e mensagens que vazam detalhes internos em `seguranca.md`; promessas e `forEach async` em `typescript.md`; assinaturas RxJS em `angular.md`; *timeouts*, *retry* e *circuit breaker* em `desempenho.md` e `antipadroes.md`.

### Resumo de severidade

| Severidade | Quando |
|---|---|
| 🔴 bloqueante | Falha **engolida** em fluxo que grava, paga, integra ou autoriza; *fail open* (erro na checagem libera acesso); operação parcial sem transação ou compensação deixando dado inconsistente; sucesso informado ao usuário quando a operação falhou; erro que confirma (*commit*) uma transação que deveria ser desfeita |
| 🟡 importante | `catch` genérico que transforma qualquer erro na mesma resposta; causa original perdida; erro sem contexto no log; mensagem enganosa; erro tratado como sucesso pelo consumidor (camada que devolve erro como valor); tela presa em "carregando" após falha; código HTTP incoerente; `async void`; chamada externa sem *timeout* |
| 🟢 nit | Mensagem pouco clara; nível de log inadequado; `try` maior que o necessário; log duplicado em camadas |
| 💡 sugestão | Centralizar tratamento (*middleware*, `ErrorHandler`, interceptor); objeto de resultado; *Problem Details*; política de *retry* |

---

## 0. Antes de apontar: descubra o modelo de erro do projeto

| O que descobrir | Onde olhar | Por que muda o parecer |
|---|---|---|
| **Modelo de falha no backend** | Exceções de domínio próprias? Objeto de resultado (`Result<T>`, `Response` com lista de erros, notificações)? | Em projeto de notificação, lançar exceção para regra de negócio é fora do padrão, e o contrário também |
| **Tratamento global** | *Middleware* de exceção, `UseExceptionHandler`, `IExceptionHandler`, filtros, `ProblemDetails`; no Angular, `ErrorHandler` e interceptors | Com tratamento global, `try/catch` local para "logar e devolver 500" é redundante; sem ele, cada controlador decide (e diverge) |
| **Transação e erro** | Unidade de trabalho por requisição, `SaveChanges` explícito, *commit* condicionado ao tipo de retorno | Em alguns frameworks, **o tipo de retorno decide o commit**: capturar a exceção e devolver uma resposta "normal" pode confirmar gravação parcial |
| **Camada HTTP do frontend** | Serviço base que converte erros (por exemplo, devolve 400 como valor), interceptors que exibem modal ou fazem log | O consumidor precisa saber se o erro chega pelo canal de erro ou como valor de sucesso |
| **Validação** | FluentValidation, *Data Annotations*, validadores próprios, validação no serviço | Erro de validação esperado não deve virar exceção genérica nem log de erro |
| **Log e correlação** | Serilog, `ILogger`, Datadog, Application Insights; *correlation id* | Define o que é "registrar bem" e onde |
| **Resiliência** | Polly, `HttpClientFactory` com *handlers*, *retry* do Service Bus | Sem política, toda chamada externa precisa de *timeout* explícito |
| **Textos para o usuário** | Constantes, arquivos de idioma, padrão de modal ou *toast* | Mensagem nova deve seguir o mesmo canal |

---

## 1. Captura e propagação

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **`catch` vazio** ou que só escreve no console | `catch {}`, `catch (e) { console.log(e) }`, `catch (Exception ex) { Console.WriteLine(ex.Message); }` e segue | Propagar, devolver falha pelo modelo do projeto, ou registrar com contexto e tratar de fato | 🔴 em fluxo que grava ou integra; 🟡 nos demais |
| **Captura genérica** | `catch (Exception)` em volta de tudo, transformando qualquer falha na mesma mensagem | Capturar o tipo esperado; deixar o inesperado subir até o tratamento global | 🟡 |
| **Causa perdida** | `throw ex;` (C#, perde o *stack trace*), `throw new XException(msg)` sem a interna, `throw new Error(msg)` sem `cause` | `throw;`, `new XException(msg, ex)`, `new Error(msg, { cause })` | 🟡 |
| **Registrar e relançar** em várias camadas | O mesmo erro registrado no repositório, no serviço e no controlador | Registrar uma vez, onde é tratado | 🟢 |
| **Exceção como controle de fluxo** | `try { int.Parse } catch { ... }` em caminho comum; exceção para "não encontrado" esperado | `TryParse`, checagem prévia, resultado de falha | 🟢 |
| **`try` gigante** | Dezenas de linhas num só `try` | Restringir ao trecho que pode falhar | 🟢 |
| **Retorno mágico** | `null`, `-1`, `false` ou lista vazia para indicar **erro**, indistinguível de "sem dados" | Exceção, objeto de resultado ou tipo que distinga falha de vazio | 🟡 se o chamador não diferencia |
| **Exceção genérica lançada** | `throw new Exception("...")` | Tipo específico (`ArgumentException`, `InvalidOperationException`, exceção de domínio do projeto) | 🟢 |
| **Validação de argumento** | Método público que aceita nulo e falha lá dentro com `NullReferenceException` | `ArgumentNullException.ThrowIfNull`, validação na borda | 🟢 |
| ***Fail open*** | `catch` que retorna `true` em checagem de permissão; perfil ausente tratado como permitido | Negar em caso de erro | 🔴 (ver `seguranca.md`) |

## 2. Assíncrono e reativo

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **`async void`** (C#) | Fora de manipulador de evento | `async Task`; a exceção de `async void` derruba o processo ou some | 🟡 |
| **Tarefa disparada sem acompanhar** | `_ = Task.Run(...)`, `Task` não aguardada, *fire-and-forget* | Aguardar, ou fila/serviço em segundo plano com tratamento e log | 🟡 (🔴 se grava) |
| **Promessa sem tratamento** (TS) | `.then` sem `.catch`, `await` sem `try` onde a falha é esperada | `try/catch` com ação útil | 🟡 |
| **`subscribe` sem erro** | Chamada HTTP que, ao falhar, deixa *loader* ligado, botão desabilitado ou formulário travado | `error` no `subscribe`, `finalize` para restaurar estado, ou tratamento central que cubra o caso | 🟡 |
| **`catchError` no lugar errado** | `catchError` no fluxo externo encerra a assinatura de longa duração (busca digitada, atualização automática) | `catchError` no fluxo interno (dentro do `switchMap`) devolvendo valor seguro | 🟡 |
| **Erro trocado por vazio** | `catchError(() => of([]))` sem avisar o usuário nem registrar | Sinalizar a falha na tela ou no log | 🟡 se o usuário toma decisão com dado vazio |
| **Erro como valor de sucesso** | Serviço base que devolve o `HttpErrorResponse` (por exemplo, 400) no canal de sucesso | Consumidor checa o resultado antes de usar | 🟡 se o diff não checa |
| **Sem *timeout*** | `HttpClient` sem limite, chamada a serviço externo que pode travar | *Timeout* explícito e política de *retry* com espera crescente e limite | 🟡 (ver `desempenho.md`) |
| ***Retry* perigoso** | Repetir operação não idempotente (cobrança, envio, gravação) | Idempotência (chave de requisição) antes de repetir | 🔴 se duplica efeito |

## 3. Consistência e recursos

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Operação parcial** | Grava A, falha em B, A fica gravado; envia e-mail antes de confirmar a gravação | Transação; ordem segura (efeitos externos depois do *commit*); compensação; *outbox* | 🔴 |
| **Commit indevido** | Exceção capturada e convertida em resposta "normal" num framework em que o retorno decide o *commit* | Deixar a transação ser desfeita (relançar ou usar o retorno que desfaz) | 🔴 |
| **Recurso não liberado no erro** | Arquivo, *stream*, conexão, *lock* sem `using`/`finally` | `using`/`await using`/`finally` | 🟡 (ver `memoria-e-gc.md`) |
| **Mensageria** | Consumidor que engole erro e confirma a mensagem (*complete*), perdendo-a; ou relança sempre e entra em laço | Confirmar só após sucesso; *dead-letter* após N tentativas; idempotência | 🔴 se perde ou duplica dado |
| **Estado da tela** | Após erro: *loader* ligado, botão desabilitado, formulário apagado | Restaurar estado e preservar o que o usuário digitou | 🟡 |

## 4. Erros em APIs e HTTP

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Código coerente** | 200 com erro no corpo, 500 para entrada inválida, 404 para falta de permissão sem intenção | 400 entrada inválida; 401 não autenticado; 403 sem permissão; 404 não encontrado; 409 conflito; 422 regra de negócio (se o projeto usa); 500 inesperado | 🟡 em contrato novo; siga o padrão do projeto |
| **Corpo padronizado** | Cada endpoint com um formato de erro diferente | Formato do projeto (`Response` com erros, *Problem Details*) com código, mensagem e correlação | 🟡 em contrato novo |
| **Detalhe interno vazando** | `ex.Message`, `ex.ToString()`, *stack trace*, SQL ou caminho na resposta | Mensagem genérica para o cliente; detalhe só no log | 🟡 (ver `seguranca.md`) |
| **Cliente trata cada código** | Front que só trata sucesso, ou trata 400 e esquece 403/404/409/500 | Tratar os códigos que o endpoint pode devolver; tratamento central para o resto | 🟡 |
| **Validação como erro** | Erro de validação devolvido como 500, ou registrado como `Error` | 400/422 com campo e motivo; log em nível baixo ou nenhum | 🟡 |

## 5. Mensagens para o usuário

- **Linguagem clara**, dizendo o que aconteceu e o que fazer; sem jargão, sem *stack trace*, sem culpar o usuário. 🟢
- **Mensagem verdadeira:** "salvo com sucesso" só depois da confirmação do servidor. 🔴 se informa sucesso em falha
- **Erros de validação** apontam o campo e o motivo. 🟢
- **Mensagem genérica demais** ("Erro ao processar") quando o backend devolveu motivo útil e seguro. 🟢
- **Padrão e idioma** do projeto (constantes, arquivo de idioma, modal ou *toast* padrão). 🟢
- **Erro em lote:** dizer quais itens falharam e quais foram processados. 🟡 em operação em lote nova

## 6. Registro (log)

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Sem log onde ninguém mais verá** | Falha tratada em tarefa de fundo, consumidor de fila ou integração sem registro | Registrar com contexto | 🟡 |
| **Contexto insuficiente** | `_logger.LogError("Erro")`, `LogError(ex.Message)` sem a exceção | `LogError(ex, "Falha ao {Operacao} pedido {PedidoId}", ...)` (estruturado, com a exceção) | 🟡 |
| **`Console.WriteLine` em vez do logger** | Saída que não chega à ferramenta de observabilidade | Logger do projeto | 🟢 |
| **Nível errado** | Validação esperada como `Error`; falha real como `Information` | `Error` exige ação; `Warning` anomalia; `Information` evento normal | 🟢 |
| **Texto concatenado** | `$"Erro no pedido {id}"` como mensagem do logger | Modelo com campos nomeados | 🟢 |
| **Dado sensível** | CPF, e-mail, token, corpo inteiro | Remover ou mascarar | 🔴 (ver `seguranca.md`) |
| **Correlação** | Erro sem identificador que ligue requisição, log e resposta | *Correlation id* do projeto | 💡 |

## 7. Testes de erro

- O PR testa o **caminho de falha** da regra nova, e não só o feliz? 🟡 se a regra é crítica e só o sucesso foi testado
- Casos: nulo, vazio, valor inválido, falha de rede, *timeout*, resposta 4xx/5xx, exceção do repositório.
- O teste verifica **o efeito** (mensagem, código, rollback, estado da tela), e não só que "não lançou".
- Mocks que lançam exceção (`ThrowsAsync`, `throwError(() => ...)`) para exercitar o `catch`.

## 8. O que não apontar

- `catch (Exception)` no **ponto mais externo** (tratamento global, `Program`, *health check*, *host* de fila) que registra e responde: é o lugar certo para o genérico.
- `catch` que registra e **relança** com `throw;` para acrescentar contexto, se o projeto faz assim.
- Ausência de `try/catch` local quando há tratamento global que cobre o caso.
- `return null` como contrato documentado para "não encontrado", se o chamador trata.
- Estilo de modelo de erro diferente da sua preferência (exceções × resultado), se é o padrão do projeto.
- Falta de *retry* em chamada interna rápida e idempotente sem histórico de falha.

## 9. Calibragem em projeto legado

Bases antigas costumam ter dezenas de `catch (Exception ex)` que montam a resposta com `ex.Message`, `Console.WriteLine` no lugar do logger, `return null` como contrato, nenhum tratamento global, nenhuma política de *retry*, e no frontend centenas de `subscribe` sem tratamento de erro.

- Cobre **o código novo**: o `catch` novo não engole, a mensagem nova não vaza detalhe, o `subscribe` novo restaura a tela, a operação nova é consistente.
- **Padrão legado repetido:** se o diff copia `catch (Exception ex) { erro = ex.Message }`, aponte no trecho novo (🟡) e sugira o caminho certo; não peça a troca em todos os controladores.
- **Tratamento global ausente:** sugira como tarefa separada (💡), não no PR de funcionalidade.
- **Falha engolida em fluxo crítico** continua 🔴, mesmo que o legado faça igual.

---

## Perguntas úteis para o PR

- O que acontece se esta chamada falhar ou demorar demais?
- Quem vai saber que algo deu errado: o usuário, o log, ninguém?
- Se este erro aparecer em produção, o log traz o suficiente para diagnosticar?
- O sistema fica consistente se a operação parar no meio? A transação é desfeita?
- A tela volta a um estado usável depois do erro?
- Esta mensagem diz a verdade para o usuário?
- Repetir esta operação depois de uma falha duplica algum efeito?

## Como apontar no parecer

```
🔴 [bloqueante] src/Domain/Services/ServicoMatricula.cs:120-138
Falha engolida em gravação: o `catch (Exception)` registra no console e devolve a
resposta de sucesso. Como a transação é confirmada quando a resposta é de sucesso, a
matrícula fica gravada sem as parcelas. Sugestão: relançar (`throw;`) ou devolver o
erro pelo modelo de resposta do projeto, para a transação ser desfeita, e registrar
com o logger (`_logger.LogError(ex, "Falha ao gerar parcelas da matrícula {Id}", id)`).

🟡 [importante] src/app/pedidos/pedido-form.component.ts:88
Tela presa após erro: o `subscribe` de `salvar` não trata falha, e o `carregando`
continua `true`, deixando o botão desabilitado. Sugestão: `finalize(() =>
this.carregando = false)` e mensagem de erro no padrão do projeto.

🟡 [importante] src/app/pedidos/pedido.service.ts:41
Erro tratado como sucesso: o serviço base devolve o 400 como valor, e o componente usa
`resultado.result` sem checar. Sugestão: verificar se o retorno é um erro antes de
usar e exibir a mensagem da API.

🟢 [nit] src/Api/Controllers/RelatorioController.cs:64
Causa perdida: `throw new InvalidOperationException("Falha ao gerar relatório")` sem a
exceção original. Sugestão: passar `ex` como `innerException`.
```

---

## Referências

- Michael Nygard, *Release It!* (2ª ed., 2018): *timeouts*, *circuit breaker*, falhas em cascata.
- Robert C. Martin, *Clean Code* (2008), cap. 7, "Error Handling".
- Microsoft, *Best practices for exceptions* (.NET) e tratamento de erros no ASP.NET Core (`IExceptionHandler`, *Problem Details*).
- RFC 9457, *Problem Details for HTTP APIs*.
- OWASP *Cheat Sheets*: *Error Handling* e *Logging*.
- RxJS, documentação de `catchError`, `retry` e `finalize`; Angular, `ErrorHandler` e `HttpInterceptor`.
