# CSS / Sass / Less e acessibilidade visual

Guia de revisão para estilos e para a parte visual e interativa da marcação (foco, contraste, alvos de clique, elementos semânticos). Questões de template Angular que não são de estilo (`@if`, `trackBy`, *change detection*) ficam em `angular.md`; nomes de classes em `nomenclatura.md`. Baseia-se na especificação CSS (MDN), nas **WCAG 2.2** (nível AA), no *Angular Style Guide* (estilos de componente) e na documentação de tema das bibliotecas de componentes.

**Regra de ouro:** **siga o sistema visual do projeto** (biblioteca de componentes, *tokens*, variáveis, pré-processador, convenção de classes) e cobre o que **quebra a tela, vaza estilo para outras telas ou exclui pessoas** (foco invisível, contraste baixo, clique só com mouse). Preferência estética não é achado. Aponte apenas o que o diff introduz ou agrava.

### Resumo de severidade

| Severidade | Quando |
|---|---|
| 🔴 bloqueante | Estilo global novo que altera telas não relacionadas (seletor genérico em `styles.css`, `ViewEncapsulation.None` com seletor amplo, `::ng-deep` sem `:host`); conteúdo essencial inacessível por teclado; elemento cobrindo a tela e bloqueando interação; layout quebrado em resolução suportada |
| 🟡 importante | `!important` novo para vencer especificidade; `::ng-deep` novo; foco removido (`outline: none`) sem alternativa; contraste abaixo de 4,5:1 em texto; informação só por cor; ação em `div`/`span` clicável sem teclado nem papel; `img` sem `alt`; largura/altura fixa que estoura com texto longo; `z-index` arbitrário que conflita com modais e menus; sobrescrever componente da biblioteca por seletor interno frágil |
| 🟢 nit | Cor, espaçamento ou fonte soltos quando existe variável; estilo inline estático; seletor profundo; duplicação; prefixo de fabricante à mão; unidade inadequada |
| 💡 sugestão | Criar variável ou *token*; mixin; Grid em vez de Flex aninhado; escala de `z-index`; `prefers-reduced-motion` |

---

## 0. Antes de apontar: descubra o sistema visual do projeto

| O que descobrir | Onde olhar | Por que muda o parecer |
|---|---|---|
| **Biblioteca de componentes** | `package.json`: Bootstrap, ng-bootstrap, Angular Material, PrimeNG, design system interno; CSS por CDN no `index.html` | Sobrescrever deve usar o mecanismo de tema e as variáveis da biblioteca; a versão define o que existe |
| **Pré-processador** | `angular.json` (`style`, `inlineStyleLanguage`), extensões `.css`/`.scss`/`.less` | Não peça mixin num projeto CSS puro; não peça `@use` onde o padrão é `@import` |
| **Tokens e variáveis** | `:root { --... }`, `_variables.scss`, tema da biblioteca, design system | Se existem, valor solto é 🟢; se não existem, não cobre variável que não há |
| **Estilos globais** | `styles.css`/`styles.scss`, `angular.json` → `styles`, CSS de CDN | Tudo ali afeta todas as telas: alteração nova merece atenção redobrada |
| **Encapsulamento** | `ViewEncapsulation` dos componentes, uso de `:host` e `::ng-deep` | `::ng-deep` está depreciado e vaza; com `None`, o CSS do componente vira global |
| **Convenção de classes** | BEM, utilitárias (Bootstrap, Tailwind), por componente | Siga a existente |
| **Navegadores suportados** | `.browserslistrc`, `browserslist` no `package.json` | Define se `:has()`, *container queries*, `gap` em flex, `inset` podem ser usados |
| **Requisitos de acessibilidade** | `AGENTS.md`, contrato, política do cliente (WCAG AA, eMAG em órgãos públicos) | Define se acessibilidade é exigência (sobe severidade) ou boa prática |
| **Resoluções e dispositivos** | Requisito da US, uso real (desktop interno, celular, monitor de TV) | Não cobre responsividade de tela que só roda em desktop, salvo requisito |

---

## 1. Escopo e vazamento de estilo

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Seletor genérico em arquivo global** | `button {}`, `.title {}`, `table td {}`, `.modal {}` em `styles.css` | Classe específica, ou mover para o componente | 🔴 se altera telas não relacionadas; 🟡 nos demais |
| **`::ng-deep` / `/deep/` / `>>>`** | Uso novo | Prefixar com `:host` (`:host ::ng-deep .x`), usar variáveis ou API de tema da biblioteca, ou classe de painel (`panelClass`, `styleClass`) | 🟡 (🔴 sem `:host`, pois vira global) |
| **`ViewEncapsulation.None`** | Componente novo sem encapsulamento | Encapsulamento padrão; se inevitável, prefixar todos os seletores com o seletor do componente | 🟡 |
| **Sobrescrever a biblioteca por classes internas** | `.p-datatable-wrapper .p-...`, `.mat-mdc-...`, classes internas do Bootstrap | Variáveis/tema da biblioteca ou classe própria no ponto de uso; classes internas mudam na atualização | 🟡 |
| **Estilo inline estático** | `style="margin-top: 10px; color: #333"` no HTML | Classe no CSS do componente ou utilitária da biblioteca | 🟢 (por arquivo, agrupado) |
| **`[ngStyle]`/`[style.x]` para valor dinâmico** | Valor calculado em execução | Aceitável; para estados, prefira `[class.x]` | — |

## 2. Especificidade e organização

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **`!important`** | Uso novo para vencer outra regra | Resolver na origem: seletor adequado, ordem, camada (`@layer`, se suportado), variável da biblioteca | 🟡; 🟢 em classe utilitária que precisa sempre vencer (convenção do projeto) |
| **Seletor profundo** | `.a .b .c .d .e`, ou aninhamento de pré-processador com mais de três níveis | Classe direta | 🟢 |
| **Seletor por ID** | `#botaoSalvar {}` em estilo | Classe | 🟢 |
| **Seletor por estrutura** | `div > div:nth-child(3) span` | Classe no elemento | 🟢 (🟡 se quebra quando a marcação muda) |
| **Duplicação** | Blocos iguais em vários componentes | Classe compartilhada, mixin ou variável | 🟢 |
| **Código morto** | Classes que nenhum template usa | Remover | 🟢 |
| **Ordem** | Regra que sobrescreve outra no mesmo arquivo por acidente | Consolidar | 🟢 |

## 3. Valores, variáveis e unidades

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Cor solta** | `#3a3a3a`, `rgb(...)` quando existe variável ou *token* | Variável do projeto ou da biblioteca | 🟢 (🟡 se a cor do diff diverge da identidade, como um tom de erro diferente do padrão) |
| **Paleta crescendo** | Diff introduz tons quase iguais aos existentes | Reusar o existente | 🟢 |
| **Número mágico** | `margin-top: 37px`, `top: -13px` | Escala de espaçamento do projeto, ou comentário do porquê | 🟢 |
| **Unidades** | `font-size` em `px` onde o projeto usa `rem`; altura fixa em contêiner de texto | `rem`/`em` para tipografia e espaçamento; `px` para bordas | 🟢 |
| **Nome pela aparência** | `--vermelho`, `.texto-azul` | Pela função (`--cor-erro`, `.texto-destaque`) | 🟢 |
| **Prefixo de fabricante à mão** | `-webkit-`, `-ms-` | *Autoprefixer* do *build* cuida | 🟢 |
| **`calc()` e funções** | Valor resultante colado sem explicação | `calc(100vh - var(--altura-cabecalho))` | 💡 |

## 4. Layout e responsividade

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Layout com `float`/`position: absolute`** | Estruturar página com posicionamento | Flexbox ou Grid, ou o *grid* da biblioteca | 🟢 (🟡 se quebra) |
| **Dimensão fixa** | `width: 850px`, `height: 40px` em contêiner com texto variável | `max-width`, `min-height`, `flex`, unidades relativas | 🟡 se estoura com texto longo ou zoom |
| **Overflow** | Nome, e-mail, título de US ou tabela larga estourando o contêiner | `overflow-wrap: anywhere`, `text-overflow: ellipsis` com `title`, rolagem horizontal na tabela | 🟡 |
| **`z-index` arbitrário** | `z-index: 9999`, `99999` | Escala combinada (conteúdo < cabeçalho < menu < modal < notificação); conferir com modais e *dropdowns* da biblioteca | 🟡 se pode cobrir modal ou menu |
| **Pontos de quebra soltos** | `@media (max-width: 767px)` repetido | Variável/mixin ou os da biblioteca | 🟢 |
| **Responsividade exigida** | Tela nova que a US pede para celular, sem *media queries* ou *grid* responsivo | Grid da biblioteca, unidades relativas | 🟡 |
| **Imagem estourando** | Sem `max-width: 100%` | Restringir ao contêiner | 🟢 |
| **Unidades de viewport** | `100vh` em celular (barra do navegador) | `100dvh` se suportado, ou layout flexível | 🟢 |

## 5. Acessibilidade visual e de interação (WCAG 2.2 AA)

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Foco invisível** | `outline: none`/`0` sem estilo de `:focus-visible` | Indicador de foco visível | 🟡 (🔴 se a tela depende de teclado) |
| **Contraste** | Texto com contraste abaixo de 4,5:1 (3:1 para texto grande e ícones essenciais); cinza claro sobre branco | Ajustar a cor; conferir com ferramenta de contraste | 🟡 |
| **Informação só por cor** | Status indicado só pela cor da linha ou do ícone | Texto, ícone com rótulo ou padrão | 🟡 |
| **Ação em elemento não interativo** | `<div (click)>`, `<span (click)>`, `<i (click)>`, `<tr (click)>` | `<button>`/`<a>`; se não der, `role`, `tabindex="0"` e teclado (`keydown.enter`) | 🟡 |
| **Ícone sem texto** | Botão só com ícone (`fa-trash`) sem `aria-label` ou texto oculto | `aria-label` ou texto visível só para leitores | 🟡 |
| **Imagem** | `<img>` sem `alt`; imagem decorativa sem `alt=""` | `alt` descritivo, ou vazio para decorativa | 🟡 |
| **Formulário** | Campo sem `<label>` associado (só *placeholder*) | `label for`/`aria-labelledby` | 🟡 |
| **Alvo de clique pequeno** | Ícones clicáveis menores que 24×24 px sem espaço ao redor | Aumentar área clicável | 🟢 |
| **Movimento** | Animação longa ou intermitente | Respeitar `prefers-reduced-motion` | 💡 |
| **Escondido de forma errada** | Conteúdo importante só em `::before`/`::after`, ou escondido visualmente mas necessário para leitor de tela com `display: none` | Texto real no HTML; classe de texto só para leitores | 🟢 |
| **Zoom** | Layout que quebra com zoom de 200% | Unidades relativas, sem altura fixa | 🟢 (🟡 se exigido) |

## 6. Desempenho

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Animação de propriedade de layout** | Animar `width`, `height`, `top`, `left`, `box-shadow` | `transform` e `opacity` | 🟢 |
| **`@import` em cascata em CSS** | `@import url(...)` no CSS final | Incluir pelo *build* | 🟢 |
| **Fontes e ícones** | Nova família de fonte ou nova biblioteca de ícones quando já há uma | Reusar a existente | 🟡 (aumenta o carregamento e a inconsistência) |
| **Imagem de fundo pesada** | Imagem grande sem compressão | Otimizar, formato moderno | 🟢 |
| **CSS global inchado** | `styles.css` crescendo com regras de uma tela só | Mover para o componente | 🟢 |

## 7. Sass e Less

- **Aninhamento** com mais de três níveis: gera seletores pesados. 🟢
- **`@extend`** com cuidado: pode gerar seletores inesperados; prefira mixin ou classe. 🟢
- **`@use`/`@forward`** em Sass moderno; `@import` está depreciado no Dart Sass, mas siga o padrão do projeto até a migração. 🟢
- **Variáveis de pré-processador × variáveis CSS:** as primeiras somem na compilação; para tema em execução, use `--variáveis`. 💡
- **Mixins de ponto de quebra** reaproveitados em vez de números soltos. 🟢

## 8. Compatibilidade

- Recurso novo (`:has()`, *container queries*, *nesting* nativo, `@layer`, `gap` em flex em navegadores antigos) conferido contra o `browserslist`. 🟡 se não suportado
- Estilo que depende do comportamento de versão específica da biblioteca (classes internas) quebra na atualização. 🟡
- CSS de CDN (Bootstrap, ícones): não alterar versão ou ordem sem testar as telas que dependem dela. 🟡

## 9. O que não apontar

- Preferência estética (tom de cor, espaçamento) sem regra do projeto ou do design.
- Formatação de CSS que a ferramenta resolve.
- `!important` em classe utilitária que precisa sempre vencer, quando é convenção do projeto.
- `[ngStyle]`/`[style.x]` com valor realmente dinâmico.
- `::ng-deep` **existente** que o diff não tocou (no máximo, mencione se o diff copia o padrão).
- Valor solto quando o projeto não tem variáveis nem *tokens*.
- Responsividade em tela que só roda em desktop interno, se não for requisito.
- Prefixos de fabricante em CSS legado não tocado.

## 10. Calibragem em projeto legado

Bases antigas costumam ter `styles.css` com milhares de linhas, centenas de `!important`, dezenas de `::ng-deep`, centenas de cores literais diferentes, estilo inline em grande parte dos templates, `font-size` em `px`, `outline: none` e ações em `<div (click)>`.

- Cobre **o estilo novo**: componente novo com estilo encapsulado, sem `!important` nem `::ng-deep` novos, com foco visível e ações em `<button>`.
- **Padrão legado copiado** (mais um `::ng-deep` sem `:host`, mais um `!important`): aponte no trecho novo e mostre a alternativa; não peça a limpeza do arquivo.
- **Variáveis inexistentes:** sugira criar *tokens* como tarefa separada; não cobre o uso de algo que não existe.
- **Acessibilidade:** sem exigência contratual, trate como 🟡 no código novo e 💡 no legado; com exigência (WCAG/eMAG), siga a severidade da tabela mesmo em legado tocado.
- **Mudanças em `styles.css` global:** sempre conferir quais telas usam o seletor alterado.

---

## Perguntas úteis para o PR

- Este estilo afeta apenas este componente? E se outra tela tiver a mesma classe?
- Este valor existe como variável, *token* ou classe da biblioteca?
- Este `!important` ou `::ng-deep` poderia ser resolvido de outra forma?
- O que acontece com texto longo, tela pequena ou zoom de 200%?
- Consigo usar esta tela só com o teclado? O foco aparece?
- A informação continua compreensível sem cor?
- Este `z-index` fica acima ou abaixo dos modais e menus da biblioteca?

## Como apontar no parecer

```
🔴 [bloqueante] src/styles.css:812-820
Vazamento de estilo: a regra nova `.modal-body { padding: 0 }` está no arquivo global e
altera todos os modais da aplicação, não só o do relatório. Sugestão: mover para o CSS
do componente, ou usar uma classe específica (`.modal-relatorio .modal-body`).

🟡 [importante] src/app/agenda/agenda-filtro.component.css:14, 22, 31
`::ng-deep` sem `:host` em três regras: os estilos do *dropdown* passam a valer para a
aplicação inteira depois que este componente é carregado. Sugestão: prefixar com
`:host ::ng-deep`, ou usar a classe de painel do componente da biblioteca.

🟡 [importante] src/app/agenda/agenda-lista.component.html:48
Ação inacessível por teclado: o ícone de exclusão é um `<i (click)>`, sem foco nem
rótulo. Sugestão: `<button type="button" class="btn btn-link" aria-label="Excluir evento">`
com o ícone dentro.

🟢 [nit] src/app/agenda/agenda-lista.component.css:5, 19, 40
Cores soltas (`#d9534f`, `#5cb85c`): o projeto já usa as classes de tema da biblioteca
(`text-danger`, `text-success`). Sugestão: reaproveitar.
```

---

## Referências

- MDN Web Docs: especificidade, cascata, `@layer`, Flexbox, Grid, unidades.
- W3C, *Web Content Accessibility Guidelines* (WCAG) 2.2: 1.4.3 contraste, 1.4.1 uso de cor, 2.1.1 teclado, 2.4.7 foco visível, 2.5.8 tamanho de alvo.
- eMAG (Modelo de Acessibilidade em Governo Eletrônico), quando aplicável.
- Angular: estilos de componente, `ViewEncapsulation`, depreciação de `::ng-deep`.
- Documentação de tema das bibliotecas em uso (Bootstrap, Angular Material, PrimeNG).
- Sass: módulos (`@use`/`@forward`) e depreciação do `@import`.
