# Contratos de API e integrações

Guia para revisar **o que um sistema promete a outro**: endpoints HTTP, formatos de requisição e resposta, filtros e paginação, versionamento, mensagens de fila e a ordem de publicação entre backend e frontend. Contrato quebrado não aparece no build de quem mudou: aparece em produção, no consumidor. Baseia-se nas diretrizes de API da Microsoft (*REST API Guidelines*) e do Google (*API Design Guide*), na RFC 9110 (semântica HTTP), na RFC 9457 (*Problem Details*), na OpenAPI e em *Enterprise Integration Patterns* (Hohpe e Woolf).

**Regra de ouro:** para cada mudança, pergunte **quem consome isto e o que acontece com ele no dia do deploy**. Siga o estilo de API do projeto (rotas, versionamento, filtros, formato de erro), mesmo que não seja o REST "ideal". Mudança que quebra consumidor sem versão nova nem coordenação é o achado mais grave deste guia.

Temas vizinhos: autenticação, autorização e atribuição em massa em `seguranca.md`; códigos de erro e mensagens em `tratamento-de-erros.md`; nomes de rotas, DTOs e eventos em `nomenclatura.md`; paginação sob a ótica de desempenho em `desempenho.md`; mudanças de esquema em `banco-de-dados.md`.

### Resumo de severidade

| Severidade | Quando |
|---|---|
| 🔴 bloqueante | Mudança incompatível em contrato **com consumidores** sem nova versão nem coordenação (campo removido ou renomeado, tipo alterado, campo novo obrigatório na entrada, rota ou verbo alterados, semântica alterada); mensagem de fila com formato incompatível com consumidores em execução; frontend publicado dependendo de endpoint que ainda não existe no backend, sem registro da dependência |
| 🟡 importante | Versão nova sem motivo (mudança compatível) ou versão antiga removida sem aviso; contrato novo fora do padrão do projeto (rota, formato de erro, paginação); entidade do ORM exposta como contrato; lista sem paginação; filtro em formato diferente do esperado pelo endpoint; código HTTP incoerente; operação de escrita não idempotente onde há *retry*; documentação (Swagger/OpenAPI) divergente |
| 🟢 nit | Nome de campo inconsistente com o restante do contrato; exemplo ausente no Swagger; descrição faltando |
| 💡 sugestão | *Problem Details*; cabeçalho de depreciação; teste de contrato; idempotência por chave |

---

## 0. Antes de apontar: descubra o estilo de contrato do projeto

| O que descobrir | Onde olhar | Por que muda o parecer |
|---|---|---|
| **Consumidores** | Frontends, outros backends, integrações, gateway, robôs, relatórios; `AGENTS.md`, diagrama de integrações | Contrato interno com um consumidor deployado junto é flexível; contrato com terceiros, não |
| **Versionamento** | `[ApiVersion]`/`MapToApiVersion`, `?api-version=`, `/v1/`, cabeçalho | Alguns projetos sobem a versão **a cada mudança de endpoint**; siga a regra local e confira se o consumidor chama a versão certa |
| **Estilo de rota** | Recursos no plural, kebab-case, verbos na rota ou não, rotas aninhadas | Contrato novo segue o vizinho |
| **Filtros, ordenação e paginação** | Query string, corpo, ou **cabeçalhos** (`Filters`, `Pagination`, `OrderBy`); cabeçalhos de resposta com total e páginas | O consumidor precisa mandar no formato do endpoint; misturar formatos é erro comum |
| **Envelope de resposta** | `Response { result, errors }`, `ProblemDetails`, objeto puro | Respostas novas no mesmo envelope |
| **Gateway** | API gerenciada (Sensedia, Azure APIM, Kong): rotas publicadas, políticas, *rate limit* | Rota nova pode exigir publicação no gateway, fora do código |
| **Documentação** | Swagger/OpenAPI gerado, coleções, `CHANGELOG.md` | Divergência entre documentação e código engana consumidores |
| **Mensageria** | Service Bus, RabbitMQ, Kafka: tópicos, filas, formato e versão das mensagens | Produtores e consumidores são publicados em momentos diferentes |
| **Ordem de deploy** | `CHANGELOG`, notas de release, `AGENTS.md` | Backend antes do frontend; esquema antes do código; consumidor tolerante antes de produtor novo |

---

## 1. Compatibilidade (o que quebra consumidores)

| Mudança | Compatível? | Severidade se sem versão/coordenação |
|---|---|---|
| Adicionar campo **opcional** na resposta | Sim (se o consumidor ignora campos desconhecidos) | — |
| Adicionar endpoint novo | Sim | — |
| Adicionar campo **opcional** na entrada, com padrão seguro | Sim | — |
| Remover ou renomear campo da resposta | **Não** | 🔴 |
| Mudar tipo de campo (`int` → `string`, objeto → lista, data em outro formato) | **Não** | 🔴 |
| Tornar obrigatório um campo de entrada | **Não** | 🔴 |
| Mudar rota, verbo HTTP ou nome de parâmetro | **Não** | 🔴 |
| Mudar significado sem mudar o formato (status `2` passa a significar outra coisa, valor em centavos em vez de reais, filtro passa a incluir inativos) | **Não**, e é o mais perigoso | 🔴 |
| Adicionar valor novo a enum devolvido | Depende: consumidores com `switch` exaustivo quebram | 🟡 |
| Mudar código HTTP de sucesso ou de erro | Depende do consumidor | 🟡 |
| Mudar ordenação padrão ou tamanho padrão da página | Depende | 🟡 |
| Validação nova mais restritiva na entrada | Pode quebrar chamadas que antes passavam | 🟡 |

**Saída para mudança incompatível:** nova versão do endpoint mantendo a anterior; ou campo novo convivendo com o antigo (expandir e contrair); ou deploy coordenado com todos os consumidores, registrado no PR.

## 2. Versionamento

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Quebra sem versão** | Mudança incompatível na versão existente | Versão nova (no esquema do projeto) | 🔴 |
| **Consumidor na versão errada** | Frontend atualizado chama a versão antiga, ou continua chamando versão que mudou | Atualizar a versão no consumidor, no mesmo conjunto de entregas | 🔴 se quebra; 🟡 se só não usa o novo |
| **Versão antiga removida** | Endpoint ou versão apagada com consumidores possivelmente ativos | Depreciar primeiro (`[Obsolete]`, `Deprecated = true`, cabeçalho `Deprecation`/`Sunset`), remover depois | 🔴 se há consumidor; 🟡 se não confirmado |
| **Versão nova desnecessária** | Versão criada para mudança compatível, em projeto que versiona só quebras | Manter a versão | 🟢 |
| **Versões acumuladas** | Dezenas de versões sem depreciação | Plano de limpeza (tarefa separada) | 💡 |

## 3. Desenho de endpoints

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Verbo e semântica** | `GET` que altera estado; `POST` para leitura sem motivo; `DELETE` com corpo | Verbo coerente (RFC 9110); siga o padrão do projeto em exceções conhecidas | 🟡 para `GET` que grava |
| **Rotas** | Verbo na rota (`/obter-reservas`) onde o projeto usa recursos; inconsistência com rotas vizinhas | `/reservas`, `/reservas/{id}`, `/reservas/{id}/cancelamento` | 🟢 |
| **Idempotência** | `PUT`/`DELETE` não idempotentes; `POST` repetido por *retry* duplicando criação | Chave de idempotência, verificação de duplicidade | 🟡 (🔴 em pagamento, envio, criação com efeito externo) |
| **Lista sem paginação** | Endpoint novo que devolve coleção ilimitada | Paginação no padrão do projeto, com limite máximo de página | 🟡 |
| **Filtro no formato errado** | Cliente manda em query o que o endpoint lê do cabeçalho (ou o contrário); operador não suportado | Seguir o contrato do endpoint | 🔴 se o filtro é ignorado em silêncio e devolve dados demais |
| **Operações em lote** | Lote sem limite de itens, sem resultado por item | Limite e resposta com sucesso/falha por item | 🟡 |
| **Operações longas** | Requisição síncrona que pode passar do *timeout* do gateway | 202 + consulta de status, ou fila | 🟡 |
| **Arquivos** | *Download* sem `Content-Type`/`Content-Disposition`; *upload* sem limite | Cabeçalhos corretos; limite de tamanho | 🟡 |

## 4. Formato de requisição e resposta

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Entidade como contrato** | Entidade do ORM no `[FromBody]` ou no retorno | DTO de entrada e de saída | 🟡 (atribuição em massa e acoplamento ao banco) |
| **Envelope diferente** | Resposta nova fora do envelope do projeto | Mesmo envelope | 🟡 |
| **Nomes e casing** | `camelCase` × `PascalCase` misturados no JSON; o mesmo conceito com nomes diferentes | Padrão do serializador e do projeto | 🟢 (🟡 em contrato público) |
| **Datas** | Data sem fuso, formato local (`dd/MM/yyyy`) em JSON, `DateTime` sem `Kind` | ISO 8601; deixar claro se é data, data-hora local ou UTC | 🟡 |
| **Números e dinheiro** | Valor monetário em `double`; identificadores grandes como número em JSON consumido por JavaScript | `decimal` no back; texto para IDs acima de 2^53 | 🟡 |
| **Enums** | Enum como número sem documentação; texto que muda com renomeação | Valores explícitos e documentados; estáveis | 🟢 |
| **Nulos** | Campo que às vezes vem `null`, às vezes some | Contrato explícito | 🟢 |
| **Dados em excesso** | Resposta devolve campos que a tela não usa, inclusive dados pessoais | Projeção mínima | 🟡 (ver `seguranca.md`) |

## 5. Erros no contrato

- **Código HTTP coerente** com o motivo (400, 401, 403, 404, 409, 422, 500), seguindo o padrão do projeto. 🟡 em contrato novo
- **Formato de erro único** (envelope do projeto ou *Problem Details*), com mensagem segura e, se houver, código de erro estável que o consumidor possa tratar. 🟡
- **Consumidor trata os erros possíveis** do endpoint novo, não só o sucesso. 🟡 (ver `tratamento-de-erros.md`)
- **Erro como valor:** se a camada HTTP do frontend devolve erro no canal de sucesso, o consumidor confere. 🟡

## 6. Mensageria e eventos

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Formato incompatível** | Campo removido ou renomeado em mensagem com consumidores em execução | Versão no corpo ou nas propriedades da mensagem; consumidor tolerante antes do produtor novo | 🔴 |
| **Consumidor intolerante** | Desserialização que falha com campo desconhecido | Ignorar campos desconhecidos | 🟡 |
| **Idempotência do consumidor** | Mensagem reentregue processada duas vezes | Chave de deduplicação, operação idempotente | 🟡 (🔴 com efeito financeiro) |
| **Ordem** | Consumidor que assume ordem que a fila não garante | Sessões, versão do registro, ou tolerância a fora de ordem | 🟡 |
| **Mensagem envenenada** | Erro que reenvia para sempre | *Dead-letter* após N tentativas e alerta | 🟡 |
| **Nome de evento** | Evento no imperativo, comando no passado | Evento: fato ocorrido (`ReservaCriada`); comando: ordem (`CriarReserva`) | 🟢 |
| **Publicação dentro da transação** | Publica antes do *commit* e a transação falha | Publicar depois do *commit* ou *outbox* | 🟡 |

## 7. Coordenação entre sistemas

- **Ordem de publicação** registrada no PR ou no `CHANGELOG`: backend antes do frontend; *script* de banco antes do backend; consumidor de fila tolerante antes do produtor novo. 🟡 se ausente e há dependência
- **Frontend dependente de endpoint novo:** o PR cita o PR ou a versão do backend. 🔴 se publicado antes
- **Gateway:** rota, versão ou política nova publicada no gerenciador de API. 🟡
- **Documentação:** Swagger/OpenAPI coerente; anotação de depreciação; `CHANGELOG` com a mudança de contrato. 🟢
- **Variáveis de ambiente e URLs** de integração novas em todos os ambientes. 🟡

## 8. O que não apontar

- Estilo REST "puro" quando o projeto tem padrão próprio consistente (verbos na rota, filtros em cabeçalho, versão por endpoint).
- Versão nova por mudança compatível, se o projeto sobe a versão a cada mudança.
- Ausência de *Problem Details* em projeto com envelope próprio.
- Campo opcional novo na resposta.
- Ausência de paginação em lista pequena e limitada por natureza (tipos, status, configurações).
- Contrato interno entre partes publicadas juntas, quando o projeto documenta isso.

## 9. Calibragem em projeto legado

Bases antigas costumam ter dezenas de versões ativas por endpoint, verbos na rota, entidades expostas em controladores, filtros em cabeçalhos com formatos diferentes por endpoint, documentação desatualizada e frontends que chamam versões antigas.

- Cobre **o contrato novo ou alterado** pelo diff, e o consumidor alterado junto.
- Mudança incompatível continua 🔴, mesmo em projeto com histórico de quebras.
- Entidade exposta: 🟡 em endpoint **novo**; nos existentes, tarefa separada.
- Limpeza de versões antigas e padronização de rotas: 💡 como tarefa própria, com levantamento de consumidores.

---

## Perguntas úteis para o PR

- Quem consome este endpoint ou esta mensagem? Todos continuam funcionando no dia do deploy?
- Esta mudança é compatível? Se não, há versão nova ou coordenação registrada?
- O consumidor chama a versão certa, com filtros e paginação no formato do endpoint?
- O significado de algum campo mudou, mesmo sem mudar o formato?
- O que o backend devolve em cada erro, e o consumidor trata?
- Esta operação pode ser repetida por *retry* sem duplicar efeito?
- Em que ordem os sistemas precisam ser publicados? Isso está escrito?

## Como apontar no parecer

```
🔴 [bloqueante] src/Api/Dtos/ContratoResumoDto.cs:12
Quebra de contrato: `ValorTotal` foi renomeado para `Total` na versão atual do
endpoint `GET /contratos/{id}/resumo`. O frontend e o relatório continuam lendo
`ValorTotal` e passarão a exibir vazio. Sugestão: criar a versão nova com o campo
renomeado e manter a anterior, ou devolver os dois campos até os consumidores migrarem.

🔴 [bloqueante] src/app/contratos/contrato.service.ts:40
Dependência de backend não publicado: o serviço chama `api-version=9.0` de
`/contratos/aditivos`, que só existe no PR do backend ainda aberto. Sugestão: registrar
a dependência no CHANGELOG e publicar o backend antes deste frontend.

🟡 [importante] src/Api/Controllers/PagamentoController.cs:55
Idempotência: o `POST /pagamentos` é chamado com *retry* pelo gateway, e uma repetição
cria um segundo pagamento. Sugestão: aceitar uma chave de idempotência e devolver o
pagamento já criado quando a chave se repetir.

🟡 [importante] src/Integracao/Mensagens/AlunoMatriculadoMensagem.cs:8
Mensagem com campo obrigatório novo (`TurmaId`): consumidores ainda na versão anterior
descartam a mensagem por falha de desserialização? Sugestão: tornar o campo opcional
nesta release e publicar os consumidores tolerantes antes de tornar obrigatório.
```

---

## Referências

- Microsoft, *REST API Guidelines* e documentação de versionamento de APIs no ASP.NET Core.
- Google, *API Design Guide* (compatibilidade, paginação, erros).
- RFC 9110 (semântica HTTP), RFC 9457 (*Problem Details*), RFC 8594 (cabeçalho `Sunset`).
- OpenAPI Specification.
- Gregor Hohpe e Bobby Woolf, *Enterprise Integration Patterns* (2003): mensagens, consumidor idempotente, *dead-letter*.
- Martin Fowler, *Tolerant Reader* e *Parallel Change* (expandir e contrair).
