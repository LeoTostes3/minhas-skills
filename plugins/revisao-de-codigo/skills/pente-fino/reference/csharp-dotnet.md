# C# / .NET

Guia de revisão para C# e ASP.NET Core, de APIs recentes a bases legadas (.NET Framework, .NET 6, frameworks internos). Cobre assíncrono, dados (EF Core e SQL bruto), injeção de dependência, API, erros, integrações, configuração, linguagem e testes.

**Regra de ouro:** descubra **como o projeto é** antes de cobrar. Muitos backends têm um **framework-base proprietário** (CRUD genérico, `Response` próprio, transação por requisição) que muda o que é correto: não aplique uma regra de livro sem conferir o padrão da casa. As convenções do projeto prevalecem sobre preferência pessoal; apenas o que é **risco real** (segurança, perda de dados, falha silenciosa) vale contra o padrão.

**Severidade de referência (resumo):** 🔴 injeção de SQL, dado pessoal ou segredo exposto, regra de segurança inexistente em fluxo sensível, perda de dados, transação que não confirma, bloqueio de thread em caminho quente; 🟡 N+1, `catch` que engole, tempo de vida errado de DI, contrato quebrado, teste ausente para regra alterada, consulta sem limite; 🟢 estilo, nomes, `var`, ordem; 💡 modernização opcional.

---

## 0. Antes de revisar: descubra o projeto

Leia, nesta ordem: `AGENTS.md`/`CLAUDE.md`, `docs/arquitetura*`, `*.csproj` (`TargetFramework`, `LangVersion`, `Nullable`, pacotes), `Program.cs`/`Startup.cs`, `appsettings*.json`, `.editorconfig`/analisadores, e os arquivos vizinhos à mudança.

| Pergunta | Onde olhar | Muda o quê |
|---|---|---|
| Versão do .NET e do C# | `TargetFramework`, `LangVersion` | O que pode ser sugerido (tabela abaixo) |
| Framework-base interno? | Pacote NuGet privado, classes `Base*` | O que é padrão da casa (CRUD genérico, `Response`, transação) e o que é caixa-preta |
| Estilo de camadas | Pastas `Application`/`Domain`/`Infrastructure` | Onde cada regra mora |
| Acesso a dados | EF Core, DB-first, SQL bruto, Dapper, procedures | Como parametrizar; o que a migration faz |
| Transação | Filtro por requisição, `UnitOfWork`, `SaveChanges` | Quando a gravação é confirmada |
| Autenticação | `[Authorize]`, gateway, headers | Se a regra de acesso está no código ou na rede |
| Configuração e segredos | App Configuration, Key Vault, User Secrets | O que pode ir em arquivo versionado |
| Mensageria e integrações | Service Bus, `HttpClient`, e-mail | Idempotência, nova tentativa, contrato |
| Testes | xUnit, NUnit; Moq, NSubstitute; Bogus; Testcontainers | Qual biblioteca e estilo usar |
| Versões da API | `[ApiVersion]`, `[MapToApiVersion]` | O que é contrato público |

**Armadilha de leitura:** em frameworks que expõem `Response.Result`, `.Result` não é, necessariamente, bloqueio de `Task`. Confira o tipo antes de apontar.

### O que cada versão permite sugerir

| Recurso | A partir de | Observação |
|---|---|---|
| *Nullable reference types*, `await foreach`, *switch expressions* | C# 8 | Em projeto sem `Nullable`, não exigir |
| *Records*, `init`, *top-level statements* | C# 9 | |
| *File-scoped namespaces*, `global using` | C# 10 (.NET 6) | Estilo; não reformatar arquivo inteiro |
| `required`, *raw string literals* | C# 11 (.NET 7) | |
| *Primary constructors*, *collection expressions* | C# 12 (.NET 8) | |
| `TimeProvider` (relógio injetável) | .NET 8 | Antes, abstração própria |
| `IHttpClientFactory`, *typed clients* | .NET Core 2.1 | Preferir a `new HttpClient()` |
| *Minimal APIs* | .NET 6 | Só se o projeto as usa |

**Suporte:** o .NET 6 saiu de suporte em novembro de 2024. Em projeto ainda nele, **registre como dívida**, e não como bloqueio do PR; migrar é decisão de time, em PR próprio.

---

## 1. Assíncrono

- **`async void`:** só em manipulador de evento. Fora disso, devolver `Task` para o erro ser capturado.
- **Bloqueio sobre `Task`** (`.Result`, `.Wait()`, `.GetAwaiter().GetResult()`): 🟡/🔴 em caminho quente; risco de *deadlock* e de esgotar threads. Usar `await` até o topo. Nas bases legadas síncronas, a ocorrência isolada em fluxo raro é 🟡; **não propagar o padrão** para código novo.
- **`await` ausente** em chamada que devolve `Task`: a execução segue sem esperar e a exceção se perde (*fire-and-forget* acidental).
- **Assíncrono "de fachada":** método `async` sem nenhum `await`, ou `Task.Run` em código de I/O de servidor web (não ajuda e consome threads).
- **`CancellationToken`:** propagar da requisição até banco e HTTP. Em base que não usa, não cobrar tudo; pedir em fluxos longos novos.
- **`ConfigureAwait(false)`:** desnecessário em ASP.NET Core; seguir o padrão do projeto em bibliotecas.
- **`Task.WhenAll`** para chamadas independentes, com limite de concorrência; cuidado com `DbContext` compartilhado entre tarefas (não é *thread-safe*).
- **Estado compartilhado** entre requisições (`static` mutável, `Singleton` com estado): conferir segurança entre threads.
- **`Thread.Sleep`** em código de servidor: usar `await Task.Delay`.

## 2. Acesso a dados

### EF Core
- **N+1:** laço que dispara uma consulta por item. Usar `Include`, projeção ou consulta única.
- **`Include` em excesso** (coleções aninhadas): explosão cartesiana; considerar `AsSplitQuery` ou projeção.
- **`ToList()` cedo demais** (`ToList().Where(...)`, `ToList().Count`): filtra em memória o que o banco deveria filtrar.
- **Entidades inteiras** quando só alguns campos são usados: projetar com `Select`.
- **`AsNoTracking()`** em consultas somente leitura.
- **Sem paginação ou sem limite** em listas que podem crescer.
- **`SaveChanges` dentro de laço:** agrupar.
- **Concorrência:** campo de versão (`RowVersion`) em dado editado por vários usuários.
- **`DbContext` compartilhado** entre threads, ou guardado em `Singleton`.

### Transações e consistência
- **Fronteira de transação clara:** operações atômicas na mesma transação. Em frameworks com **transação por requisição**, entender **quando há *commit***: se só confirma ao devolver o `Response` do padrão (por exemplo `Ok(Response)`), devolver outro objeto (`Ok(dto)`) ou `NoContent()` pode **descartar a gravação sem erro**. 🔴 se perder dado.
- **Registro que precisa sobreviver ao *rollback*** (log de erro de integração) usa conexão própria.
- **Operações em vários serviços:** propagar o `Response` do serviço filho; descartá-lo vira sucesso indevido.

### SQL bruto, Dapper e procedures
- **Injeção de SQL** 🔴: valor vindo do cliente (filtro de cabeçalho, corpo, rota, DTO, texto de `LIKE`) **concatenado ou interpolado em string** e executado sem parâmetros (`+= $" AND nome LIKE '%{valor}%'"`, `IN ({lista})`). Usar parâmetros: `FromSqlInterpolated`/`ExecuteSqlInterpolated`, `FormattableStringFactory.Create(sql, args)`, `SqlParameter`, parâmetros do Dapper. Lista em `IN`: parâmetro por item ou *table-valued parameter*.
- **`string.Format`/interpolação só para constantes** (nome de banco, linked server, valor de enum), nunca para valor do usuário; atenção ao escape de chaves (`{{0}}`).
- **`FromSqlRaw`** com texto montado: trocar por `FromSqlInterpolated` ou parâmetros.
- **Nenhum repositório com SQL bruto é "modelo seguro" por padrão:** confira antes de copiar o padrão vizinho.
- **Regra de negócio em SQL e procedures:** limites e status repetidos em várias consultas; ao mudar uma regra, alterar **todas as cópias**; os testes unitários não cobrem SQL, então pedir validação em ambiente de teste.
- **Acoplamento entre bancos** (`Outro.dbo.Tabela`, *linked server*, nomes fixos): mudança de esquema no outro banco quebra esta API sem passar por contrato; alinhar com o dono.
- **Dapper** (`IDbConnection`): fora da transação do EF, usar só em consultas pontuais; descartar a conexão.

### Esquema e migrações
- **Banco gerido fora do EF (DB-first):** **não criar migration** para mudar o esquema de produção; o esquema muda por script SQL aplicado antes do deploy. Registrar a dependência no PR e no `CHANGELOG`.
- **Migrações de projetos que as usam:** reversíveis, sem apagar dado sem aviso, compatíveis com a versão anterior durante a publicação.
- **Migrações e `ModelSnapshot` são código gerado:** não revisar linha a linha nem apontar smells.
- **Migrações só de teste** ficam defasadas; teste que toca tabela nova precisa atualizá-las.

## 3. Injeção de dependência e camadas

- **Tempo de vida correto:** `Scoped` dentro de `Singleton` é erro clássico (dependência capturada); `DbContext` é `Scoped`. Em projeto com a **validação de escopo desligada** (`ValidateScopes = false`), o erro **não aparece no startup**: conferir o tempo de vida de **todo registro novo**.
- **Registro manual** (sem varredura de assembly): o serviço novo foi registrado? Há registros duplicados ou serviços sem uso?
- **`new` de serviços** dentro de classes, em vez de injeção.
- **Service Locator** (`IServiceProvider.GetService<T>` espalhado): dependências escondidas; aceitável apenas na composição.
- **Construtor com muitas dependências:** classe com responsabilidades demais.
- **Camadas:** controlador fino; regra de negócio em serviço de domínio; acesso a dados na infraestrutura. Sem regra no controlador nem na entidade de transporte.
- **Repositório chamando API externa** (ou serviço de infraestrutura chamando regra): inverte a direção das dependências; em código novo, a orquestração fica no serviço.
- **Estado por escopo, mutável e compartilhado** (por exemplo um objeto `Request` reaproveitado entre serviços): decidir **explicitamente** entre propagar e zerar; instância repassada e alterada por outro serviço causa efeito colateral.
- **CRUD genérico herdado:** ao criar controlador novo, conferir **tudo o que a base expõe** (`DELETE {id}`, `PUT`) e o nome da propriedade-chave exigido pela base.
- **DTO x entidade:** não expor entidade do banco na API.
- **Classes gigantes** (milhares de linhas, como serviços de integração, agenda e turma): não piorar; extrair o novo em serviço próprio e propor divisão em tarefa separada.
- **Interfaces "por hábito"** com uma única implementação e sem necessidade de teste ou troca: perguntar o benefício (em projeto que as usa por padrão, seguir o vizinho).
- Aprofundamento: `arquitetura.md`.

## 4. API (ASP.NET Core)

- **Autenticação e autorização:** descubra **onde ela mora**. Se a proteção é do API gateway e não há `[Authorize]` no código, **não adicione `[Authorize]`/JWT sem alinhar com a arquitetura** (clientes e filas dependem do comportamento atual), mas **registre o risco**: sem gateway, a API fica aberta.
- **Identidade:** `AliasUsuario` no corpo ou cabeçalho (`usuarioLogado`) é **falsificável**; serve para auditoria, **não é controle de acesso**. Em fluxo novo, usar o contexto de usuário do padrão da casa.
- **IDOR:** o endpoint confere se o usuário pode acessar *aquele* registro?
- **Validação de entrada** na borda (FluentValidation, atributos, `ModelState`); seguir o estilo do agregado vizinho; conferir a versão da biblioteca antes de usar API removida.
- **Erro de negócio x exceção:** onde o padrão é `Response.AddError` + `BadRequest(Response)`, **não lançar exceção para regra de negócio**; exceção é para o inesperado.
- **Códigos de status** coerentes: 400 (entrada/regra), 401, 403, 404, 409, 422, 500. **Em consumidor de fila/worker, 400 pode mandar a mensagem para a fila de erros sem nova tentativa; falha transitória precisa virar 500** para ser repetida.
- **Fallback que responde 200 em rota inexistente** (`app.Run(...)`): rota errada não vira 404; conferir pelo Swagger.
- **Versionamento:** `[ApiVersion]`/`[MapToApiVersion]` em ação nova; controlador sem a versão padrão responde 400 quando o cliente omite `api-version`. **Não remover versões nem "corrigir" rotas legadas** (incluindo erros de digitação): são **contrato** com os clientes.
- **Contratos de eventos e de integração:** nomes de tipo, envelope e DTOs publicados são lidos por outros sistemas; renomear a classe pode não mudar a string, e mudar a string quebra o outro lado.
- **Filtros, paginação e ordenação** por cabeçalho ou query conforme o contrato; limites de tamanho de página.
- **Idempotência** em operações repetíveis (criação, pagamento, reentrega de evento).
- **Exposição:** CORS `AllowAnyOrigin`, Swagger fora de desenvolvimento, `/healthcheck` devolvendo a mensagem da exceção, resposta de erro com `stackTrace`/`innerException`: não ampliar; apontar quando o PR piora.
- **Jobs externos** que chamam a API (alertas, integrações): mudar rota, verbo ou contrato quebra o agendador.

## 5. Tratamento de erros e log

- **`catch (Exception)` que engole:** vazio, ou que só registra e segue. 🟡, e 🔴 em fluxo crítico. Quando a casa converte a exceção em `Response.AddError` e **devolve a falha**, isso **não** é engolir; conferir que a falha chega ao chamador.
- **Mensagem de exceção cortada** (`Substring(0, 200)`) sem registrar o original: perda de diagnóstico.
- **`throw ex;`** reinicia o *stack trace*; usar `throw;` ou encapsular com a exceção interna.
- **Exceção para controle de fluxo** em caminho comum.
- **Mensagens de exceção** vazando detalhes internos (SQL, caminhos, `stackTrace`) ao cliente.
- **Log estruturado** com *templates* (`_logger.LogError(ex, "Falha ao {Acao}", acao)`), não concatenação; sem `Console.WriteLine`.
- **Dados pessoais, tokens e senhas nunca em log:** não registrar corpo de requisição, evento ou DTO inteiro (CPF, e-mail, telefone); mascarar (`MaskHelper`) quando o dado for indispensável; atenção a tabelas de log e ao *EventLog* que guardam o payload.
- **Nível de log** coerente (`Error` não é para o esperado; `Information` não carrega payload).
- **Auditoria** (quem fez o quê) com a identidade do padrão da casa e dados sensíveis mascarados.
- Aprofundamento: `tratamento-de-erros.md`.

## 6. Integrações, mensageria e e-mail

- **`HttpClient`:** `IHttpClientFactory`/*typed client*; evitar `new HttpClient()`, `Dispose` manual por chamada e `BaseAddress` redefinido a cada requisição (esgotam *sockets*).
- **Tempo limite e nova tentativa** com limite e espera crescente; só repetir operação **idempotente**.
- **Falha de dependência externa:** o fluxo degrada ou falha com mensagem útil? Chamadas síncronas em cadeia somam latência e falha.
- **Mensageria (Service Bus e similares):** idempotência do consumidor (deduplicação por identificador de evento), fila de mensagens com erro (*dead letter*), ordem não garantida, contrato versionado, *lote* com atomicidade limitada ao lote.
- **Atomicidade banco + mensagem:** gravar e publicar em passos separados pode perder ou duplicar evento; avaliar *outbox* se o fluxo é crítico (decisão de time).
- **Credenciais de saída** (`client_id`, `access_token`, `x-api-key`, login/senha): em configuração segura, nunca em log, nunca no código.
- **E-mail:** envio inline sem *retry*; ambientes não produtivos redirecionam destinatários (conferir antes de testar); template com **encoding HTML** em todo campo de texto livre; confirmar o que realmente é transmitido ao serviço de e-mail (cabeçalhos montados e não enviados).
- **Código de worker legado** (Windows Service, .NET Framework, `packages.config`): não é código morto; mudança exige redeploy próprio.

## 7. Segredos e configuração

- **Connection strings, chaves e tokens** não ficam em arquivo versionado (`appsettings.json`, `App.config`, `appsettings.Development.json`); usar cofre e serviço de configuração (App Configuration + Key Vault) ou *User Secrets* localmente. Em `appsettings`, só **placeholders**.
- **Arquivos de configuração de desenvolvimento versionados** (ou não ignorados pelo `.gitignore`): nunca com valor real.
- **`IOptions<T>`** em vez de `Configuration["..."]` espalhado; seção validada na inicialização quando possível.
- **Configuração só no startup:** sem *refresh*, mudar valor exige reiniciar a aplicação.
- **Valores fixos** (URLs, tempos, nomes de banco, e-mails, limites) no código: mover para configuração.
- **Condição por ambiente espalhada** (`if (producao)`): centralizar.
- **Chave nova de configuração:** registrar em todos os ambientes e na documentação.

## 8. Linguagem e legibilidade

- **Nullable reference types:** respeitar os avisos; não suprimir com `!` sem motivo.
- **LINQ:** múltiplas enumerações de `IEnumerable`; `Count()` quando `Any()` basta; `ToList()` desnecessário; consulta dentro de `Select`.
- **`string`:** concatenação em laço (`StringBuilder`/`string.Join`); comparação com `StringComparison` correto; texto de SQL ou JSON montado à mão.
- **Data e hora:** `DateTime.Now` espalhado dificulta testar e mistura fusos entre servidores; preferir `DateTimeOffset`/UTC e um relógio injetável (`TimeProvider` ou abstração). Se a **convenção da casa** é hora local do servidor, seguir, mas apontar quando o cálculo cruza fusos ou ambientes.
- **Dinheiro:** `decimal`, nunca `double`.
- **`IDisposable`:** `using`/`await using` em conexões, *streams* e leitores.
- **`static` mutável**, `new` de dependência na regra e *singletons* com estado.
- **Números e textos mágicos** (códigos de programa, status, IDs de enum): usar enum/constante; não amarrar regra a ID sem conferir o enum.
- **Nomes:** `PascalCase` para tipos e métodos públicos, `_camelCase` para campos privados, ou o padrão do projeto; **o nome do arquivo deve coincidir com o do tipo** (arquivos com nome divergente dificultam a busca); domínio em português, se o projeto assim o adota.
- **Recursos modernos** (*records*, *pattern matching*, `required`): quando a versão permitir e a leitura melhorar.
- Aprofundamento: `clean-code.md`, `nomenclatura.md`, `code-smells.md` e `memoria-e-gc.md`.

## 9. Testes

- **Descubra a pilha do projeto** (xUnit/NUnit; Moq/NSubstitute; Bogus; FluentAssertions; Testcontainers) e **escreva no padrão dela**: não introduza outra biblioteca de *mock*.
- **Regra de negócio alterada sem teste** novo ou ajustado: apontar, incluindo o **caminho de erro** (`Response.Errors`, exceções).
- **Padrão AAA** e nomes (ou `DisplayName`) que descrevem o comportamento, no idioma do projeto.
- **Teste que verifica a chamada errada** (`Verify` de um método diferente do que o código usa): o teste passa mesmo com o bug; conferir ao corrigir o código.
- **Testes só de domínio** (sem controlador, repositório, EF ou HTTP): regras em **SQL bruto e procedures não são cobertas**; pedir teste de integração (Testcontainers) ou validação em ambiente de teste.
- **Casos de borda:** nulo, lista vazia, limites, falha de dependência, data e hora.
- **Relógio e dados aleatórios** isolados (relógio injetável, *seed* fixa no gerador).
- **Dependência de ordem** e de estado compartilhado entre testes.
- **Integração:** `WebApplicationFactory`, banco isolado (container), serviços externos substituídos.
- **Cobertura alta com asserções fracas** não prova nada; conferir o **meta** do projeto, e não só o percentual.
- **CI:** se nenhum pipeline roda os testes no PR, pedir **evidência de que rodaram localmente**.
- Aprofundamento: `bugs-comuns.md` (testes que enganam).

## 10. Calibragem em projeto legado

Backends antigos têm serviços com milhares de linhas, SQL concatenado, `DateTime.Now` por todo lado e `.NET` fora de suporte. Se o revisor comentar tudo, o parecer vira ruído.

- Aponte o que o diff **introduz ou agrava**; em arquivo gigante, comente o **crescimento** causado pelo PR.
- **Não copie o padrão ruim vizinho** (SQL concatenado, `HttpClient` por chamada, `catch` que engole): se o PR toca um repositório com SQL bruto, **parametrize o que vier de fora**.
- **Segurança vence o padrão da casa:** injeção de SQL, segredo em arquivo versionado e dado pessoal em log são 🔴 mesmo quando "sempre foi assim".
- **Dívida estrutural** (classe gigante, .NET sem suporte, migração de framework): registre como **tarefa separada**, e não como bloqueio.
- **Contrato público** (rotas legadas, nomes de evento, versões de API): trate como inalterável sem alinhamento com os consumidores.
- **PR que mistura refatoração grande e funcionalidade:** sugerir dividir.

---

## Perguntas úteis para o PR

- O que acontece se esta chamada demorar, falhar ou for cancelada?
- Quantas consultas ao banco esta operação dispara com 1, 10 e 1000 itens?
- Algum valor vindo do cliente entra no SQL sem parâmetro?
- Esta gravação é confirmada? Em que caso a transação faz *rollback*?
- O usuário autenticado pode acessar *este* registro, ou a proteção está só no gateway?
- Este serviço tem o tempo de vida correto para o que ele guarda?
- Há teste para o caminho de erro e para a regra que mudou? Ele falharia se o código estivesse errado?
- Quem consome este contrato (front, fila, job) foi avisado da mudança?

## Como apontar no parecer

```
🔴 [bloqueante] src/Infrastructure/Repositories/RepositoryPessoa.cs:55, 60
Injeção de SQL: `letraInicial` e `nomePessoa` vêm do filtro do cliente e são
concatenados na consulta (`whereCondition += $" AND nome LIKE '%{nomePessoa}%'"`).
Um valor com aspas altera a consulta. Sugestão: passar os valores como parâmetros
(`FormattableStringFactory.Create(sql, args)` ou `FromSqlInterpolated`), mantendo
só constantes na string.

🟡 [importante] src/Domain/DomainServices/ServicePedido.cs:134
Bloqueio de thread: `GetBlocksAsync(...).Result` espera a chamada HTTP de forma
síncrona dentro da requisição, o que consome threads e arrisca *deadlock*. Sugestão:
tornar o método `async` e usar `await` até o controlador.

🟡 [importante] src/Application.API/Controllers/ReservaController.cs:72
A gravação pode ser descartada: nesta base, a transação por requisição só confirma
quando a ação devolve `Ok(Response)`/`BadRequest(Response)`. Aqui o retorno é `Ok(dto)`,
então o *commit* não acontece e nenhum erro aparece. Sugestão: devolver o `Response`
do serviço e cobrir o caminho de sucesso com teste de integração.

🟡 [importante] tests/ServicePedidoTests.cs:210
Teste verifica a chamada errada: o `Verify` confere `RemoveAsync`, mas o fluxo de
exclusão deveria chamar `EnviarEmailAsync`. O teste passa com o bug presente.
Sugestão: corrigir o código e ajustar o `Verify` para o método correto.
```
