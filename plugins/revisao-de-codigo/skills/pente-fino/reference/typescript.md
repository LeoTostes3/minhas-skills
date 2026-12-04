# TypeScript

Guia de revisão para código TypeScript (front-end ou Node), independente de framework. Questões específicas de Angular (RxJS em componente, *change detection*, templates) ficam em `angular.md`; nomes em `nomenclatura.md`; legibilidade em `clean-code.md`. Baseia-se no *TypeScript Handbook*, nas regras do `typescript-eslint` e em *Effective TypeScript* (Dan Vanderkam).

**Regra de ouro:** o tipo é uma **promessa verificada só em compilação**. Cobre o que faz o tipo mentir (`any`, `as`, `!`, dado externo não validado) e o que gera bug em execução (nulos, igualdade frouxa, datas, promessas soltas). **Confira o `tsconfig.json` e a versão do compilador antes de cobrar:** em projeto sem `strict`, o compilador não protege nulos nem `any` implícito, e a revisão precisa compensar no código novo, sem exigir ligar o `strict` no PR.

### Resumo de severidade

| Severidade | Quando |
|---|---|
| 🔴 bloqueante | Erro de tipo silenciado que esconde bug identificado (`as any` para passar dado no formato errado); promessa sem tratamento em fluxo que grava dado; afrouxar o `tsconfig` para o build passar |
| 🟡 importante | `any` novo em contrato (serviço, modelo, retorno público); `as`/`!` sem garantia; nulo não tratado em dado externo; `\|\|` descartando `0`/`''`/`false` válidos; `==` com tipos diferentes; data em texto interpretada no fuso errado; `@ts-ignore` sem justificativa; API depreciada nova (`toPromise`) |
| 🟢 nit | `any` local de curto alcance; `let` que poderia ser `const`; `var`; retorno sem tipo explícito em função pública; `parseInt` sem base; tipos `Object`/`{}`/`Function` |
| 💡 sugestão | *Union types*, *discriminated unions*, `satisfies`, `readonly`, tipos utilitários, *type guards* |

---

## 0. Antes de apontar: descubra a configuração do projeto

| O que descobrir | Onde olhar | Por que muda o parecer |
|---|---|---|
| **Modo estrito** | `tsconfig.json`: `strict`, `noImplicitAny`, `strictNullChecks`, `strictPropertyInitialization`, `noImplicitReturns`, `useUnknownInCatchVariables`, `noUncheckedIndexedAccess` | Sem `strictNullChecks`, `T` aceita `null` em silêncio: o revisor é a única defesa contra nulos no código novo |
| **Checagem de template** (Angular) | `angularCompilerOptions`: `strictTemplates`, `fullTemplateTypeCheck` | Sem ela, erro de tipo no HTML só aparece em execução |
| **Versão do TypeScript** | `package.json` (`typescript`) | Não peça recurso que a versão não tem (tabela abaixo) |
| **`target` e `lib`** | `tsconfig.json` | Define se `?.`, `??`, `Array.prototype.at`, `structuredClone` existem sem *polyfill* |
| **Lint** | `.eslintrc*`/`eslint.config.*` com `typescript-eslint`, ou `tslint.json` (depreciado); existe *script* que roda? | O que o lint pega não se aponta; se o lint só existe como arquivo e não roda, a revisão compensa |
| **Formatação** | `.prettierrc`, `.editorconfig` | Não comente formatação que a ferramenta resolve |
| **Modelos** | `interface`/`type` ou `class` para dados da API? | Siga o padrão; `class` para DTO só se houver comportamento ou o projeto padronizou |
| **Datas** | `moment`, `date-fns`, `dayjs`, `Date` puro, utilitários próprios | Datas são a fonte de bug mais comum; aponte o utilitário que já existe |
| **Biblioteca reativa** | RxJS (versão), Promises, `async/await` | Define a forma correta de converter e cancelar |

### Recursos por versão (não cobre o que a versão do projeto não tem)

| Versão | Recurso |
|---|---|
| 3.7 | `?.` e `??`; funções de asserção (`asserts x is T`) |
| 4.0 a 4.4 | Tuplas variádicas; *template literal types*; `unknown` em `catch` (`useUnknownInCatchVariables`, 4.4) |
| 4.9 | `satisfies`; `accessor` |
| 5.0 | Decoradores padrão (ECMAScript); `const` em parâmetros de tipo |
| 5.2 | `using` / `await using` (descarte explícito) |
| 5.4 | `NoInfer<T>` |
| 5.5 | Predicados de tipo inferidos (`filter(x => x !== null)` já estreita o tipo) |

---

## 1. Tipagem

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **`any`** | `: any`, `any[]`, `Observable<any>`, parâmetro sem tipo em projeto sem `noImplicitAny` | Interface ou `type` do contrato; `unknown` com verificação para dado realmente desconhecido | 🟡 em contrato público (serviço, modelo, `@Input`, retorno); 🟢 em variável local de curto alcance |
| **`as any` / `<any>`** | Conversão para escapar do compilador | Corrigir o tipo na origem; *type guard* | 🟡 (🔴 se esconde dado em formato errado) |
| **`as Tipo` forçado** | `resposta as Pedido`, `{} as Filtro` | Validar ou construir o objeto completo; *type guard* (`x is Pedido`); `satisfies` para checar sem alargar | 🟡 se o valor pode não ter o formato |
| **`!` (non-null assertion)** | `this.form.get('x')!.value`, `lista.find(...)!.id` | Tratar o caso ausente; `!` só com garantia por construção | 🟡 |
| **Dado externo tipado sem validação** | Resposta de API, `JSON.parse`, `localStorage`, parâmetros de rota tratados como confiáveis | O tipo não valida em execução: checar campos críticos, ou validar com esquema se o projeto usa | 🟡 em regra crítica |
| **Strings livres para estados** | `status: string` comparado com `'ATIVO'`, `'Ativo'`, `'ativo'` | *Union type* (`'ativo' \| 'inativo'`) ou `enum` existente | 🟡 se a comparação já diverge; senão 💡 |
| **Tipos pouco informativos** | `Object`, `{}`, `Function`, `object` | Tipo preciso, assinatura de função (`(id: number) => void`) | 🟢 |
| **Retorno implícito** | Método público de serviço ou utilitário sem tipo de retorno | Declarar o retorno, para o contrato não mudar sem querer | 🟢 |
| **Opcional × nulo** | `campo?: T`, `T \| null`, `T \| undefined` usados sem critério | Intenção clara: opcional = pode não vir; `null` = veio vazio | 🟢 |
| **Tipos duplicados** | A mesma interface redeclarada em vários arquivos | Reusar o modelo existente; `Pick`/`Omit`/`Partial` para variações | 🟢 |
| **Estados impossíveis representáveis** | `{ carregando: boolean; erro?: string; dados?: T }` com combinações inválidas | *Discriminated union* (`{ estado: 'carregando' } \| { estado: 'erro'; mensagem: string } \| ...`) | 💡 |
| **`enum` numérico em contrato** | Enum gravado em banco ou API sem valores explícitos | Valores explícitos (`Ativo = 1`), nunca reordenar | 🟡 se a ordem mudou |

## 2. Nulos, falsos e igualdade

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Acesso a dado que pode faltar** | `resposta.result.itens.length` sem checagem, em projeto sem `strictNullChecks` | `?.` e tratamento explícito do vazio | 🟡 |
| **`\|\|` como valor padrão** | `quantidade \|\| 10`, `nome \|\| ''` onde `0`, `''` ou `false` são válidos | `??` | 🟡 se o valor falso é válido |
| **Verificação de "vazio" por verdade** | `if (valor)` com número que pode ser `0`, ou lista vazia tratada como "tem valor" | Comparação explícita (`!== null`, `.length > 0`) | 🟡 se `0` é válido |
| **Igualdade frouxa** | `==` e `!=` comparando tipos diferentes (`id == '12'`, `status != 0`) | `===` e `!==`, convertendo o tipo de forma explícita | 🟡 quando os tipos podem diferir; 🟢 nos demais (exceção aceita: `x == null` para `null` e `undefined`, se for o padrão) |
| **Resultado de busca** | `find`, `Map.get`, `indexOf`, `[0]` sem tratar "não encontrado" | Tratar `undefined`/`-1` | 🟡 |
| **`catch (e)`** | `e.message` assumindo `Error` | `e instanceof Error ? e.message : String(e)` (com `unknown`) | 🟢 |

## 3. Assíncrono

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Promessa solta** (*floating promise*) | Chamada `async` sem `await`, `.then` sem `.catch`, `subscribe` sem tratamento de erro em fluxo que grava | `await` dentro de `try/catch`, `.catch`, tratamento de erro | 🟡 (🔴 se a falha grava estado parcial sem aviso) |
| **`async` sem `await`** | Função `async` que não espera nada | Remover `async`, ou conferir se faltou um `await` | 🟢 |
| **`forEach` com `async`** | `itens.forEach(async x => await ...)` | `for...of` com `await` ou `Promise.all(itens.map(...))`; o `forEach` não espera | 🔴 se o código seguinte depende do término |
| **`await` em laço** | Chamadas independentes feitas uma a uma | `Promise.all`; manter sequencial **de propósito** se a ordem ou o limite de concorrência importam | 🟢 (🟡 em volume) |
| **`toPromise()`** | RxJS 7 deprecou; removido no 8 | `firstValueFrom`/`lastValueFrom` | 🟡 em código novo |
| **Mistura de Promise e Observable** | Converter de um para outro várias vezes no mesmo fluxo | Escolher um modelo por fluxo, conforme o projeto | 🟢 |
| **Corrida de respostas** | Busca digitada ou troca de filtro onde a resposta antiga pode chegar depois | `switchMap` (RxJS) ou `AbortController`/descarte por identificador | 🟡 |
| **Timers** | `setTimeout`/`setInterval` sem limpeza | Guardar e limpar o identificador (ver `memoria-e-gc.md`) | 🟡 |

## 4. Datas, números e texto

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **`new Date('AAAA-MM-DD')`** | Texto só com data é interpretado como **UTC**; no Brasil vira o dia anterior às 21h | Construir com componentes (`new Date(a, m - 1, d)`) ou usar o utilitário/biblioteca do projeto | 🟡 |
| **`new Date(texto)` em formato local** | `'03/12/2026'` interpretado como mês/dia | Biblioteca com formato explícito | 🟡 |
| **Mutação de `Date`** | `data.setDate(...)` em objeto recebido | Copiar antes (`new Date(data)`) | 🟡 |
| **Cálculo de dias com milissegundos** | `(fim - inicio) / 86400000` | Atenção ao horário de verão e ao fuso; usar a biblioteca do projeto | 🟢 |
| **`parseInt` sem base** | `parseInt(valor)` | `parseInt(valor, 10)` ou `Number(valor)` | 🟢 |
| **Ponto flutuante em dinheiro** | Soma de `0.1 + 0.2`, arredondamento com `toFixed` para cálculo | Inteiros em centavos, biblioteca decimal, ou cálculo no backend | 🟡 |
| **Ordenação** | `sort()` sem comparador em números ou textos com acento | Comparador explícito; `localeCompare` | 🟡 |

## 5. Imutabilidade e cópias

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Mutação de parâmetro** | Alterar objeto ou lista recebida | Copiar antes de alterar | 🟡 se quem chamou não espera |
| **`const` por padrão** | `let` nunca reatribuído; `var` | `const`; `let` só se reatribui | 🟢 |
| **Cópia rasa × profunda** | `{ ...obj }` alterando objeto aninhado | Copiar o nível alterado | 🟡 se a alteração vaza |
| **`JSON.parse(JSON.stringify(x))`** | Clonagem que perde `Date`, `undefined`, `Map`, funções | `structuredClone` (se o `target`/navegador suporta) ou cópia explícita | 🟡 se o objeto tem datas |
| **`readonly`** | Campos e coleções que não devem mudar | `readonly`, `ReadonlyArray<T>` | 💡 |
| **`sort`/`reverse` em lista compartilhada** | Ordenam no lugar | Ordenar uma cópia (`[...lista].sort`) | 🟡 se a lista é estado compartilhado |

## 6. Módulos e organização

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Import circular** | A importa B que importa A | Módulo comum | 🟡 |
| **Importar o pacote inteiro** | `import * as _ from 'lodash'`, `import moment` para uma função | Importar só o necessário | 🟢 (🟡 se aumenta muito o *bundle*) |
| **Barris (`index.ts`) gigantes** | Reexportam tudo | Imports diretos ou barris por feature | 💡 |
| **Caminhos relativos profundos** | `../../../../shared` | *Path alias*, se o projeto tiver | 🟢 |
| **`export default` × nomeado** | Fora do padrão do projeto | Seguir o padrão | 🟢 |
| **Código morto** | Função, import ou variável não usados | Remover | 🟢 |

## 7. Supressões e configuração

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **`@ts-ignore` / `@ts-nocheck`** | Silenciar o compilador | Corrigir o tipo; se inevitável, `@ts-expect-error` com motivo | 🟡 |
| **`eslint-disable` / `tslint:disable`** | Sem explicação ou para o arquivo inteiro | Desligar só a regra e a linha, com motivo | 🟢 |
| **Afrouxar o `tsconfig`** | Desligar `strict`, `noImplicitAny`, ligar `skipLibCheck` para o build passar | Corrigir os tipos | 🔴 |
| **Endurecer o `tsconfig` no PR de funcionalidade** | Ligar `strict` num projeto grande | Tarefa própria, gradual | 💡 |
| **Atualizar TypeScript isoladamente** | Versão do compilador alterada sem o framework | Manter versões casadas (ver `angular.md`) | 🟡 |

## 8. Testes

- **Sem `any` para "fazer passar":** *factories* ou *builders* tipados para dados de teste. 🟢
- **Mocks fiéis ao contrato:** `jasmine.createSpyObj<Servico>`, `jest.Mocked<T>`, ou objetos com o tipo real. 🟢
- **Casos de borda:** nulo, vazio, `0`, data na virada do dia, fuso, erro de rede. 🟡 se a regra nova depende deles
- **Assíncrono no teste:** `fakeAsync`/`tick`, `await`, ou `done`; teste que termina antes da promessa resolver passa sem testar nada. 🟡

## 9. O que não apontar

- `any` em código que o diff não tocou, ou em tipagem de biblioteca de terceiros sem tipos.
- `any` em teste quando o objeto é irrelevante para o cenário.
- Retorno sem tipo explícito em função privada curta e óbvia.
- `x == null` como forma idiomática de checar `null` e `undefined`, se o projeto aceita.
- `!` em campos inicializados pelo framework (`@ViewChild`, campos preenchidos no `ngOnInit`) quando é o padrão do projeto.
- `interface` × `type` × `class` para modelos, quando o projeto já tem padrão.
- Recurso que a versão do TypeScript do projeto não suporta.
- Formatação, ponto e vírgula e aspas.

## 10. Calibragem em projeto legado

Bases antigas costumam ter `strict` desligado, centenas de `any` (inclusive `as any`), `==` misturado com `===`, `var`, `toPromise()`, `new Date(texto)` espalhado e lint configurado mas sem *script* que rode.

- Cobre **o código novo**: tipos nos contratos novos (modelo, serviço, `@Input`), `===` e `??` nas condições novas, tratamento de nulo em dado da API.
- **Sem `strict`, o revisor compensa:** nulos e `any` implícitos em código novo merecem atenção maior, porque o compilador não vai avisar.
- **Não peça ligar o `strict`** nem tipar o arquivo inteiro no PR de funcionalidade; sugira tarefa própria e gradual (por pasta, ou com `strictNullChecks` primeiro).
- **Padrão legado de data:** se o diff usa o mesmo `new Date(texto)` que gera erro de fuso, aponte no trecho novo e sugira o utilitário central.
- APIs depreciadas (`toPromise`) já espalhadas: não use como motivo para repetir em código novo.

---

## Perguntas úteis para o PR

- Este valor pode ser nulo ou indefinido em execução? O código trata?
- O tipo diz a verdade sobre o dado, ou foi forçado com `as`, `!` ou `any`?
- `0`, `''` ou `false` são valores válidos aqui? O `||` vai descartá-los?
- Esta data vira o dia anterior em São Paulo?
- E se esta chamada falhar, ou chegar fora de ordem?
- Existe um *union type* ou enum que impediria um valor inválido?
- O `tsconfig` deste projeto protege isto, ou só a revisão protege?

## Como apontar no parecer

```
🟡 [importante] src/app/pedidos/pedido.service.ts:22, 41, 58
Tipagem: os três métodos novos devolvem `Observable<any>` e recebem o filtro como `any`.
Como o projeto não usa `strict`, nada avisará se o contrato da API mudar. Sugestão:
criar `PedidoResumo` e `FiltroPedido` em `models/` (ou reaproveitar `Pedido`, que já
tem a maior parte dos campos, com `Pick`).

🟡 [importante] src/app/agenda/agenda.component.ts:140
Data no fuso errado: `new Date(evento.data)` com texto `'2026-03-12'` é interpretado
como UTC e vira 11/03 às 21h no horário de Brasília. Sugestão: usar o utilitário de
datas do projeto ou montar a data com ano, mês e dia.

🟡 [importante] src/app/carrinho/carrinho.component.ts:77
Valor válido descartado: `item.quantidade || 1` troca a quantidade `0` por `1`.
Sugestão: `item.quantidade ?? 1`.

🟢 [nit] src/app/relatorios/relatorio.service.ts:30
`toPromise()` está depreciado no RxJS 7. Sugestão: `await firstValueFrom(...)`.
```

---

## Referências

- *TypeScript Handbook* e notas de versão oficiais (typescriptlang.org).
- `typescript-eslint`: regras `no-explicit-any`, `no-floating-promises`, `no-non-null-assertion`, `prefer-nullish-coalescing`, `strict-boolean-expressions`.
- Dan Vanderkam, *Effective TypeScript* (2ª ed., 2024).
- RxJS, guia de migração para a versão 7 (`toPromise` → `firstValueFrom`/`lastValueFrom`).
- MDN: `Date` (interpretação de texto de data como UTC), `structuredClone`, `Intl`.
