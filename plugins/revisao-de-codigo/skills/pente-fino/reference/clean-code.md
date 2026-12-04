# Clean Code

Guia para revisar a **legibilidade e a manutenibilidade** do código novo no nível de **função, condição, comentário e classe**. Baseia-se em *Clean Code* (Robert C. Martin), *Refactoring* (Martin Fowler), *A Philosophy of Software Design* (John Ousterhout) e *The Pragmatic Programmer* (Hunt e Thomas).

**Divisão de responsabilidades com os outros guias**, para não apontar o mesmo problema duas vezes:

| Tema | Guia dono |
|---|---|
| Sintomas catalogados (Long Method, Large Class, Feature Envy…) | `code-smells.md` |
| Nomes de variáveis, métodos, classes e arquivos | `nomenclatura.md` |
| SOLID, camadas, acoplamento entre módulos | `arquitetura.md` |
| Erros, exceções, `catch` genérico | `tratamento-de-erros.md` |
| Tipagem (`any`, `dynamic`, nulabilidade) | `typescript.md` e `csharp-dotnet.md` |
| Regras rígidas de disciplina OO | `object-calisthenics.md` |

**Regra de ouro:** os princípios são **guias de conversa, não leis**. Aponte quando a dificuldade for **concreta e explicável** ("para entender o fluxo principal preciso ler 120 linhas e quatro níveis de `if`"), e não quando só discordar do estilo. O padrão escrito do projeto prevalece. Aponte apenas o que o diff **introduz ou agrava**.

### Resumo de severidade

| Severidade | Quando |
|---|---|
| 🔴 bloqueante | Quase nunca por legibilidade pura. Só quando a falta de clareza **esconde um bug identificado** (condição invertida, efeito colateral que corrompe dado); nesse caso, aponte o bug pelo guia de bugs e cite a legibilidade como causa |
| 🟡 importante | Função nova que mistura responsabilidades e impede testar a regra; efeito colateral escondido; parâmetro booleano ou número mágico que já gerou ou pode gerar erro de regra; duplicação de **regra de negócio** |
| 🟢 nit | Melhoria local de leitura: extrair condição para variável, retorno antecipado, comentário redundante, código comentado |
| 💡 sugestão | Estrutura alternativa (tabela de decisão, polimorfismo, objeto de parâmetros) |

---

## 0. Antes de apontar: descubra o contexto do projeto

| O que descobrir | Onde olhar | Por que muda o parecer |
|---|---|---|
| Regras escritas de estilo e tamanho | `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING`, guia do time | Regra escrita vira referência e pode subir a severidade; sem regra, é opinião |
| Ferramentas automáticas | `.editorconfig`, `.prettierrc`, ESLint/TSLint, analisadores Roslyn, Sonar | O que a ferramenta resolve **não se aponta** à mão; se a ferramenta existe mas não roda (sem *target* ou CI), registre uma vez |
| Constantes e enums existentes | `constants/`, `enums/`, `shared/`, `Domain/Enums` | Antes de pedir "crie uma constante", aponte a que já existe |
| Utilitários existentes | `utils/`, `helpers/`, `Extensions/`, `shared/` | Duplicação de utilitário é o achado mais útil e mais barato de corrigir |
| Padrão de comentário e documentação | `/// <summary>` em APIs públicas, JSDoc, README de módulo | Se o projeto documenta métodos públicos, ausência em método público novo é 🟢 |
| Idioma do código | Domínio em português, termos técnicos em inglês? | Misturar idiomas fora do padrão é assunto de `nomenclatura.md` |
| Estado do legado | Tamanho de arquivos, aninhamento, quantidade de `else` e de código comentado | Calibra o tom (seção 9) |
| Modelo de domínio | Rico (comportamento na entidade) ou anêmico (serviços com a regra) | Não cobrar "dados e comportamento juntos" em base anêmica por decisão |

---

## 1. Funções e métodos

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Faz uma coisa só** | A descrição precisa de "e" ("valida **e** calcula **e** grava **e** notifica") | Extrair etapas com nomes de intenção; o método principal vira um roteiro legível | 🟡 se impede testar a regra; senão 🟢 |
| **Tamanho** | Método novo que não cabe na tela ou que o diff fez crescer muito | Perguntar "dá para dividir sem perder clareza?"; tamanho é sintoma, não regra | 🟢 (🟡 se acompanhado de mistura de responsabilidades) |
| **Um nível de abstração** | Decisão de negócio misturada com detalhe de baixo nível (montar texto, formatar data, montar SQL, mexer em DOM) | Extrair o detalhe para método ou utilitário | 🟢 |
| **Aninhamento** | Três ou mais níveis de `if`/`for`/`try` | Retorno antecipado (*guard clauses*), extrair o corpo do laço | 🟢 (🟡 se esconde caminho não tratado) |
| **Parâmetros demais** | Quatro ou mais parâmetros, principalmente do mesmo tipo em sequência (`int, int, int`) | Objeto de parâmetros, *builder*, ou perguntar se o método faz coisas demais | 🟢; 🟡 se dois parâmetros do mesmo tipo podem ser trocados sem o compilador perceber |
| **Parâmetro booleano que muda o comportamento** | `salvar(item, true)`, `Obter(id, false, true)` | Dois métodos com nomes explícitos, enum, ou argumento nomeado (`reenviarTodos: true` em C#) | 🟢; 🟡 com dois ou mais booleanos seguidos |
| **Comando × consulta** | Método `obter`/`verificar`/`get` que também altera estado | Separar consulta de mudança | 🟡 se a mudança é inesperada para quem chama |
| **Efeito colateral escondido** | Alterar o objeto ou a lista recebida, estado global, `static` mutável, `sessionStorage`, variável de classe usada como "retorno" | Devolver novo valor; deixar a mudança explícita no nome (`aplicarDesconto`) | 🟡 |
| **Parâmetro de saída** | `out`/`ref` sem necessidade, objeto recebido preenchido como retorno | Retornar tupla, *record* ou objeto de resultado | 🟢 |
| **Atualização sem efeito** | Método que sempre grava, emite ou notifica, mesmo quando o valor não mudou (`setValue` em todo `ngOnChanges`, `Update` sem comparar) | Comparar antes e só agir se houve mudança; deixar explícito no nome quando a gravação incondicional é proposital | 🟢; 🟡 se dispara integração, auditoria ou *loop* (ver `bugs-comuns.md`) |
| **Retorno inconsistente** | Às vezes `null`, às vezes lista vazia, às vezes exceção para o mesmo caso | Escolher um contrato e manter (lista vazia para coleção) | 🟡 se o chamador não trata um dos casos |

## 2. Condições e fluxo

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Condição complexa** | `if (a && !b \|\| c && d.length > 0)` | Variável ou método com nome (`const podeCancelar = …`) | 🟢 |
| **Precedência ambígua** | `&&` e `\|\|` misturados sem parênteses | Parênteses explícitos; **verifique se a lógica está certa**, é fonte clássica de bug (ver `bugs-comuns.md`) | 🟡, ou 🔴 se a condição está errada |
| **Negação dupla e condição invertida** | `if (!naoPossui)`, `if (!(x !== y))` | Reescrever na forma positiva | 🟢 |
| **Números e textos mágicos** | `status === 4`, `tipoId == 2`, `'GESTAO DE SALA'`, `diaSemana == 7` espalhados | Enum ou constante nomeada, **reaproveitando a existente** | 🟢; 🟡 se o mesmo valor mágico aparece em vários pontos da regra ou já existe enum que o diff ignorou |
| **`switch`/`if` repetido pelo mesmo critério** | O mesmo `switch (tipo)` em vários lugares | Tabela de decisão (mapa), polimorfismo, *strategy*, só se o ganho for real | 💡 |
| **Ternário aninhado** | `a ? b : c ? d : e` | `if` com retorno antecipado ou mapa | 🟢 |
| **Fluxo por exceção** | `try/catch` usado como `if` | Verificação explícita (ver `tratamento-de-erros.md`) | 🟢 |
| **Ramo morto** | `if (false)`, condição sempre verdadeira, `else` inalcançável | Remover; se for proposital, explicar | 🟢 (🟡 se indica lógica errada) |

## 3. Comentários e documentação

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Comentário que repete o código** | `// incrementa i` | Remover | 🟢 |
| **Comentário que pede desculpa** | "gambiarra", "não mexer", "não sei por que funciona" | Reescrever o código ou registrar o motivo real e um item de trabalho | 🟢 (💡 com tarefa) |
| **Comentário desatualizado ou enganoso** | Diz uma coisa, o código faz outra | Corrigir ou remover; comentário errado é pior que nenhum | 🟡 se induz a erro de regra |
| **Código comentado** | Blocos `// this.servico.x(...)`, métodos inteiros comentados | Remover; o histórico está no Git | 🟢 (por bloco agrupado, uma menção por arquivo) |
| **`TODO`/`FIXME` sem dono** | `// TODO arrumar depois` | Vincular a um item de trabalho (`AB#123`, issue) ou resolver | 🟢 |
| **Porquê ausente onde importa** | Regra de negócio não óbvia, contorno de bug de biblioteca, valor escolhido por exigência externa | Comentário curto com o **porquê** e, se houver, link da US ou do chamado | 🟢 |
| **Documentação pública** | Método público, endpoint, função exportada, em projeto que documenta (`/// <summary>`, JSDoc) | Documentar intenção, parâmetros relevantes e exceções | 🟢 |
| **Log de depuração esquecido** | `console.log`, `Debug.WriteLine`, `print` | Remover ou trocar pelo logger do projeto (e sem dados pessoais) | 🟢; 🟡 se expõe dado sensível (ver `seguranca.md`) |

## 4. Classes e módulos

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Coesão** | Grupos de métodos que usam campos diferentes | Separar em duas classes | 💡 (🟡 se o diff cria a mistura) |
| **Classe que cresce a cada PR** | Serviço ou componente com milhares de linhas recebendo mais um bloco | Pôr o código **novo** em classe própria em vez de engordar a antiga | 🟡 se o diff adiciona responsabilidade nova; 💡 para dividir a existente |
| **Ordem de leitura** | Métodos auxiliares longe de quem os chama; públicos misturados com privados | Do mais geral para o mais detalhado, seguindo a convenção do projeto | 🟢 |
| **Encapsulamento** | Campos públicos mutáveis, coleção interna exposta para modificação | Expor o mínimo; leitura somente quando possível | 🟢 |
| **Dados e comportamento** | Regra que pertence a um objeto implementada em vários serviços | Mover a regra para o dono dos dados, **quando o projeto adota domínio rico** | 💡 |
| **Módulo "utilitário" genérico** | `Utils`, `Helper`, `Common` acumulando funções sem relação | Agrupar por assunto (`data.util`, `texto.util`) | 💡 |

## 5. Duplicação e reaproveitamento

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Regra de negócio duplicada** | Mesma validação, cálculo ou transição de status em dois ou mais lugares | Centralizar em um ponto | 🟡 (as cópias divergem com o tempo) |
| **Estado redundante** | Campo, propriedade ou variável que guarda o que dá para calcular de outro dado (`total` ao lado da lista de itens, `possuiItens` ao lado de `itens`, `nomeCompleto` ao lado de nome e sobrenome) e precisa ser atualizado à mão | Calcular quando precisar (*getter*, `computed`, método); se guardar é necessário por desempenho, atualizar num único ponto | 🟢; 🟡 se já existe caminho no diff que muda a origem sem atualizar a cópia |
| **Utilitário reinventado** | Formatação de data, máscara de CPF, montagem de filtro, *debounce* já existentes no projeto | Apontar o utilitário existente com caminho | 🟢; 🟡 se a versão nova tem comportamento diferente |
| **Copiar e colar com pequenas mudanças** | Blocos quase idênticos no diff | Extrair com parâmetro, se o motivo para mudar é o mesmo | 🟢 |
| **Abstração prematura** | Interface, classe base ou genérico criado "para reaproveitar depois", com um único uso | Manter simples até existir o segundo uso (regra de três) | 💡 |
| **DRY forçado** | Dois trechos parecidos com motivos diferentes para mudar, unificados com `if` por tipo | Separar de novo | 💡 |

## 6. Simplicidade

- **YAGNI:** parâmetro, configuração ou ramo para cenário que a US não pede. 💡 (🟢 se adiciona complexidade visível)
- **Esperteza desnecessária:** *one-liner* denso, operador obscuro, truque de linguagem onde um `for` simples seria mais claro. 🟢
- **Profundidade × largura** (Ousterhout): prefira poucas funções com interface simples e implementação rica a muitas funções rasas que só repassam chamadas. 💡
- **Consistência:** fazer a mesma coisa do mesmo jeito que o restante do projeto vale mais que a "forma ideal" isolada. 🟢

## 7. Testes como termômetro de clareza

- Código difícil de testar costuma estar acoplado ou misturar responsabilidades (ver `arquitetura.md`).
- Teste com montagem enorme (*arrange* de 50 linhas) indica unidade com dependências demais.
- Os testes seguem as mesmas regras de leitura: nome que descreve o cenário, **Arrange / Act / Assert** visíveis, sem lógica condicional dentro do teste.

## 8. O que não apontar

- Estilo pessoal sem regra no projeto (posição de chave, ordem de `import`, aspas).
- Formatação que a ferramenta resolve, ou que o projeto padronizou diferente da sua preferência.
- Código legado que o diff não tocou (no máximo, uma menção separada como achado pré-existente, fora do escopo do PR).
- Tamanho de método por si só, sem dificuldade concreta.
- `else` simétrico e curto, ternário legível, `switch` simples.
- Métodos com muitos parâmetros impostos pelo framework (construtor com injeção de dependência, assinatura de *handler*, `@Input` de componente).
- "Clean Code" ou "Uncle Bob" como argumento de autoridade, sem um problema concreto de leitura.

## 9. Calibragem em projeto legado

Bases antigas costumam ter métodos de centenas de linhas, classes de milhares, dezenas de números mágicos (`status === 4`), blocos de código comentado e `return null` como contrato. Se o revisor apontar tudo, o parecer vira ruído.

- Aplique só ao código **novo ou alterado** pelo diff.
- **Escoteiro com moderação:** sugerir melhorar o trecho tocado (extrair uma condição, trocar um número mágico pelo enum existente) é bem-vindo como 🟢; pedir refatoração do arquivo inteiro não é.
- Método legado longo que recebeu **mais um ramo**: aponte o ramo novo e sugira extraí-lo; não peça a divisão do método inteiro no mesmo PR.
- Classe gigante: aceite a mudança pontual; sugira que **funcionalidade nova** nasça em classe própria.
- Valores mágicos repetidos no legado: se o diff usa o mesmo valor, sugira criar ou reaproveitar o enum como **tarefa separada** quando a troca não couber no PR.

---

## Perguntas úteis para o PR

- Consigo explicar o que esta função faz em uma frase, sem usar "e"?
- Um colega novo entenderia este trecho na primeira leitura?
- Este `if` aninhado pode virar retorno antecipado?
- O que significa este `4`? Já existe enum ou constante para ele?
- Quem chama este método sabe que ele altera o objeto recebido?
- Este comentário diz o **porquê** ou só repete o código?
- Já existe um utilitário que faz isto no projeto?
- Isto está sendo feito para um caso que a US pede, ou "para o futuro"?

## Como apontar no parecer

```
🟡 [importante] src/app/pedidos/pedido.service.ts:88-142
Responsabilidades misturadas: `processarPedido` valida, calcula o valor, grava e envia
e-mail em 54 linhas, com quatro níveis de `if`. Isso impede testar o cálculo isolado e
esconde o fluxo principal. Sugestão: extrair `validar`, `calcularValor` e `notificar`, e
usar retornos antecipados para os casos de erro. O que acha?

🟢 [nit] src/app/agenda/agenda.component.ts:77, 80, 214
Números mágicos: `tipo === 2` e `tipo === 3` sem nome, e o projeto já tem o enum
`TipoVisualizacao` em `shared/enums`. Sugestão: usar `TipoVisualizacao.Semana` e
`TipoVisualizacao.Mes` nos três pontos.

🟢 [nit] src/Domain/Services/ServicoContrato.cs:310
Parâmetro booleano: `Gerar(contratoId, true, false)` não diz o que `true` e `false`
significam. Sugestão: argumentos nomeados (`enviarEmail: true, reprocessar: false`) ou um
enum de opções.

🟢 [nit] src/app/relatorios/relatorio.component.ts:45-60, 102-118
Código comentado em dois blocos. Pode ser removido; o histórico fica no Git.
```

---

## Referências

- Robert C. Martin, *Clean Code* (2008): funções, comentários, nomes, classes.
- Martin Fowler, *Refactoring* (2ª ed., 2018): *Extract Function*, *Replace Nested Conditional with Guard Clauses*, *Introduce Parameter Object*, *Remove Flag Argument*, *Separate Query from Modifier*.
- John Ousterhout, *A Philosophy of Software Design* (2018): módulos profundos, complexidade como dependência e obscuridade.
- Andrew Hunt e David Thomas, *The Pragmatic Programmer* (2ª ed., 2019): DRY como conhecimento, não como texto.
- Kent Beck, regras do design simples e YAGNI.
