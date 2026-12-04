# Arquitetura

Guia para avaliar se a mudança **se encaixa no desenho do sistema**. Use quando o diff cria módulos, move responsabilidades, altera dependências, expõe ou consome contratos, mexe em dados ou integra com outros sistemas, ou introduz um padrão novo.

**Regra de ouro:** a arquitetura do projeto manda. Antes de criticar, descubra o estilo, as camadas e as convenções que já existem. Não proponha padrão novo sem diagnóstico do projeto: **simplicidade primeiro**. O comentário de arquitetura é, quase sempre, uma **pergunta de design**, e não uma ordem; decisões estruturais grandes pertencem ao time (ver seção 11).

**Severidade de referência (resumo):** 🔴 quebra de camada em área central, dependência circular, regra de segurança só no front, contrato quebrado sem aviso, transação ou dado inconsistente; 🟡 responsabilidade no lugar errado, acoplamento evitável, integração sem tolerância a falha, abstração sem uso; 🟢 oportunidade de simplificação ou de nome; 💡 evolução opcional.

---

## 0. Antes de revisar: descubra a arquitetura do projeto

Leia, na ordem, o que existir: `AGENTS.md`/`CLAUDE.md`, documento de arquitetura (`docs/arquitetura*`), registros de decisão (ADRs), `README`, a estrutura de pastas e dois ou três arquivos vizinhos à mudança.

| Pergunta | Onde olhar | Muda o quê |
|---|---|---|
| Qual é o estilo? (camadas, Clean/Hexagonal, DDD, modular monolith, microsserviços, MVC, feature modules) | Pastas, projetos/solutions, documentação | Qual dependência é permitida e onde cada regra mora |
| Quais são as camadas e a direção das dependências? | Referências entre projetos/módulos, `using`/`import` | O que é quebra de camada e o que é normal |
| Onde moram regra de negócio, acesso a dados e contratos? | Serviços, repositórios, DTOs, controladores | Para onde mover o que estiver fora do lugar |
| Como o sistema fala com outros? (HTTP, fila, banco compartilhado) | Clientes HTTP, mensageria, configuração | O que exige tolerância a falha e idempotência |
| Há padrões adotados? (Repository, CQRS, mediador, *unit of work*) | Código existente | Se um padrão novo é consistente ou estranho |
| O que o projeto já decidiu evitar? | Seção "o que evitar" e ADRs | O que citar como regra do projeto |
| Qual a idade e o estado? (legado, em migração, novo) | Versões, `CHANGELOG`, dívida registrada | Calibragem (seção 11) |

Se o projeto tem documento de arquitetura, **cite-o** no comentário. Se o PR **muda** a arquitetura, o documento também precisa mudar.

## 1. Responsabilidade única e coesão

- Cada classe, módulo ou componente tem **um motivo para mudar**?
- Nomes genéricos (`Manager`, `Helper`, `Utils`, `Common`, `Service` que faz tudo) costumam esconder várias responsabilidades.
- Arquivo ou classe que cresce a cada PR é candidato a divisão.
- Classe "orquestradora" que conhece detalhes de todos os outros (*God Object*): ver `antipadroes.md`.
- **Pergunta útil:** "Se esta regra mudar, quantos lugares precisam ser editados?"

## 2. Acoplamento e direção das dependências

- As dependências apontam **na direção certa**: apresentação depende de aplicação; aplicação depende de domínio e de abstrações; infraestrutura implementa as abstrações; **nunca o contrário**.
- **Dependência circular** entre módulos, projetos ou arquivos: apontar o ciclo.
- Apresentação conhecendo detalhes de persistência, ou o domínio conhecendo detalhes de framework (ORM, HTTP, biblioteca de UI).
- **Dependência de detalhe:** código de negócio preso a uma biblioteca específica sem necessidade.
- Estado global, armazenamento compartilhado, `static` mutável ou *service locator* como canal entre partes que deveriam se comunicar por contrato.
- **Acoplamento temporal:** métodos que só funcionam se forem chamados numa ordem não explícita.

## 3. Camadas e limites

- A regra de negócio fica na camada de negócio, e não em controladores, componentes de tela, repositórios ou entidades de transporte.
- **Camada fina na borda:** controlador e componente recebem, delegam e devolvem; não decidem regra.
- **Contratos entre camadas** com modelos próprios (DTOs, *view models*); sem expor a estrutura interna (entidade do banco na API, resposta crua de terceiro na tela).
- **Fronteiras com sistemas externos** isoladas em um adaptador ou serviço, para que troca de fornecedor ou de versão não espalhe mudanças.
- **Camada *pass-through*** (só repassa chamadas): custo sem benefício; perguntar qual problema ela resolve.
- **Mistura de níveis de abstração** no mesmo arquivo (decisão de negócio ao lado de detalhe de formatação ou de SQL).

## 4. Estilos arquiteturais: o que procurar em cada um

| Estilo | O que conferir |
|---|---|
| **Em camadas (N-tier)** | A chamada só desce; a camada de dados não sobe; sem atalho da tela ao banco |
| **Clean/Hexagonal/Onion** | O domínio não depende de infraestrutura; portas (interfaces) no centro, adaptadores nas bordas; DI na composição |
| **DDD** | Linguagem do domínio nos nomes; agregados com fronteira de consistência; regras dentro do domínio (evitar modelo anêmico quando o projeto o adota); contextos delimitados sem vazamento de modelo |
| **Modular monolith** | Módulos se comunicam por contratos públicos; sem acesso às tabelas ou classes internas de outro módulo |
| **Microsserviços** | Dono único do dado; sem banco compartilhado; contratos versionados; tolerância a falha entre serviços |
| **CQRS / eventos** | Comando e consulta separados com motivo; eventos com contrato estável; consistência eventual assumida |
| **MVC/MVVM e front em *feature modules*** | Tela fina, estado no lugar certo, módulos por funcionalidade (ver `angular.md`) |

Não exija um estilo que o projeto não adota. Um projeto de camadas simples **não** precisa de DDD só porque a revisão conhece DDD.

## 5. Princípios SOLID, em perguntas

| Princípio | Pergunta para o PR | Sinal no diff |
|---|---|---|
| **S** (responsabilidade única) | Há mais de um motivo para mudar? | Método que valida, calcula, grava e notifica |
| **O** (aberto/fechado) | Adicionar um caso exige editar vários lugares? | `switch`/`if` repetido por tipo em muitos arquivos |
| **L** (substituição de Liskov) | A subclasse pode ser usada no lugar da base sem surpresa? | Override que lança `NotSupported` ou muda o contrato |
| **I** (segregação de interfaces) | O consumidor depende de métodos que não usa? | Interface gorda com implementações vazias |
| **D** (inversão de dependência) | O alto nível depende de abstrações? | `new` de dependência dentro da regra de negócio |

Use como **guia de conversa**, com proporção ao tamanho do problema. Não crie interface para classe com uma única implementação **sem motivo** (teste, fronteira externa, troca real).

## 6. Padrões de projeto: só com diagnóstico

- Padrão novo (Repository, Factory, Strategy, CQRS, mediador, *decorator*, *specification*) precisa responder a um problema **concreto e presente**.
- **Pergunta:** "Qual dor isto resolve hoje?" Se a resposta é "pode ser útil depois", é generalização prematura.
- Padrão copiado de outro projeto sem adaptação ao contexto.
- **Camada ou abstração sem segundo uso**: interface, fábrica ou configuração para um caso só.
- **Repository sobre ORM** que apenas repassa `Add/Find/Remove` sem regra: perguntar o ganho.
- Comparar sempre com a **solução mais simples** que resolveria o caso.

## 7. API e contratos

- **Contrato** da API (rotas, verbos, nomes, códigos de status, formato de erro) consistente com o resto do sistema.
- **Mudança que quebra consumidores** (campo removido ou renomeado, tipo alterado, obrigatoriedade nova): há versionamento, aviso ou plano de transição? Quem consome foi avisado?
- **Ordem de publicação:** mudança do front que depende de endpoint novo exige o backend publicado antes; registrar a dependência no PR e no `CHANGELOG`.
- **Idempotência** em operações repetíveis (`PUT`, `DELETE`, reenvios); `POST` com efeito duplicado em *retry*.
- **Paginação, filtros e ordenação** com contrato definido; coleções sem limite.
- **DTOs de entrada e saída separados** da entidade; validação na borda.
- **Erros padronizados**, sem vazar detalhe interno (ver `tratamento-de-erros.md`).
- **Documentação do contrato** (Swagger/OpenAPI) atualizada.

## 8. Dados e persistência

- **Dono do dado:** quem escreve e quem lê; acesso direto ao banco de outro módulo ou serviço é acoplamento forte.
- **Fronteira de transação:** onde começa e termina; operação em vários passos sem transação ou compensação deixa dado inconsistente. 🔴 em fluxo financeiro ou de alocação.
- **Migrações:** reversíveis, testadas, compatíveis com a versão anterior durante a publicação; sem apagar coluna em uso.
- **Consistência e concorrência:** controle de versão (concorrência otimista) quando duas pessoas editam o mesmo registro.
- **Fonte única da verdade:** o mesmo dado em dois lugares diverge; estado derivado guardado em vez de calculado.
- **Cache** com estratégia de invalidação e validade.
- **Índices e consultas**: mudança em filtro frequente sem índice (ver `desempenho.md`).
- **Dados pessoais:** necessidade, retenção e quem acessa.

## 9. Integrações, mensageria e resiliência

- **Fronteira isolada:** cliente de sistema externo atrás de adaptador, com modelo próprio.
- **Tolerância a falha:** tempo limite, nova tentativa com espera crescente e limite, *circuit breaker* quando o volume pede, comportamento degradado.
- **Idempotência do consumidor** em filas e eventos: a mesma mensagem processada duas vezes não pode duplicar efeito.
- **Mensagens com falha:** fila de erros (*dead letter*), reprocessamento e alerta.
- **Ordem e consistência eventual:** o código assume ordem que a fila não garante?
- **Atomicidade entre banco e mensagem:** gravar e publicar sem *outbox* pode perder ou duplicar evento.
- **Chamadas síncronas em cadeia** entre serviços: falha e latência se somam.
- **Operações em lote** com várias chamadas independentes: falha parcial é resultado esperado e precisa ficar visível.
- **Contratos de eventos** versionados e compatíveis.
- **Observabilidade:** log estruturado sem dados pessoais, identificador de correlação, métricas das integrações.

## 10. Segurança, configuração e operação

- **Autorização na camada certa:** no backend; interface e menu são conveniência. 🔴 se a regra só existe no front.
- **Fronteiras de confiança:** toda entrada externa é validada; nada vindo do cliente é confiável (perfil, preço, identificador).
- **Segredos fora do código e fora de arquivos versionados** (arquivo de configuração, `appsettings`, `environment`); usar cofre e serviço de configuração conforme o padrão do projeto.
- **Configuração por ambiente**, sem `if (ambiente)` espalhado; chave nova em todos os ambientes.
- ***Feature flag*** para funcionalidade de risco ou de entrega gradual, com plano de remoção.
- **Identidade e permissões** com princípio do menor privilégio (conta de serviço, escopos).
- **Operação:** observabilidade suficiente, *health check*, tratamento de falha de dependência, registro de auditoria quando a regra de negócio exige.
- Aprofundamento: `seguranca.md`, `tratamento-de-erros.md`.

## 11. Evolução, decisões e legado

- **Dívida técnica consciente:** se o PR escolhe um atalho, deve registrar o motivo e o plano de correção (comentário, item no board, ADR).
- **Decisão estrutural** (novo estilo, nova biblioteca central, mudança de camada, novo banco ou fila): deve virar **ADR ou discussão de time**, e não ser decidida num comentário de PR. Sugira abrir a discussão.
- **Legado:** apontar o que o diff **introduz ou agrava**; não exigir reescrita. Preferir evolução gradual (por exemplo, isolar a parte nova atrás de uma interface e migrar por fatias, em vez de reescrever tudo).
- **PR que mistura refatoração estrutural e funcionalidade:** sugerir dividir.
- **Dependência nova:** necessária? mantida? licença? tamanho? já existe equivalente no projeto?
- **Migração grande** (framework, biblioteca, estilo) em PR próprio, com plano e reversão.
- **Documentação de arquitetura** atualizada quando o desenho muda.

## 12. Testabilidade como sintoma

- Código difícil de testar costuma ter problema de acoplamento: dependências criadas por dentro (`new`), estado global, efeitos colaterais misturados com regra, acesso direto ao relógio, ao banco ou à rede.
- Funções puras e dependências injetadas facilitam a verificação.
- Teste que precisa de muita preparação (*setup*) revela classe com dependências demais.
- A regra central do domínio deve ser testável **sem** banco, rede ou framework.

## 13. Notas por tecnologia

### .NET / back-end em C#
- **Camadas e projetos:** a referência entre projetos segue a direção permitida (apresentação → aplicação → domínio; infraestrutura implementa as abstrações); o domínio não referencia EF Core, ASP.NET nem clientes HTTP.
- **Controlador fino:** valida, chama um caso de uso/serviço e devolve resultado; sem regra nem acesso a dados.
- **Injeção de dependência:** tempos de vida corretos (`Singleton` não captura `Scoped`; `DbContext` é `Scoped`); registro na composição, sem *service locator*.
- **EF Core:** entidades de domínio x modelos de persistência; consultas na infraestrutura; sem `IQueryable` vazando para a apresentação; transação explícita em operações de vários passos; migrações versionadas.
- **Mediador e CQRS (ex.: MediatR):** só se resolvem uma dor concreta; handlers que apenas repassam a um serviço são camada extra.
- **Contratos:** DTOs separados, versionamento de API, Swagger atualizado, erros padronizados.
- **Configuração e segredos:** serviço de configuração e cofre, nunca segredo em `appsettings` versionado.
- **Observabilidade:** log estruturado, correlação, sem dados pessoais.
- Aprofundamento: `csharp-dotnet.md`.

### Front-end
Arquitetura de tela, módulos, estado e HTTP: ver `angular.md` (seções 3, 5, 6, 7 e 8).

---

## Perguntas por tipo de mudança

| O PR... | Pergunte |
|---|---|
| Cria um **módulo/pasta** | Onde o vizinho está? Quem depende dele? Há ciclo? |
| Cria um **endpoint** | O contrato segue o padrão? Quem consome? Há versionamento, idempotência e paginação? |
| Cria uma **tabela/coluna** | Quem é dono do dado? A migração é reversível? Há índice para os filtros? |
| Cria uma **integração** | O que acontece se falhar ou demorar? É idempotente? Quem é avisado? |
| Adiciona uma **dependência** | Qual problema resolve? Já existe algo equivalente? |
| Introduz um **padrão** | Qual dor resolve hoje? Qual a alternativa mais simples? |
| Move uma **regra** de lugar | Todos os chamadores foram atualizados? Há teste da regra? |
| Altera um **contrato** | Quem quebra? Qual a ordem de publicação? |

## Como apontar no parecer

```
🟡 [importante] src/app/relatorio/relatorio.component.ts:30-96
Responsabilidade no lugar errado: o componente calcula totais e regras de desconto.
Isso mistura regra de negócio com apresentação e impede testar o cálculo isoladamente.
Sugestão: mover o cálculo para um serviço (ou função pura) e deixar o componente
apenas exibir o resultado. Faz sentido para o time?

🔴 [bloqueante] src/Api/Controllers/PedidoController.cs:41-58
Quebra de camada: o controlador monta a consulta no `DbContext` e aplica a regra de
desconto. A apresentação passa a depender de persistência e a regra não pode ser testada
sem banco. Sugestão: mover a consulta e a regra para a camada de aplicação/domínio e
deixar o controlador apenas receber, delegar e responder.

💡 [sugestão] src/Infra/Mensageria/EventoPublisher.cs:20
Gravar no banco e publicar o evento em passos separados pode perder ou duplicar a mensagem
se algo falhar entre eles. Vale avaliar o padrão *outbox*, se esse fluxo é crítico. É uma
decisão de time; podemos registrar em um ADR?
```
