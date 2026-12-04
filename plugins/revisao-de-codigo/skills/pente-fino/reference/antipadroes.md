# Antipadrões

Um **antipadrão** é uma solução que parece razoável, **se repete** e produz consequências ruins, e para a qual existe uma saída conhecida. Ao contrário do *code smell* (sinal localizado no código, ver `code-smells.md`), o antipadrão costuma ser **estrutural**: afeta o desenho, a integração, os dados, os testes ou o processo.

**Regra de ouro:** barre o antipadrão que o diff **introduz ou amplia**, mostrando a **consequência concreta** e a **saída**. Os que já existem no projeto entram como observação, ou em modo auditoria, sem bloquear o PR. Rótulo não é argumento: dizer "isto é um God Object" só ajuda se vier com o motivo ("o PR adiciona frete, e-mail e PDF a uma classe de 900 linhas, e cada mudança arrisca efeito colateral").

**Severidade de referência (resumo):** 🔴 o PR cria ou amplia o antipadrão em área central, ou ele envolve segurança, perda de dados ou falha em cascata; 🟡 localizado e com saída simples; 🟢 inicial e fácil de corrigir depois; 💡 oportunidade de evolução.

**Origem dos nomes:** os termos vêm da literatura de mercado (ver "Referências" no fim). Use o nome que o time conhece; se o time não o conhece, descreva o problema em palavras.

---

## 0. Antes de apontar

- **Descubra o estilo do projeto** (`AGENTS.md`, documentos de arquitetura, ADRs, pastas vizinhas). O que parece antipadrão pode ser **decisão consciente e registrada** (por exemplo, uma regra em procedure por motivo de desempenho). Nesse caso, pergunte pelo registro em vez de condenar.
- **Contexto importa:** em protótipo, prova de conceito ou *script* descartável, vários antipadrões são aceitáveis; em área central e de longa vida, não.
- **Consequência concreta ou nada:** cada achado diz o que **piora** (testar, mudar, operar, proteger).
- **Não confunda com smell:** método longo isolado é smell; método longo que concentra a regra do sistema inteiro é sintoma de God Object.
- **Calibre por legado** (seção 11): não exija reescrita; peça que o PR **não piore** e sugira evolução gradual.

---

## 1. Estrutura e desenho

- **God Object / Blob** *(Brown et al.)* — **Sinais:** uma classe, serviço ou componente que sabe e faz quase tudo; todo recurso novo termina nela; nome genérico; dezenas de dependências. **Risco:** qualquer mudança arrisca efeito colateral; testes difíceis; conflitos de merge. **Saída:** dividir por responsabilidade; cada parte depende só do que usa. 🔴 se o PR **acrescenta** responsabilidade a quem já é gigante.
- **Big Ball of Mud** *(Foote & Yoder)* — **Sinais:** sem camadas nem módulos claros; tudo depende de tudo. **Risco:** o sistema só evolui com medo e retrabalho. **Saída:** no PR, não piorar; propor limites (módulos, camadas, contratos) e respeitá-los no código novo.
- **Spaghetti Code** *(Brown)* — **Sinais:** fluxo difícil de seguir, com saltos, *flags* e condições entrelaçadas. **Risco:** ninguém prevê o efeito de uma mudança. **Saída:** funções pequenas com nomes claros; simplificar o fluxo de controle.
- **Lasagna Code** — **Sinais:** camadas demais, cada uma só repassando chamadas. **Risco:** mudar um campo exige editar cinco arquivos; custo sem benefício. **Saída:** remover camadas *pass-through*; manter só as que protegem uma fronteira real (ver `arquitetura.md`).
- **Anemic Domain Model** *(Fowler)* — **Sinais:** entidades só com campos e acessores; toda regra em serviços "de processo". **Risco:** regra espalhada, invariantes sem dono. **Saída:** mover o comportamento para perto dos dados, **se o projeto adota domínio rico**. Em DTOs, modelos de tela e entidades de ORM, é esperado: **não** é antipadrão.
- **Poltergeist** *(Brown)* — **Sinais:** classes de vida curta que só existem para chamar outras (`XManager`, `XProcessor`, `XExecutor` que instanciam e repassam). **Saída:** mover a responsabilidade para o objeto de domínio ou para o serviço existente.
- **Dependência circular** — **Sinais:** A depende de B, que depende de A (módulos, projetos ou arquivos). **Risco:** acoplamento total; impossível separar ou testar isoladamente. **Saída:** extrair a abstração comum; inverter a dependência.
- **Abstração que vaza (*Leaky Abstraction*)** — **Sinais:** a camada de cima precisa conhecer detalhes da de baixo (entidade do banco na API, `IQueryable` na tela, resposta crua de terceiro no componente). **Saída:** modelos próprios na fronteira (DTO, adaptador).
- **Inner-Platform Effect** — **Sinais:** o projeto recria, dentro de si, um mini-framework de configuração, regras ou consultas "genérico" (linguagem de regras, motor de filtros próprio). **Risco:** reinventa mal o que a plataforma já oferece. **Saída:** usar o recurso nativo; construir só o que o domínio exige.
- **Fat Controller / Smart UI** — **Sinais:** controlador ou componente de tela com regra de negócio, acesso a dados e montagem de resposta. **Saída:** controlador fino; regra no serviço de domínio (ver `arquitetura.md`).

## 2. Reaproveitamento e evolução

- **Copy-Paste Programming** *(Brown)* — **Sinais:** blocos copiados com pequenas alterações. **Risco:** bug corrigido em um lugar e esquecido nos outros. **Saída:** extrair o comum e parametrizar o que muda.
- **Reinventar a roda** (*Not Invented Here*) — **Sinais:** utilitário novo que já existe no projeto, na biblioteca padrão ou numa dependência já adotada. **Risco:** duas implementações com comportamentos diferentes. **Saída:** buscar antes (`Grep`/`Glob`) e reutilizar.
- **Golden Hammer** *(Brown)* — **Sinais:** a mesma ferramenta ou padrão aplicado a todo problema (por exemplo, mediador, repositório ou evento para tudo). **Saída:** perguntar qual problema o padrão resolve ali.
- **Lava Flow** *(Brown)* — **Sinais:** código antigo que ninguém entende nem ousa remover; trechos "temporários" que ficaram; registros e rotas sem uso. **Risco:** o lixo vira base para código novo. **Saída:** no PR, não construir em cima; remover o que ficou sem uso, após confirmar que não há referência.
- **Boat Anchor** *(Brown)* — **Sinais:** biblioteca, módulo ou ferramenta comprada, importada ou escrita "para depois" e nunca usada. **Saída:** remover; dependência sem uso é custo e superfície de ataque.
- **Cargo Cult Programming** *(Brown)* — **Sinais:** padrão, configuração ou trecho copiado sem entender por que existe (flags, `try/catch` ritual, anotações). **Saída:** pedir a justificativa; remover o que não tem motivo.
- **Over-engineering / generalização antes da hora** — **Sinais:** *framework* próprio, camadas e configuração para um caso de uso único; interface para uma só implementação. **Saída:** implementar o caso atual; abstrair quando surgir o segundo (ver *Speculative Generality* em `code-smells.md`).
- **Otimização prematura** *(Knuth)* — **Sinais:** complexidade extra por ganho que ninguém mediu. **Saída:** pedir a medição; simplificar se não houver.
- **Desenvolvimento guiado por currículo (*Resume-Driven*)** — **Sinais:** tecnologia da moda sem problema que a justifique. **Saída:** exigir o problema e a alternativa mais simples.
- **Migração perpétua** — **Sinais:** duas formas de fazer a mesma coisa convivendo sem plano (módulos e *standalone*, duas bibliotecas de data, dois clientes HTTP). **Saída:** decidir um padrão, registrar o plano e migrar por fatias.

## 3. Dependências e estado

- **Service Locator** *(Seemann)* — **Sinais:** classe que busca suas dependências em um registro global (`GetService<T>()`, `Injector.get`) em vez de recebê-las. **Risco:** dependências escondidas; testes frágeis; falhas só em execução. **Saída:** injeção pelo construtor; localizador só na composição.
- **Singleton e estado global abusivo** — **Sinais:** estado compartilhado mutável acessível de qualquer lugar (`static`, serviço *singleton* com campos que mudam por requisição). **Risco:** efeitos colaterais difíceis de rastrear; condição de corrida; testes dependentes da ordem. **Saída:** passar o estado explicitamente ou encapsulá-lo em serviço com escopo claro.
- **Canal oculto entre telas ou módulos** — **Sinais:** comunicação por variável global, armazenamento do navegador, evento sem dono ou arquivo, em vez de contrato explícito. **Saída:** serviço, entrada/saída explícita ou estado gerenciado.
- **Acoplamento temporal** — **Sinais:** métodos que só funcionam se chamados numa ordem não declarada (`Init()` antes de `Run()`). **Saída:** construtor que deixa o objeto válido; objeto de configuração; *builder*.
- **Dependência de detalhe de infraestrutura no domínio** — **Sinais:** regra de negócio presa a ORM, HTTP ou biblioteca de UI. **Saída:** inverter a dependência (porta e adaptador).

## 4. Dados e persistência

- **Banco compartilhado entre sistemas** (*Shared Database*) — **Sinais:** vários serviços lendo e escrevendo nas mesmas tabelas, ou consultas entre bancos de outro sistema. **Risco:** mudança de esquema quebra quem não foi avisado; contratos invisíveis. **Saída:** dono único do dado; acesso por API ou evento; **em legado, mapear e registrar o acoplamento antes de ampliá-lo**.
- **Regra de negócio duplicada em SQL e em código** — **Sinais:** o mesmo limite ou status em várias consultas e procedures. **Risco:** ao mudar a regra, uma cópia fica para trás; testes não cobrem SQL. **Saída:** uma fonte da verdade; alterar todas as cópias na mesma mudança e validar em ambiente de teste.
- **Entidade do banco exposta na API** — **Saída:** DTO próprio de entrada e saída.
- **Banco como fila ou como canal de mensagem** — **Sinais:** tabela com status consultada em laço para integrar sistemas. **Saída:** mensageria, ou ao menos consulta com limite e índice.
- **SQL montado por concatenação** — **Sinais:** valor do cliente interpolado em consulta. **Risco:** injeção de SQL (🔴). **Saída:** parâmetros (ver `seguranca.md`).
- **Sem fronteira de transação** — **Sinais:** vários passos que precisam ser atômicos sem transação nem compensação. **Risco:** dado inconsistente em falha parcial. **Saída:** transação, *saga*/compensação ou idempotência.
- **Gravar e publicar em passos separados** — **Risco:** evento perdido ou duplicado. **Saída:** *outbox* quando o fluxo for crítico (decisão de time).

## 5. Desempenho (catálogo de mercado)

Resumo; o detalhe está em `desempenho.md`.

- **Chatty I/O / N+1** — muitas chamadas pequenas (consulta ou HTTP por item). **Saída:** lote, `JOIN`/`Include`, endpoint agregado.
- **Extraneous Fetching** — trazer mais dados que o necessário (colunas, linhas, filtro em memória). **Saída:** projeção, filtro e paginação na origem.
- **Busy Database** — regra pesada, cálculo ou formatação na camada de dados. **Saída:** levar o trabalho para a aplicação, ou o contrário, **com medição**.
- **Synchronous I/O** — chamada que bloqueia a thread esperando rede ou disco. **Saída:** assíncrono de ponta a ponta.
- **No Caching** — dado que muda pouco buscado a cada uso. **Saída:** cache com validade e invalidação.
- **Improper Instantiation** — criar repetidamente o que deveria ser compartilhado (`new HttpClient()` por chamada, conexões, serializadores). **Saída:** instância compartilhada ou *factory*.
- **Resultado sem limite (*Unbounded Result Set*)** — consulta ou endpoint sem paginação nem teto. **Saída:** paginação e limite obrigatórios.

## 6. Integração e resiliência

- **Retry Storm** — repetições imediatas e sem limite que agravam a falha da dependência. **Saída:** espera crescente com *jitter*, número máximo, *circuit breaker*.
- **Chamada sem tempo limite** — espera indefinida por dependência externa. **Saída:** *timeout* explícito e comportamento degradado.
- **Falha em cascata / cadeia síncrona** — A chama B, que chama C; a lentidão de um derruba todos. **Saída:** isolamento (*bulkhead*), filas, cache de leitura.
- **Monólito distribuído** *(Newman)* — serviços que precisam ser publicados juntos, compartilham banco ou se chamam em cadeia. **Risco:** custo de microsserviços sem o benefício. **Saída:** fronteiras por capacidade de negócio e dono único do dado.
- **Integração ponto a ponto em teia** — cada sistema conversa direto com todos os outros. **Saída:** contrato único ou intermediário (fila, API de integração).
- **Contrato implícito ou "stringly-typed"** — formato definido por convenção verbal; tipo de evento como texto livre. **Risco:** erro só em execução; mudança quebra o consumidor sem aviso. **Saída:** contrato versionado, tipos explícitos, testes de contrato.
- **Mudança de contrato sem versionamento ou aviso** — **Saída:** versão nova, período de transição, aviso aos consumidores, ordem de publicação registrada.
- **Consumidor não idempotente** — a mesma mensagem processada duas vezes duplica efeito. **Saída:** deduplicação por identificador do evento.
- **Mensagem com erro sem destino** — falha descartada ou repetida para sempre. **Saída:** fila de erros (*dead letter*), alerta e reprocessamento.

## 7. Erros

- **Engolir exceções** — `catch` vazio, ou que só registra e segue. **Risco:** erro silencioso, difícil de diagnosticar em produção. **Saída:** tratar de forma útil, propagar ou registrar com contexto. 🔴 em fluxo crítico.
- **Pokemon Exception Handling** (*gotta catch 'em all*) — captura genérica (`Exception`, `catch (e)`) para tudo. **Saída:** capturar o tipo específico; deixar subir o que não se sabe tratar.
- **Registrar e relançar em cada camada** — log duplicado e ruído. **Saída:** registrar uma vez, onde o erro é tratado.
- **Exceção como controle de fluxo** — **Saída:** retorno explícito ou verificação prévia.
- **Retornar `null`, `-1` ou `false` para falha** sem contrato — **Saída:** exceção específica, `Result`/`Optional` ou objeto nulo.
- **Perder a causa original** (`throw ex;`, nova exceção sem a interna) — **Saída:** preservar a exceção interna.
- **Falhar aberto em segurança** — na dúvida, liberar o acesso. **Saída:** *fail closed*.

## 8. Segurança

- **Autorização só no cliente** — menu, guard ou `*ngIf` como proteção. **Risco:** qualquer um chama a API direto. **Saída:** regra no backend (🔴 em fluxo sensível).
- **Confiar na entrada do cliente** — perfil, preço, identificador ou usuário vindos do corpo ou do cabeçalho como verdade. **Saída:** validar e derivar a identidade do contexto autenticado.
- **Segredo no código ou em arquivo versionado** — **Saída:** cofre e serviço de configuração; revogar o que vazou.
- **Segurança por obscuridade** — proteção baseada em rota "difícil de adivinhar". **Saída:** controle de acesso real.
- **Criptografia caseira / "codificação" no lugar de criptografia** (base64 não protege) — **Saída:** algoritmo e biblioteca padrão.
- **Dado pessoal ou token em log, URL ou *storage*** — **Saída:** mascarar, não registrar; limpar a URL (ver `seguranca.md`).
- **Privilégio excessivo** — conta de serviço com acesso total, CORS `*`, *role* de administrador por padrão. **Saída:** menor privilégio.
- **Detalhe técnico vazando** (*stack trace*, SQL, caminhos) ao cliente — **Saída:** mensagem genérica + identificador de correlação.

## 9. Testes

- **Sorvete de casquinha (*Ice Cream Cone*)** — muitos testes manuais e de ponta a ponta, poucos unitários. **Saída:** pirâmide: base de unitários, integração onde há risco, poucos ponta a ponta.
- **Testes mentirosos (*liars*)** — passam sempre (sem asserção, *mock* devolvendo o esperado, verificação da chamada errada). **Saída:** garantir que o teste **falharia** se o código estivesse errado.
- **Acoplado à implementação** — quebra a cada refatoração. **Saída:** verificar comportamento observável.
- **Mockar tudo** — o teste só confere que os *mocks* foram chamados. **Saída:** colaboradores reais quando simples; *mock* nas fronteiras.
- **Teste instável (*flaky*) ou dependente de ordem** — relógio, fuso, rede, estado compartilhado, `sleep`. **Saída:** isolar o tempo e o estado; esperas condicionais.
- **Só o caminho feliz** — sem borda nem erro. **Saída:** nulo, vazio, limite, falha de dependência.
- **Caça à cobertura** — percentual alto com asserções fracas. **Saída:** medir qualidade (regras e bordas cobertas), e não só linhas.
- **Teste que depende de dados externos ou de outro teste** (*Mystery Guest*). **Saída:** criar o dado no próprio teste.

## 10. Front-end e interface

Resumo; o detalhe está em `angular.md`.

- **God Component** — tela que busca dados, aplica regra e controla tudo. **Saída:** subcomponentes de apresentação e serviço.
- **Inferno de assinaturas (*callback/subscribe hell*)** — `subscribe` aninhado, sem cancelamento. **Saída:** operadores de composição; encerrar assinaturas.
- **Estado em armazenamento do navegador como canal** (ou editável pelo usuário como fonte de perfil). **Saída:** serviço de estado; autorização no backend.
- **Lógica no template** e funções pesadas chamadas a cada ciclo. **Saída:** valor calculado, pipe puro.
- **Frameworks de DOM misturados** (jQuery, plugins) fora do ciclo de vida do framework. **Saída:** isolar em diretiva ou componente, com destruição.
- **Estado duplicado** (serviço, componente e rota ao mesmo tempo). **Saída:** fonte única.
- **Sem estados de carga, vazio e erro.** **Saída:** tratar os três.

## 11. Processo, PR e dependências

- **PR gigante ou que mistura refatoração e funcionalidade** — difícil de revisar e de reverter. **Saída:** dividir (refatoração separada).
- **Atalho que vira permanente** — "temporário", `TODO` sem dono, *feature flag* nunca removida. **Saída:** vincular a um item de trabalho e a um prazo.
- **Contornar a barreira** — `--no-verify`, desabilitar teste, suprimir aviso em vez de corrigir. **Saída:** corrigir a causa; discutir a regra, se for ruim.
- **Dependência sem critério** — adicionada por conveniência, abandonada, sem licença conferida, ou atualizada de forma isolada quebrando pares. **Saída:** justificar (problema, alternativas, manutenção); atualizar em conjunto, em PR próprio.
- **Configuração copiada e divergente** entre ambientes (chave nova em um só). **Saída:** checklist de ambientes; validação na inicialização.
- **Herói / ponto único de conhecimento** — só uma pessoa entende a área. **Saída:** documentar, revisar em dupla, registrar decisões (ADR).
- **Código sem dono** em área crítica. **Saída:** `CODEOWNERS` e revisão obrigatória.

---

## Antipadrão → saída (atalhos de mercado)

| Antipadrão | Saída conhecida |
|---|---|
| God Object, Big Ball of Mud | Extrair por responsabilidade; módulos com contrato; *Strangler Fig* (migrar por fatias) |
| Abstração que vaza, integração com terceiros | Camada anticorrupção (*Anti-Corruption Layer*), adaptador, DTO |
| Service Locator, estado global | Injeção de dependência, escopo explícito |
| Shared Database, monólito distribuído | Dono único do dado, API ou evento, *outbox* |
| Retry Storm, cadeia síncrona | *Timeout*, espera com *jitter*, *circuit breaker*, *bulkhead* |
| Chatty I/O, extraneous fetching | Lote, projeção, paginação, cache |
| Engolir exceção, Pokemon handler | Captura específica, propagar, registrar uma vez |
| Autorização no cliente | Regra no backend, *fail closed* |
| Sorvete de casquinha, testes mentirosos | Pirâmide de testes, teste que falha quando deveria |
| PR gigante | Divisão, refatoração separada |

## O que não apontar

- Antipadrão em código que o diff não tocou (ele vira observação, no máximo).
- Rótulo sem consequência concreta.
- Padrão que **a casa adotou de forma consciente** e registrou (pergunte pelo registro).
- Anemic Domain Model em DTOs, modelos de tela ou entidades de ORM.
- Preferência arquitetural pessoal sem regra no projeto.

## Calibragem em projeto legado

- O PR **não deve piorar**: apontar quando amplia o antipadrão (🔴 em área central), e não por ele existir.
- **Evolução gradual:** isolar o novo atrás de uma interface e migrar por fatias (*Strangler Fig*), em vez de pedir reescrita.
- **Segurança é a exceção:** injeção de SQL, segredo versionado e dado pessoal em log são 🔴 mesmo no legado.
- **Dívida estrutural** vira **tarefa separada**, com registro (item no board ou ADR), e não bloqueio do PR.
- **Padrão vizinho antigo:** seguir a consistência local, mas não **espalhar** o padrão ruim para arquivos novos.

---

## Perguntas úteis para o PR

- Se esta classe, tela ou integração falhar ou mudar, quem mais é afetado?
- O PR piora (amplia) um problema que já existia, ou só convive com ele?
- Isto resolve um problema **de hoje**, ou prepara um futuro que talvez não venha?
- Existe uma decisão registrada (ADR, documento) que justifique este desenho?
- Qual é a saída mais simples que ainda resolve?

## Como apontar no parecer

```
🔴 [bloqueante] src/app/pedido/pedido.service.ts
God Object: o PR acrescenta cálculo de frete, envio de e-mail e geração de PDF a
`PedidoService`, que já tinha 900 linhas. Cada novo recurso aumenta o risco de efeito
colateral e dificulta testar. Sugestão: criar serviços separados para frete e
notificação e injetá-los em `PedidoService`.

🟡 [importante] src/Infra/Mensageria/EventoConsumer.cs:40-72
Consumidor não idempotente: se a mensagem for reentregue, o pagamento é registrado duas
vezes. Sugestão: gravar o identificador do evento e ignorar duplicatas antes de
processar. Há decisão do time sobre deduplicação?

🟡 [importante] src/app/perfil/perfil.guard.ts:18
Autorização só no cliente: o acesso à tela depende de um perfil lido do `sessionStorage`,
editável pelo usuário, e nada garante a regra no servidor. Sugestão: validar a permissão
na API e manter o guard só como conveniência de navegação.

💡 [sugestão] src/Servicos/IntegracaoService.cs
Chamadas em cadeia entre três serviços sem tempo limite nem repetição controlada: a
lentidão de um se propaga aos outros. Vale avaliar *timeout* e *circuit breaker* neste
ponto. É uma decisão de arquitetura; podemos registrar em um ADR?
```

---

## Referências de mercado

- Brown, Malveau, McCormick e Mowbray, *AntiPatterns* (1998): God Object (Blob), Spaghetti Code, Golden Hammer, Lava Flow, Boat Anchor, Poltergeist, Cargo Cult Programming, Cut-and-Paste Programming.
- Foote e Yoder, *Big Ball of Mud* (1997).
- Fowler, *Refactoring* e o artigo *Anemic Domain Model* (2003).
- Seemann, sobre *Service Locator* como antipadrão.
- Newman, *Building Microservices*: monólito distribuído, dono único do dado.
- Nygard, *Release It!*: padrões e antipadrões de estabilidade (integration points, cascading failures, unbounded result sets, timeouts, circuit breaker, bulkheads).
- Azure Architecture Center, catálogo de *Performance Antipatterns*: Chatty I/O, Extraneous Fetching, Busy Database, Synchronous I/O, No Caching, Improper Instantiation, Retry Storm.
- Feathers, *Working Effectively with Legacy Code* e o padrão *Strangler Fig* (Fowler).
- OWASP Top 10 e ASVS: controle de acesso quebrado, injeção, exposição de dados sensíveis.
- Cohn (pirâmide de testes) e a literatura de *test smells* (xUnit Test Patterns, Meszaros).
