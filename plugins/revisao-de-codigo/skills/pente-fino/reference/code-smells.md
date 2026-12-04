# Code smells

Sinais no código que indicam problema de design, mesmo sem bug aparente. Um smell **não é erro**: é um convite a olhar com mais atenção e a perguntar "isto vai doer na próxima mudança?". Vale para qualquer linguagem; as notas por tecnologia estão na seção 11.

**Regra de ouro:** aponte apenas o smell que o diff **introduz ou agrava**, com o impacto concreto (o que fica difícil de testar, mudar ou entender). Não aponte por gosto, nem por contagem de linhas isolada. Dívida antiga do arquivo só entra em modo auditoria.

**Formato de cada achado:** nome do smell, onde ocorre (`arquivo:linha`), por que importa e a correção sugerida, na medida certa.

**Severidade de referência (resumo):** 🟡 quando o smell esconde regra de negócio, dificulta testar ou se espalha pelo PR; 🟢 quando é localizado ou estilístico; 💡 quando é oportunidade de simplificação; 🔴 só se, somado a outros fatores, impedir a manutenção da área alterada (ver `antipadroes.md`).

---

## 0. Antes de apontar

- **Exclua código gerado:** migrações do ORM (`*.Designer.cs`, `ModelSnapshot`), arquivos `*.g.cs`, clientes gerados de OpenAPI, `*.d.ts`, *lockfiles*, `dist/`, saídas de build e cópias de terceiros (`vendor`). Eles têm milhares de linhas e nenhum humano os mantém: **nunca** os trate como smell.
- **Confira o que a ferramenta já cobre:** analisadores, lint e SonarQube costumam apontar complexidade, duplicação e código morto. Se o projeto roda essas ferramentas, não repita o que elas dizem; foque no que exige julgamento.
- **Leia o padrão do projeto** (`AGENTS.md`, `.editorconfig`, código vizinho): o que parece smell pode ser a convenção da casa.
- **Distinga código de produção, de teste e de configuração:** os limites de tamanho e de duplicação são mais tolerantes em testes e em arquivos de configuração (mas veja a seção 9).

### Heurísticas de tamanho (referência, nunca regra)

| Elemento | Atenção a partir de | O que perguntar |
|---|---|---|
| Método / função | ~30 a 40 linhas, 3+ níveis de aninhamento, 4+ parâmetros | Faz mais de uma coisa? Dá para nomear cada trecho? |
| Classe / serviço / componente | ~300 a 500 linhas, ~7+ dependências injetadas, muitos campos sem relação | Tem mais de um motivo para mudar? |
| Arquivo | ~500+ linhas | Mistura responsabilidades ou tipos? |
| Teste | ~50+ linhas por caso, ~1.000 por arquivo | Testa uma coisa só? Há preparação demais? |

Ajuste ao projeto: em base legada onde a maioria dos arquivos passa disso, só comente o **crescimento** causado pelo PR.

---

## 1. Inchaço (*bloaters*)

### Long Method (método longo) 🟡
- **Sinais:** várias coisas no mesmo método; blocos separados por comentários ou linhas em branco; precisa rolar a tela para entender.
- **Importa:** difícil de testar, reutilizar e mudar sem efeito colateral.
- **Correção:** extrair trechos com nome que explique a intenção; condições complexas viram métodos ou variáveis nomeadas.

### Large Class (classe grande) / God Class 🟡
- **Sinais:** muitos campos e métodos sem relação; nome genérico (`Manager`, `Helper`, `Utils`, `Service` que faz tudo); cresce a cada PR.
- **Importa:** várias responsabilidades; qualquer mudança arrisca efeito colateral; testes difíceis.
- **Correção:** separar por responsabilidade (extrair classe, serviço ou módulo). Se o PR apenas **acrescenta** mais uma responsabilidade à classe já grande, vira 🔴 no `antipadroes.md` (*God Object*).

### Long Parameter List (muitos parâmetros) 🟢
- **Sinais:** quatro ou mais parâmetros; vários booleanos ou opcionais; mesmos grupos de parâmetros repetidos.
- **Correção:** objeto de parâmetros; rever a responsabilidade do método.

### Primitive Obsession (obsessão por primitivos) 🟢/🟡
- **Sinais:** `string` para CPF, e-mail, status ou dinheiro; `int` para código com regra; texto representando um conjunto fixo de valores.
- **Correção:** tipo próprio (objeto de valor), enum ou *union type* que valide na criação. 🟡 quando a regra se repete em vários lugares.

### Data Clumps (grupos de dados) 🟢
- **Sinais:** os mesmos três ou quatro campos andando juntos por várias funções ou classes.
- **Correção:** objeto que represente o conceito.

## 2. Abuso de orientação a objetos

### Repeated Switches / Switch Statements 🟡
- **Sinais:** o mesmo `switch`/`if-else` por tipo ou status em vários lugares; adicionar um caso exige editar todos.
- **Correção:** polimorfismo, tabela de mapeamento ou estratégia. Um `switch` único e simples **não** é smell.

### Temporary Field (campo temporário) 🟢
- **Sinais:** campos da classe que só têm valor em certos fluxos; `null` em boa parte da vida do objeto.
- **Correção:** variável local, objeto de parâmetros ou classe separada para o fluxo.

### Refused Bequest (herança recusada) 🟡
- **Sinais:** subclasse que ignora, sobrescreve com vazio ou lança `NotSupported` em partes do que herda.
- **Correção:** composição em lugar de herança; rever a hierarquia (ver *Liskov* em `arquitetura.md`).

### Herança só para reaproveitar código 🟢
- **Sinais:** classe base criada para compartilhar métodos auxiliares, sem relação "é um".
- **Correção:** serviço ou função compartilhada; composição.

## 3. Impedimentos à mudança

### Shotgun Surgery (cirurgia de espingarda) 🟡
- **Sinais:** uma mudança simples exige editar muitos arquivos pequenos; a mesma regra está espalhada.
- **Correção:** concentrar a responsabilidade em um só lugar.

### Divergent Change (mudança divergente) 🟡
- **Sinais:** a mesma classe é alterada por motivos diferentes e sem relação.
- **Correção:** separar as responsabilidades.

## 4. Descartáveis (*dispensables*)

### Duplicated Code (código duplicado) 🟡
- **Sinais:** o mesmo bloco, ou quase, em mais de um lugar; lógica copiada com pequenas diferenças.
- **Importa:** a correção precisa ser repetida em cada cópia, e uma delas costuma ficar para trás.
- **Correção:** extrair função compartilhada; **antes, procurar utilitário que já exista** no projeto. Duplicação **acidental** (trechos parecidos com motivos diferentes para mudar) pode ficar separada.

### Dead Code (código morto) 🟢
- **Sinais:** funções, parâmetros, imports, variáveis ou ramos que nunca executam; código comentado; arquivos sem referência.
- **Correção:** remover; o Git guarda o histórico. Antes de apagar código antigo, confirmar que não há uso (por reflexão, rota ou configuração).

### Speculative Generality (generalidade especulativa) 🟢/🟡
- **Sinais:** abstração, interface, parâmetro ou ponto de extensão "para o futuro", usado em um só lugar.
- **Correção:** simplificar até a necessidade real; abstrair quando surgir o segundo caso.

### Lazy Class (classe preguiçosa) 🟢
- **Sinais:** classe ou módulo que quase não faz nada, mantido por motivo histórico.
- **Correção:** incorporar ao chamador.

### Data Class (classe só de dados) 🟢
- **Sinais:** classe apenas com campos e acessores, enquanto a regra sobre esses dados mora em outras classes.
- **Correção:** mover o comportamento para perto dos dados, **quando o projeto adota domínio rico**. Em DTOs, modelos de tela e entidades de ORM, é esperado e **não** é smell.

### Comentário que explica código confuso 🟢
- **Sinais:** comentário que descreve *o que* o código faz porque o código não se explica; comentário desatualizado; `TODO` sem dono.
- **Correção:** renomear e extrair; manter comentário só para o *porquê*. Ver `clean-code.md`.

### Magic Numbers e Magic Strings 🟢/🟡
- **Sinais:** literais sem explicação (`if (status === 3)`, `'ADMIN'` espalhado, `programaId === 4`).
- **Correção:** constante, enum ou configuração com nome significativo. 🟡 quando o mesmo literal se repete ou representa regra de negócio.

## 5. Acoplamento (*couplers*)

### Feature Envy (inveja de funcionalidade) 🟢
- **Sinais:** método que usa mais dados de outra classe do que da própria.
- **Correção:** mover o método para onde estão os dados.

### Inappropriate Intimacy (intimidade inadequada) 🟡
- **Sinais:** duas classes que conhecem os detalhes internos uma da outra (campos privados expostos, referência bidirecional).
- **Correção:** esconder detalhes atrás de uma interface; reduzir a dependência.

### Message Chains (cadeia de chamadas) 🟢
- **Sinais:** `a.b.c.d` ou `a.getB().getC().getD()`; o chamador conhece toda a estrutura.
- **Correção:** método que entregue o que o chamador precisa. **Não** é smell: encadeamento fluente (LINQ, RxJS, *builder*).

### Middle Man (intermediário) 🟢
- **Sinais:** classe que só delega para outra, sem acrescentar nada.
- **Correção:** remover o intermediário e chamar direto (ver camada *pass-through* em `arquitetura.md`).

## 6. Dados, estado e efeitos colaterais

### Mutable Data (dado mutável compartilhado) 🟡
- **Sinais:** objeto alterado por várias partes; função que modifica o parâmetro recebido; campos que mudam ao longo do ciclo de vida sem controle.
- **Correção:** imutabilidade, cópia defensiva, encapsular a mudança em um ponto.

### Global Data / estado compartilhado 🟡
- **Sinais:** variável global, `static` mutável, singleton com estado, *storage* do navegador usado como canal entre partes.
- **Correção:** passar o estado explicitamente ou encapsulá-lo em serviço injetado com escopo claro.

### Parâmetro "flag" booleano 🟢
- **Sinais:** `salvar(reserva, true)`; parâmetro booleano que muda o comportamento da função.
- **Correção:** duas funções com nomes claros, ou enum.

### Efeito colateral escondido / consulta que altera 🟡
- **Sinais:** método de nome neutro (`obter`, `verificar`) que grava, envia, altera estado ou modifica o argumento.
- **Correção:** separar consulta e comando; renomear para revelar o efeito (ver `nomenclatura.md`).

### Retorno `null` e verificação repetida de nulo 🟢
- **Sinais:** métodos que devolvem `null` para "não encontrado" ou falha; `if (x == null)` espalhado pelos chamadores.
- **Correção:** objeto nulo, `Optional`/`Result`, exceção específica ou valor padrão documentado.

## 7. Lógica e fluxo

### Condicionais aninhadas e condição complexa 🟡/🟢
- **Sinais:** `if` dentro de `if` com mais de dois níveis; condição longa com vários `&&`/`||`; negação dupla.
- **Correção:** retornos antecipados (*guard clauses*), condição extraída para método ou variável com nome, polimorfismo ou tabela de decisão.

### Laço que faz várias coisas 🟢
- **Sinais:** um `for` que filtra, transforma, acumula e grava ao mesmo tempo.
- **Correção:** separar as etapas (filtrar, mapear, reduzir) ou usar pipeline (LINQ, `map/filter/reduce`).

### Nomes pouco claros (*Mysterious Name*) 🟢/🟡
- **Sinais:** `data`, `temp`, `x`, `flag`, `obj`; abreviações que só o autor entende; nome que engana.
- **Correção:** nome que revele a intenção. Ver `nomenclatura.md` (🟡 quando o nome engana).

## 8. Tratamento de erros

### Erro engolido 🟡/🔴
- **Sinais:** `catch` vazio, ou que só registra e segue como se nada tivesse acontecido.
- **Correção:** tratar de forma útil, propagar ou registrar com contexto. 🔴 em fluxo crítico. Ver `tratamento-de-erros.md`.

### Captura genérica demais 🟢/🟡
- **Sinais:** `catch (Exception)`/`catch (e)` para tudo; perda da causa original ao relançar (`throw ex;`).
- **Correção:** capturar o tipo específico; preservar a exceção original.

### Exceção para controle de fluxo 🟢
- **Sinais:** lançar e capturar exceção em caminho comum para decidir o que fazer.
- **Correção:** retorno explícito, `TryX` ou verificação prévia.

## 9. Smells em testes

| Smell | Sinais | Correção |
|---|---|---|
| **Teste sem asserção** 🟡 | Passa sempre; só chama o código | Verificar o comportamento esperado |
| **Assertion Roulette** 🟢 | Muitas asserções sem mensagem; difícil saber qual falhou | Um conceito por teste; mensagens claras |
| **Eager Test** 🟢 | Um teste verifica vários comportamentos | Dividir em testes focados |
| **Mystery Guest** 🟡 | Depende de arquivo, banco ou dado externo não visível no teste | Criar o dado no próprio teste |
| **Lógica no teste** 🟢 | `if`/`for` dentro do teste; cálculo igual ao do código | Valores esperados explícitos |
| **Teste frágil / de implementação** 🟡 | Quebra a cada refatoração; verifica chamadas internas | Verificar comportamento observável |
| **Excesso de *mocks*** 🟡 | O teste só confere que o *mock* foi chamado | Testar com colaboradores reais quando simples |
| **Dependência de relógio, fuso ou ordem** 🟡 | Passa de dia, falha de noite; passa sozinho, falha na suíte | Injetar o relógio; isolar o estado |
| **`sleep`/espera fixa** 🟡 | `Thread.Sleep`, `setTimeout` real | `fakeAsync`, esperas condicionais |
| **Teste gigante ou com preparação enorme** 🟢 | Dezenas de linhas de *setup* | Construtores de teste; revisar o acoplamento do código |
| **`fit`/`fdescribe`/`[Fact(Skip)]` esquecidos** 🟡 | Teste ignorado ou foco deixado | Remover |

Em teste, **duplicação moderada é tolerável** (legibilidade vale mais que DRY).

## 10. Smells de configuração e infraestrutura

- **Valor fixo no código** (URLs, caminhos, e-mails, limites, credenciais) 🟡/🔴: mover para configuração; **segredo nunca** no código.
- **`if (ambiente)` espalhado** pelo código 🟢: centralizar na configuração.
- **Configuração duplicada** entre ambientes que diverge 🟢: conferir se a chave nova entrou em todos.
- **Dependência declarada e não usada, ou duplicada** 🟢.

## 11. Notas por tecnologia

### C# / .NET
- `async void` fora de manipulador de evento; `.Result`/`.Wait()` em código assíncrono (🟡).
- `DateTime.Now`/`Guid.NewGuid()`/`new HttpClient()` direto na regra: dificulta testar e esgota recursos.
- Controlador que contém regra, consulta ao `DbContext` e montagem de resposta (*Fat Controller*) 🟡.
- `static` mutável; `new` de dependência dentro da regra; *service locator*.
- Método de serviço com dezenas de ramos por tipo; `string` para status.
- `ToList()`/`Count()` repetidos, consulta dentro de laço (ver `desempenho.md`).
- Aprofundamento: `csharp-dotnet.md`.

### TypeScript / Angular
- `any` e `as` forçado; `subscribe` aninhado; função no template; componente com dezenas de campos públicos e muitas dependências; localizador de serviços via `Injector`.
- Aprofundamento: `angular.md` e `typescript.md`.

### SQL / acesso a dados
- `SELECT *`, consulta dentro de laço, filtro em memória do que o banco filtraria, procedimento com lógica de negócio duplicada da aplicação.
- Aprofundamento: `desempenho.md` e `arquitetura.md` (seção 8).

---

## Do smell à refatoração

| Smell | Técnica de refatoração |
|---|---|
| Long Method, condição complexa | Extrair método; substituir condicional por *guard clauses* |
| Large Class, Divergent Change | Extrair classe/serviço |
| Long Parameter List, Data Clumps | Objeto de parâmetros; introduzir objeto |
| Primitive Obsession | Objeto de valor; enum |
| Repeated Switches | Polimorfismo; tabela de mapeamento |
| Duplicated Code | Extrair função; subir para superclasse ou serviço compartilhado |
| Feature Envy | Mover método |
| Message Chains | Ocultar delegação |
| Middle Man | Remover intermediário |
| Magic literals | Extrair constante/enum |
| Refused Bequest | Composição no lugar de herança |
| Mutable Data / Global Data | Encapsular; imutabilidade; injetar o estado |
| Flag argument | Dividir em funções |

## O que não apontar

- Smell em código que o diff não tocou, ou em arquivo gerado.
- Tamanho isolado sem impacto concreto ("tem 45 linhas").
- DTOs, modelos de tela e entidades de ORM como "Data Class".
- Encadeamento fluente como "Message Chains".
- Estilo pessoal sem regra no projeto, ou o que lint e analisador já cobrem.
- Refatoração grande e sem relação com a US dentro do mesmo PR (sugira PR separado).

## Calibragem em projeto legado

Bases antigas têm arquivos com mil linhas, serviços "deus" e duplicação por todo lado. Se o revisor comentar tudo, o parecer vira ruído.

- Aponte o que o PR **introduz ou agrava**; em arquivo grande, comente o crescimento causado pelo diff.
- Quando o padrão ruim aparece em muitos pontos do PR, **agrupe em um comentário** com todas as linhas.
- **Siga o padrão do vizinho** quando ele é antigo e consistente, mas não deixe o PR **espalhar** o padrão.
- Registre a dívida maior (classe deus, duplicação extensa) como **sugestão de tarefa separada**, e não como bloqueio do PR.

---

## Perguntas úteis para o PR

- Se esta regra mudar, quantos lugares preciso editar?
- Consigo testar este trecho sozinho, sem montar o sistema inteiro?
- Esta classe tem um motivo só para mudar?
- Este trecho já existe em outro lugar do projeto?
- Esta abstração tem um segundo uso hoje?

## Como apontar no parecer

```
🟡 [importante] src/app/x/x.service.ts:80-142
Long Method: `processar` mistura validação, cálculo e persistência (60 linhas).
Isso dificulta testar cada regra isoladamente. Sugestão: extrair `validarEntrada`,
`calcularTotal` e `salvar`, mantendo `processar` como orquestrador.

🟡 [importante] src/Servicos/ReservaService.cs:55, 118, 204
Repeated Switches: o mesmo `switch (tipo)` aparece em três métodos; incluir um tipo novo
exige editar os três. Sugestão: uma estratégia por tipo (ou uma tabela de mapeamento)
escolhida em um único ponto. Se hoje são só dois tipos, vale registrar e adiar.

🟢 [nit] src/app/sala/sala.component.ts:33
Magic Number: `programaId === 4` repete um código sem nome. Sugestão: usar o enum já
existente (`ProgramaTipo.EducacaoExecutiva`) ou criar uma constante.
```
