# Banco de dados

Guia para revisar **consultas, acesso a dados, transações e mudanças de esquema** do PR: SQL cru, ORM, *procedures*, *scripts* de alteração e migrações. O banco é o recurso mais compartilhado e mais difícil de desfazer: um `UPDATE` errado em produção não tem *rollback* de deploy. Baseia-se na documentação do SQL Server e do EF Core, em *SQL Antipatterns* (Bill Karwin), *Use The Index, Luke* (Markus Winand) e *Refactoring Databases* (Ambler e Sadalage).

**Regra de ouro:** primeiro descubra **quem manda no esquema** (migrações do ORM, *scripts* manuais entregues a um DBA, banco legado de outro sistema) e **como o código chega ao banco** (ORM, SQL cru, *procedures*). Cobre **correção, segurança, consistência e segurança da mudança em produção**; desempenho só com cenário plausível de volume. Aponte o que o diff introduz ou agrava.

Temas vizinhos: injeção de SQL em `seguranca.md`; N+1, paginação e índices sob a ótica de desempenho em `desempenho.md`; EF Core e `async` em `csharp-dotnet.md`; transação e erro em `tratamento-de-erros.md`.

### Resumo de severidade

| Severidade | Quando |
|---|---|
| 🔴 bloqueante | SQL concatenado com valor externo; `UPDATE`/`DELETE` sem `WHERE` correto ou com `WHERE` que pega mais linhas que o previsto; *script* de esquema destrutivo sem *backup*/plano de volta (`DROP`, mudança de tipo com perda); mudança de esquema incompatível com a versão em produção durante o deploy; gravação em várias tabelas sem transação onde a falha deixa dado inconsistente; código que depende de tabela/coluna nova sem o *script* correspondente no PR |
| 🟡 importante | Consulta sem filtro ou paginação em tabela que cresce; `SELECT *` em código novo; função na coluna do `WHERE` impedindo índice; `NOLOCK` em leitura que decide regra; *script* não idempotente; coluna `NOT NULL` nova sem valor padrão em tabela com dados; consulta nova sem índice em tabela grande; *timeout* alterado para esconder lentidão; `Include` em cadeia trazendo dados demais |
| 🟢 nit | Alias pouco claro; formatação de SQL; `ORDER BY` por posição; comentário ausente em consulta complexa |
| 💡 sugestão | Índice coberto; CTE para legibilidade; *view*; *procedure* × consulta no código; teste de integração com banco real |

---

## 0. Antes de apontar: descubra como o projeto lida com o banco

| O que descobrir | Onde olhar | Por que muda o parecer |
|---|---|---|
| **Dono do esquema** | Migrações do ORM (`Migrations/`), pasta de *scripts* (`docs/sql`, `database/`, projeto SSDT), DBA externo, banco de outro sistema | Em projeto DB-first com *scripts* manuais, o *script* **é parte da entrega** e precisa estar no PR; com migrações, a migração precisa ser segura e reversível |
| **Forma de acesso** | EF Core (LINQ, `FromSqlInterpolated`, `FromSqlRaw`), Dapper, ADO.NET, *procedures* | Define onde mora a injeção, o N+1 e a transação |
| **Transação** | Unidade de trabalho por requisição, `SaveChanges` único, `BeginTransaction`, `TransactionScope` | Em transação por requisição, gravações do mesmo fluxo já são atômicas; fora dela, o revisor confere |
| **Banco e versão** | SQL Server, PostgreSQL, Oracle; versão; nível de compatibilidade | Sintaxe, `OFFSET/FETCH`, `STRING_AGG`, JSON, tipos |
| **Convenções** | Prefixos (`TB_`, `SP_`, `IX_`), `snake_case`/`PascalCase`, singular/plural, colunas de auditoria | Objeto novo segue o padrão (ver `nomenclatura.md`) |
| **Nível de isolamento e dicas** | Uso de `NOLOCK`/`READ UNCOMMITTED`, `SNAPSHOT`, `READPAST` | Se é padrão do projeto, aceite em relatórios; questione em leituras que decidem gravação |
| **Volume** | Tamanho das tabelas tocadas, crescimento, relatórios | Calibra severidade de índice, paginação e `SELECT *` |
| **Ambientes e deploy** | Ordem de deploy banco → aplicação, janela de manutenção, *pipeline* de banco | Mudança de esquema precisa conviver com a versão anterior do código durante o deploy |

---

## 1. Correção das consultas

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **`WHERE` errado ou ausente** | `UPDATE`/`DELETE` sem `WHERE`; `WHERE` com `OR` sem parênteses; filtro que esquece a chave do usuário, do período ou do status | Corrigir e, em *script* manual, conferir com `SELECT` antes e contagem esperada | 🔴 |
| **`JOIN` que multiplica linhas** | `JOIN` em relação 1:N gerando duplicatas; `DISTINCT` para "consertar" | `EXISTS`, agregação ou chave correta no `JOIN` | 🟡 |
| **`LEFT JOIN` anulado** | Condição da tabela da direita no `WHERE` (vira `INNER`) | Mover a condição para o `ON` | 🟡 |
| **`NULL`** | `coluna = NULL`, `NOT IN` com subconsulta que pode ter `NULL` (retorna vazio) | `IS NULL`, `NOT EXISTS` | 🟡 |
| **Datas** | `BETWEEN` com `datetime` perdendo o último dia; comparação com `GETDATE()` no fuso do servidor; conversão de texto | Intervalo semiaberto (`>= inicio AND < fimMais1Dia`); fuso explícito | 🟡 |
| **Ordenação** | Paginação sem `ORDER BY` determinístico (resultados repetidos ou pulados entre páginas) | `ORDER BY` com chave única no desempate | 🟡 |
| **`TOP 1` sem `ORDER BY`** | Escolha arbitrária de linha | Ordenação explícita | 🟡 |
| **Tipos** | Comparar `varchar` com `nvarchar` ou número com texto (conversão implícita, índice ignorado) | Parâmetro com o tipo da coluna | 🟢 (🟡 em tabela grande) |
| **Agregação** | `COUNT(coluna)` × `COUNT(*)`; `SUM` de coluna com `NULL` | Intenção explícita, `COALESCE` | 🟢 |

## 2. Segurança no acesso

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Concatenação** | Valor externo em SQL por `+`, `$"..."` passado a `FromSqlRaw`/`ExecuteSqlRaw`/`SqlCommand`/Dapper | `FromSqlInterpolated`, parâmetros (`@p`, `SqlParameter`) | 🔴 (ver `seguranca.md`) |
| **Lista em `IN`** | `IN (" + string.Join(",", ids) + ")` | Parâmetros por item, *table-valued parameter*, `STRING_SPLIT` com parâmetro, ou `Contains` no LINQ | 🔴 com texto; 🟢 com `List<int>` tipado |
| **Identificador dinâmico** | Nome de tabela, coluna ou `ORDER BY` vindo da requisição | Lista de valores permitidos | 🔴 |
| **Dado por usuário** | Consulta que não filtra pelo dono quando deveria | Filtro pelo usuário autenticado | 🔴 (IDOR, ver `seguranca.md`) |
| **Permissões** | *Script* com `GRANT` amplo, usuário da aplicação com `db_owner` | Menor privilégio | 🟡 |

## 3. Desempenho das consultas

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Sem filtro ou paginação** | Consulta nova que traz a tabela inteira para memória | Filtro e paginação no banco (`OFFSET/FETCH`, `Skip/Take` antes do `ToList`) | 🟡 |
| **`SELECT *`** | Em código novo, principalmente com colunas grandes | Só as colunas usadas; projeção (`Select`) no ORM | 🟡 em tabela larga; 🟢 nas demais |
| **Função na coluna filtrada** | `WHERE YEAR(data) = 2026`, `UPPER(nome) = ...`, `CONVERT(...)` na coluna | Reescrever como intervalo ou comparação direta (*sargable*) | 🟡 |
| **`LIKE '%texto%'`** | Busca com curinga no início em tabela grande | Aceitar com limite de resultados, ou índice de texto completo | 🟢 (🟡 em tabela grande e tela frequente) |
| **N+1** | Consulta dentro de laço; *lazy loading* em lista | Uma consulta com `JOIN`/`Include`/`IN` | 🟡 (ver `desempenho.md`) |
| **`Include` em cadeia** | `Include().ThenInclude()` trazendo grafos enormes; explosão cartesiana | Projeção, `AsSplitQuery`, consulta dedicada | 🟡 |
| **Rastreamento desnecessário** | Leitura somente para exibição com rastreamento do ORM | `AsNoTracking` | 🟢 |
| **Índice** | Consulta nova filtrando ou ordenando por coluna sem índice em tabela grande | Propor índice no *script*, com avaliação do custo de escrita | 🟡 |
| **Tabelas temporárias e cursores** | Cursor linha a linha; temporária sem índice com muitos dados | Operação baseada em conjunto | 🟢 (🟡 em volume) |
| **Timeout aumentado** | `CommandTimeout` maior para a consulta "não cair" | Investigar a consulta; aumentar só com justificativa | 🟡 |

## 4. Concorrência e transações

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Gravação multi-tabela sem transação** | Fora de unidade de trabalho, gravações que precisam ser atômicas | Transação única | 🔴 se a falha deixa inconsistência |
| **Transação longa** | Chamada HTTP, e-mail ou fila dentro da transação | Efeitos externos depois do *commit* (ou *outbox*) | 🟡 |
| **Verificar e depois gravar** (TOCTOU) | `SELECT` para ver se existe/está livre e depois `INSERT`/`UPDATE`, sem trava ou restrição | Restrição única, `UPDATE ... WHERE estado = esperado` checando linhas afetadas, *lock* adequado, *rowversion* | 🟡 (🔴 em reserva, saldo, vaga) |
| **Atualização perdida** | Duas edições simultâneas, a última sobrescreve | Concorrência otimista (`rowversion`, `ConcurrencyCheck`) | 🟡 quando a regra exige |
| **`NOLOCK` em decisão** | Leitura suja usada para decidir gravação ou cálculo financeiro | Isolamento padrão ou `SNAPSHOT` | 🟡 (aceitável em relatório, se é padrão do projeto) |
| **Ordem de travas** | Atualizar tabelas em ordens diferentes em fluxos distintos (*deadlock*) | Ordem consistente | 🟢 |

## 5. Mudanças de esquema (*scripts* e migrações)

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| ***Script* ausente** | Código usa tabela, coluna ou *procedure* nova e o PR não traz o *script*/migração | Incluir o artefato e registrar a ordem de deploy | 🔴 |
| **Destrutivo** | `DROP TABLE/COLUMN`, `TRUNCATE`, mudança de tipo com perda, `ALTER` que reescreve tabela grande | *Backup*, plano de volta, janela; remover em duas etapas (deixar de usar → remover depois) | 🔴 |
| **Incompatível com a versão anterior** | Renomear ou remover coluna que o código em produção ainda usa | Expandir e contrair: adicionar o novo, migrar o código, remover o antigo em release posterior | 🔴 |
| **`NOT NULL` sem padrão** | Coluna obrigatória nova em tabela com dados | `DEFAULT` ou preencher antes de restringir | 🟡 (o *script* falha) |
| **Não idempotente** | *Script* que falha ao rodar duas vezes | `IF NOT EXISTS`/`IF COL_LENGTH(...) IS NULL`, `CREATE OR ALTER` | 🟡 |
| **Sem transação ou sem abortar no erro** | *Script* em várias etapas que pode parar no meio | `BEGIN TRAN`/`COMMIT` e `SET XACT_ABORT ON` (SQL Server) | 🟡 |
| **Carga de dados** | `UPDATE` em massa sem lote em tabela grande | Lotes, fora do horário de pico | 🟡 |
| **Migração do ORM** | Migração gerada com `DropColumn`/`RenameColumn` inesperado; `Down` vazio; *snapshot* divergente | Revisar o SQL gerado (`dotnet ef migrations script`) | 🟡 (🔴 se destrutiva) |
| **Rastreabilidade** | *Script* sem referência à US, sem ordem de execução | Cabeçalho com US, objetivo, ordem e validação | 🟢 |
| **Índice novo** | Criação em tabela grande sem `ONLINE`/janela | Avaliar bloqueio | 🟢 (🟡 em tabela crítica) |

Um bom *script* entregue para execução manual traz: cabeçalho com a US e o objetivo, aviso de que deve rodar **antes** do deploy do código, seções idempotentes, transação com aborto no erro, e uma consulta de verificação ao final.

## 6. Mapeamento no ORM

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Mapeamento divergente** | `[Column]`, tamanho, tipo ou nulabilidade diferente do banco | Alinhar com o esquema real | 🟡 (erro em execução) |
| **Precisão de decimal** | `decimal` sem precisão configurada | `HasPrecision`/`[Column(TypeName = "decimal(18,2)")]` | 🟡 em valor monetário |
| **Chave e relacionamento** | Relação mapeada como opcional sendo obrigatória (ou o contrário) | Corrigir | 🟡 |
| **Entidade exposta na API** | Entidade do ORM recebida ou devolvida pelo controlador | DTO (atribuição em massa, ver `seguranca.md`) | 🟡 |
| **Código gerado** | `*.Designer.cs`, `ModelSnapshot` | Não revisar linha a linha; conferir só se a migração faz o esperado | — |

## 7. O que não apontar

- `NOLOCK` em consulta de relatório ou listagem, quando é padrão documentado do projeto.
- SQL cru em projeto DB-first que adota essa abordagem, desde que parametrizado.
- `SELECT *` em `EXISTS` ou em tabela pequena e estável.
- Formatação e caixa de palavras-chave do SQL.
- Ausência de índice em tabela pequena ou de configuração.
- `IN` com lista de inteiros tipada concatenada (sugira 🟢 a forma parametrizada, sem bloquear).
- Código gerado de migração.

## 8. Calibragem em projeto legado

Bases legadas costumam ter SQL cru extenso com tabelas temporárias, `NOLOCK` em várias consultas, poucas transações explícitas (dependem de unidade de trabalho), *scripts* manuais fora do controle de versão e entidades expostas em controladores.

- Cobre **as consultas e *scripts* novos ou alterados**.
- **Padrão inseguro copiado** (concatenação): 🔴 no trecho novo, mesmo que o vizinho faça igual.
- **`NOLOCK` copiado** em leitura que decide gravação: 🟡; em listagem, siga o padrão.
- ***Script* de esquema:** sempre exigido no PR quando o código depende dele; se o projeto ainda não versiona *scripts*, sugira começar pela pasta de documentação.
- **Refatorar consultas antigas:** tarefa separada, com medição antes e depois.

---

## Perguntas úteis para o PR

- Quantas linhas este `UPDATE`/`DELETE` afeta? Como foi conferido?
- Esta consulta continua rápida com 10 vezes mais dados?
- O valor do usuário chega ao SQL como parâmetro?
- Se a segunda gravação falhar, o que fica no banco?
- Dois usuários fazendo isto ao mesmo tempo: o que acontece?
- A versão do código em produção continua funcionando depois que este *script* rodar, e antes do deploy novo?
- O *script* pode rodar duas vezes sem erro? Como se desfaz?

## Como apontar no parecer

```
🔴 [bloqueante] database/scripts/2026-11_status-contrato.sql:18
Mudança incompatível com a versão em produção: o script renomeia `DS_STATUS` para
`DS_SITUACAO`, mas o código atual (ainda em produção durante o deploy) lê `DS_STATUS`.
Sugestão: adicionar a coluna nova e copiar os dados neste release, mudar o código para
a nova, e remover a antiga num release posterior.

🔴 [bloqueante] src/Infrastructure/Repositories/RepositorioPedido.cs (script ausente)
O repositório passa a ler `TB_PEDIDO.DT_CANCELAMENTO`, mas o PR não traz o script que
cria a coluna. Sem ele, a consulta falha em execução. Sugestão: incluir o script
idempotente e registrar no CHANGELOG que ele roda antes do deploy.

🟡 [importante] src/Infrastructure/Repositories/RepositorioReserva.cs:210-232
Verificar e depois gravar: o método consulta se a sala está livre e depois insere a
reserva, sem trava nem restrição. Duas requisições simultâneas reservam a mesma sala.
Sugestão: restrição única no banco, ou `INSERT ... WHERE NOT EXISTS` conferindo as
linhas afetadas.

🟡 [importante] src/Infrastructure/Repositories/RepositorioAgenda.cs:88
Índice ignorado: `WHERE CONVERT(date, DT_INICIO) = @dia` aplica função na coluna.
Sugestão: `WHERE DT_INICIO >= @dia AND DT_INICIO < DATEADD(day, 1, @dia)`.
```

---

## Referências

- Microsoft: documentação do SQL Server (isolamento, `XACT_ABORT`, índices, `OFFSET/FETCH`) e do EF Core (consultas SQL cruas, desempenho, migrações, concorrência).
- Bill Karwin, *SQL Antipatterns* (2010; 2ª ed., 2022).
- Markus Winand, *Use The Index, Luke!* (use-the-index-luke.com): consultas *sargable* e paginação.
- Scott Ambler e Pramod Sadalage, *Refactoring Databases* (2006): expandir e contrair, mudanças evolutivas de esquema.
- Martin Fowler, *Evolutionary Database Design*.
