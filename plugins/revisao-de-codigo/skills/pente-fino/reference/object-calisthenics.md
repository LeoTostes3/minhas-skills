# Object Calisthenics

Nove exercícios de disciplina de design orientado a objetos, propostos por Jeff Bay (*The ThoughtWorks Anthology*, 2008). São **deliberadamente rígidos**: o objetivo original é treinar o olhar escrevendo um projeto pequeno sob as nove regras, e não aplicá-las ao pé da letra em código de produção.

**Regra de ouro:** use as regras como **lente para encontrar oportunidades**, e não como lei. Por padrão, todo achado é 💡 `[sugestão]` e **nunca bloqueia o merge**. Só suba de severidade em dois casos:
1. **O projeto adota a prática por escrito** (`AGENTS.md`, guia do time): até 🟡.
2. **A violação esconde um problema real coberto por outro guia** (aninhamento que oculta um bug, cadeia de chamadas que quebra encapsulamento de regra, primitivo que deixa passar CPF inválido). Nesse caso, aponte pelo **outro guia** (`clean-code.md`, `code-smells.md`, `bugs-comuns.md`), com a severidade de lá, e cite a regra apenas como inspiração da saída.

**Severidade de referência:** 💡 sugestão (padrão); 🟢 nit quando a melhora é pequena e localizada; 🟡 apenas com regra escrita no projeto.

---

## 0. Antes de aplicar: onde a regra faz sentido

Descubra se o projeto adota a prática, qual é o paradigma (orientado a objetos, funcional, reativo, procedural) e **em que camada** está o código do diff. Frameworks impõem formas que conflitam com várias regras; cobrar contra o framework é ruído.

### Matriz de aplicabilidade

| Camada / tipo de código | 1-2 Indentação e `else` | 3 Primitivos | 4 Coleções | 5 Um ponto | 6 Abreviar | 7 Pequeno | 8 Duas variáveis | 9 Sem getters |
|---|---|---|---|---|---|---|---|---|
| Regra de negócio, serviços de domínio, utilitários puros | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ⚠️ |
| Entidades de ORM, DataModels, DTOs, contratos de API | ✅ | ⚠️ | ❌ | ❌ | ✅ | ⚠️ | ❌ | ❌ |
| Controladores, *handlers* | ✅ | ⚠️ | ⚠️ | ⚠️ | ✅ | ✅ | ❌ | ❌ |
| Componentes Angular (classe) | ✅ | ⚠️ | ⚠️ | ⚠️ | ✅ | ✅ | ❌ | ❌ |
| Templates, RxJS, LINQ, *builders* (fluente) | ⚠️ | ❌ | ❌ | ❌ | ✅ | ⚠️ | ❌ | ❌ |
| Testes, *scripts*, configuração, migrações | ⚠️ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ |

✅ aplicar como sugestão · ⚠️ só quando houver ganho claro · ❌ não apontar

**Bases com framework-base que exige entidades só com propriedades** (mapeamento ORM, CRUD genérico) ou com **modelo anêmico por decisão**: as regras 3, 4, 8 e 9 valem apenas para código **novo de regra de negócio** fora dessas classes.

---

## 1. As nove regras

### Regra 1. Um nível de indentação por método
- **Treina:** métodos pequenos, com uma responsabilidade.
- **Procurar:** `if` dentro de `for` dentro de `if`; três ou mais níveis.
- **Saída:** extrair método com nome de intenção; retorno antecipado (*guard clause*); separar etapas (filtrar, transformar, agir).
- **Não apontar:** dois níveis claros e curtos; *switch* simples; código de teste.
- **Relaciona-se com:** *Long Method*, condicionais aninhadas (`code-smells.md`), funções pequenas (`clean-code.md`).

### Regra 2. Não usar `else`
- **Treina:** fluxo linear, casos de erro tratados primeiro.
- **Procurar:** `if/else` em cascata; `else` depois de um `return`.
- **Saída:** retorno antecipado; valor padrão antes do `if`; tabela de mapeamento; polimorfismo quando a cascata é por **tipo** e se repete.
- **Não apontar:** um `if/else` simétrico e curto (duas saídas equivalentes) é mais claro que o desvio artificial; ternário legível.
- **Relaciona-se com:** *Repeated Switches*, regra aberto/fechado (`arquitetura.md`).

### Regra 3. Encapsular primitivos e textos
- **Treina:** dar nome e regra a conceitos do domínio.
- **Procurar:** `string` para CPF, e-mail, matrícula, telefone, CEP; `decimal`/`number` para dinheiro com moeda; `int` para código com regra; o mesmo conjunto de validação repetido em vários lugares.
- **Saída:** objeto de valor (`Cpf`, `Email`, `Dinheiro`, `Periodo`) que valida na criação e concentra formatação e máscara. Em TypeScript, tipo próprio ou função de validação centralizada; *branded types* só se o projeto usa.
- **Não apontar:** DTOs e contratos de API (convertem na borda); primitivo usado uma vez, sem regra.
- **Relaciona-se com:** *Primitive Obsession* (`code-smells.md`).

### Regra 4. Coleções de primeira classe
- **Treina:** a regra sobre a coleção mora junto dela.
- **Procurar:** lista exposta e manipulada por quem a recebe, com as mesmas operações (conflito, soma, filtro por status) repetidas em vários lugares.
- **Saída:** classe que envolve a coleção e oferece os comportamentos (`AgendaDoDia.ConflitaCom(nova)`, `Itens.Total()`).
- **Não apontar:** listas de DTO, de tela, de resposta de API; coleção usada em um só lugar.
- **Relaciona-se com:** *Feature Envy*, *Shotgun Surgery*.

### Regra 5. Um ponto por linha (Lei de Demeter)
- **Treina:** não navegar pela estrutura interna de outros objetos.
- **Procurar:** `reserva.sala.predio.endereco.cidade` em regra de negócio; decisões tomadas a partir de dados profundos de outro objeto.
- **Saída:** pedir ao vizinho o que precisa (`reserva.Cidade()`), *Hide Delegate*.
- **Não apontar:** encadeamento **fluente** (LINQ, RxJS, *builders*, `string`), acesso a DTO/JSON de leitura, navegação em template, `this.form.controls.campo`, *namespaces* e `environment.x.y`.
- **Relaciona-se com:** *Message Chains*, *Inappropriate Intimacy*.

### Regra 6. Não abreviar
- **Treina:** nomes que revelam intenção.
- **Procurar:** `qtd`, `usr`, `calc`, `aux`, `tmp`, siglas privadas.
- **Saída:** nome completo; se fica longo demais, a classe ou o método provavelmente faz coisas demais.
- **Não apontar:** siglas do domínio conhecidas por todos (`CPF`, `ID`, `URL`), `i` em laço curto, convenção do projeto.
- **Relaciona-se com:** `nomenclatura.md`. Esta regra vale para qualquer camada.

### Regra 7. Manter entidades pequenas
- **Treina:** classes e módulos coesos.
- **Referência original:** classe até ~50 linhas e pacote até ~10 arquivos. Use como **termômetro**: em projetos reais, as heurísticas de `code-smells.md` (~300 a 500 linhas por classe) são mais realistas para apontar.
- **Saída:** dividir por responsabilidade (`arquitetura.md`).
- **Não apontar:** classe grande que o diff não fez crescer; código gerado.

### Regra 8. No máximo duas variáveis de instância por classe
- **Treina:** perceber baixa coesão.
- **Procurar:** classe de regra com muitos campos, em que grupos de métodos usam grupos diferentes de campos.
- **Saída:** agrupar campos que andam juntos em objetos próprios; separar a classe.
- **Não apontar:** a regra mais rígida do conjunto. **Nunca** cobrar em entidades, DTOs, componentes de tela, serviços com dependências injetadas (dependências não contam como estado de domínio). Use só como **indício** para a pergunta "esta classe tem um motivo só para mudar?".

### Regra 9. Sem getters, setters e propriedades expostas ("diga, não pergunte")
- **Treina:** pôr a decisão dentro do objeto dono dos dados.
- **Procurar:** código externo que lê o estado para decidir por ele (`if (reserva.Status == Pendente) reserva.Status = Cancelada;`).
- **Saída:** método de comportamento (`reserva.Cancelar()`), que valida a transição.
- **Não apontar:** entidades de ORM, DTOs, modelos de tela, configuração (`IOptions`), *view models*, propriedades lidas pelo template. Em base com **modelo anêmico por decisão**, sugerir só em regra nova e com conversa.
- **Relaciona-se com:** *Anemic Domain Model* (`antipadroes.md`), *Data Class* (`code-smells.md`).

---

## 2. Mapa: regra → o que ela previne

| Regra | Smell / princípio relacionado | Refatoração de saída |
|---|---|---|
| 1. Um nível de indentação | Long Method, condicionais aninhadas | Extrair método, *guard clauses* |
| 2. Sem `else` | Repeated Switches, aberto/fechado | Retorno antecipado, polimorfismo, tabela |
| 3. Encapsular primitivos | Primitive Obsession | Objeto de valor |
| 4. Coleção de primeira classe | Feature Envy, Shotgun Surgery | Encapsular coleção |
| 5. Um ponto por linha | Message Chains, Lei de Demeter | Ocultar delegação |
| 6. Não abreviar | Nomes misteriosos | Renomear |
| 7. Entidades pequenas | Large Class, responsabilidade única | Extrair classe |
| 8. Duas variáveis | Baixa coesão, Data Clumps | Extrair objeto |
| 9. Sem getters/setters | Anemic Domain Model, Tell, Don't Ask | Mover comportamento |

## 3. Como sugerir sem ser pedante

- **Uma menção por tema e por PR:** agrupe as ocorrências do mesmo arquivo e combine regras afins ("regras 1 e 2").
- **Mostre o ganho concreto** (fica mais fácil testar, ler ou mudar o quê?). Sem ganho concreto, não comente.
- **Prefira a pergunta:** "Faria sentido extrair isto para um método com nome?".
- **Não reescreva o PR no comentário;** um trecho curto de "depois" basta.
- **Em mentoria,** use as regras para ensinar, deixando claro que são exercício.
- **Nunca** use o nome "Object Calisthenics" como argumento de autoridade.

## 4. Calibragem em projeto legado

Bases antigas costumam ter centenas de `else`, aninhamento de seis níveis, entidades só com propriedades e CPF como texto. Se o revisor apontar tudo, o parecer vira ruído e o conjunto perde credibilidade.

- Aplicar apenas ao código **novo** do diff, e só nas camadas marcadas ✅ na matriz.
- **Aninhamento profundo e `else` em cascata** em método **novo** de regra de negócio: sugestão útil (💡), que vira 🟡 por `clean-code.md` se esconder bug provável.
- **Primitivo com regra repetida** (CPF validado ou mascarado em vários lugares): sugerir objeto de valor como **tarefa separada**, reaproveitando o utilitário que já existir.
- **Não propor domínio rico** em base anêmica por decisão sem conversa com o time (é decisão de arquitetura; ver `arquitetura.md`).

---

## Perguntas úteis para o PR

- Este método tem mais de um nível de indentação? Dá para extrair ou usar retorno antecipado?
- Este `string`/`int` carrega uma regra que se repete e mereceria um tipo próprio?
- Quem usa esta lista precisa conhecer as regras de manipulação dela?
- Este código está perguntando ao objeto o que ele tem, em vez de pedir que ele faça?
- A regra faz sentido **nesta camada**, ou o framework exige essa forma?

## Como apontar no parecer

```
💡 [sugestão] src/Domain/Services/ServicoAgenda.cs:60-85
Object Calisthenics (regras 1 e 2): o método novo tem quatro níveis de indentação e um
`else` encadeado. Sugestão: retornos antecipados para os casos inválidos e extrair a regra
de conflito para um método com nome (`ConflitaComOutraAula`). Não bloqueia; é uma
oportunidade de leitura mais simples.

💡 [sugestão] src/Domain/Services/ServicoPessoa.cs:40, 77, 112
Object Calisthenics (regra 3): o CPF é `string` livre e é validado e mascarado em três
pontos com regras levemente diferentes. Vale considerar um tipo `Cpf` que valide na
criação e concentre a máscara, reaproveitando o utilitário existente. Sugestão para tarefa
separada, se a regra se repete em outros serviços.

💡 [sugestão] src/Domain/Services/ServicoReserva.cs:132
Object Calisthenics (regra 9, "diga, não pergunte"): o serviço lê `reserva.Status` e altera
o valor diretamente. Se o time quiser concentrar as transições de status, um método
`reserva.Cancelar()` validaria a transição em um só lugar. Fica como conversa: hoje as
entidades seguem o modelo do framework-base.
```

---

## Referências

- Jeff Bay, "Object Calisthenics", em *The ThoughtWorks Anthology* (2008): origem das nove regras.
- Martin Fowler, *Refactoring*: *Replace Nested Conditional with Guard Clauses*, *Replace Primitive with Object*, *Encapsulate Collection*, *Hide Delegate*.
- Lei de Demeter (Lieberherr e Holland, final dos anos 1980).
- *Tell, Don't Ask* (Hunt e Thomas; artigo de Fowler).
- Eric Evans, *Domain-Driven Design*: objetos de valor.
