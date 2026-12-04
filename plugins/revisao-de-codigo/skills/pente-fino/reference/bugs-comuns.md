# Bugs comuns

Lista de verificação de **armadilhas que se repetem** em várias linguagens e frameworks. Serve para a leitura linha a linha: complementa os guias por tecnologia (`angular.md`, `typescript.md`, `csharp-dotnet.md`) com os padrões que quebram em qualquer lugar.

**Regra de ouro:** só aponte quando conseguir descrever o **cenário concreto que quebra**: *com esta entrada, neste estado, nesta ordem, o resultado é este*. "Pode dar problema" não é achado. Quando houver dúvida genuína, formule como pergunta ("o que acontece se a lista vier vazia?") em vez de afirmar.

**Severidade de referência:** 🔴 perda ou corrupção de dados, falha de segurança, quebra de fluxo principal, regra sempre verdadeira ou sempre falsa; 🟡 falha em caso de borda realista; 🟢 risco improvável ou só de estilo.

---

## 0. Como usar

- **Percorra só os grupos que combinam com o diff.** Um ajuste de CSS não precisa da seção de concorrência.
- **Simule com valores:** vazio, um item, N itens, limite, valor negativo, valor repetido, entrada com acento ou aspas. Se o trecho funciona só com o "caminho feliz", pergunte pelo resto.
- **Compare o que mudou com o que ficou:** o bug costuma estar na **interação** entre a linha nova e o código vizinho.
- **Leia o teste e a US:** o teste cobre o caso que quebra? A US pede um comportamento que o código não entrega?
- **Descubra a semântica do framework:** em bases com transação por requisição, `Response` próprio ou camada HTTP própria, o que parece bug pode ser o padrão (e o contrário).
- **Código que já existia** só entra se o diff o agrava.

---

## 1. Valores nulos, vazios e padrão

- **Acesso a membro de valor possivelmente nulo ou indefinido** (`a.b.c`, `NullReferenceException`, `Cannot read properties of undefined`). Conferir `?.`, `*ngIf` e respostas de API opcionais.
- **Lista vazia:** `[0]`, `.first()`, `.First()`, `Math.max(...[])` (`-Infinity`), divisão pelo tamanho, `reduce` sem valor inicial.
- **Resultado de busca sem verificar "não encontrado":** `find`, `FirstOrDefault`, `Map.get`, indexador de dicionário (lança em C#), `First()`/`Single()` (lançam se vazio ou duplicado).
- **Valor padrão que descarta valor válido:** `a || 10` troca `0`, `''` e `false` por `10`; usar `??`.
- **Vazio x ausente x só espaços:** conferir qual caso é válido (`trim`, `string.IsNullOrWhiteSpace`).
- **Campos opcionais tratados como obrigatórios**, e o contrário; valor sentinela (`0`, `-1`, `''`) enviado à API como se fosse dado real.
- **`null` em SQL:** `NULL = NULL` é falso; `NOT IN` com `NULL` na lista não devolve linhas; agregações ignoram `NULL`; comparação com `<> 'x'` exclui `NULL`.
- **Nullable do C# suprimido com `!`** sem motivo.

## 2. Números, limites e contagens

- **Erro por um (*off-by-one*):** `<` x `<=`, índice a partir de 0 ou 1, intervalo aberto ou fechado, `substring`/`slice`.
- **Paginação:** primeira e última página, página vazia, total que não divide pelo tamanho, **ordenação sem critério estável** (páginas repetem ou perdem itens; sempre desempatar por chave).
- **Valores extremos:** zero, negativo, muito grande, estouro de inteiro (`int`), `NaN`, `Infinity`.
- **Divisão por zero:** em C# com inteiros lança; em JavaScript devolve `Infinity` ou `NaN` e segue em silêncio.
- **Ponto flutuante:** `0.1 + 0.2 !== 0.3`; não comparar `double`/`float` por igualdade.
- **Dinheiro:** `decimal` (C#) ou centavos inteiros; nunca `double`/`number` para somar valores.
- **Arredondamento:** `Math.Round` do C# arredonda ao par por padrão (`MidpointRounding`); `toFixed` devolve **texto** e pode arredondar de forma inesperada.
- **Conversão de texto para número:** `parseInt('12abc')` vale 12; `parseInt` sem base; `Number('')` vale 0; `parseFloat('1,5')` vale 1 (a vírgula do pt-BR); `NaN !== NaN`.
- **`+` com texto:** `'1' + 1` vale `'11'`; soma de valores vindos de formulário como texto.
- **Divisão inteira em C#:** `5 / 2` vale 2.

## 3. Comparações, tipos e texto

- **Igualdade frouxa** (`==`/`!=` em JavaScript): `0 == ''`, `null == undefined`. Preferir `===`.
- **Objetos, listas e datas comparados por referência** (`===`, `==`, `Equals` sem sobrescrita): iguais no conteúdo, diferentes na referência.
- **Texto:** diferença de maiúsculas e minúsculas, acentos, espaços, normalização Unicode, cultura (`ToLower` x `StringComparison.OrdinalIgnoreCase`), `localeCompare`.
- **Ordenação padrão** de `sort()` é **lexicográfica** (`[10, 9, 1].sort()` → `[1, 10, 9]`) e **altera o array original**.
- **Enum numérico gravado e depois reordenado** ou com significado alterado; amarrar regra a id sem conferir o enum.
- **Booleano em texto:** `"false"` é verdadeiro; `Boolean('0')` é verdadeiro.
- **`typeof null`** vale `'object'`; `instanceof` entre contextos diferentes.
- **Mágicos e literais:** `programaId === 4` sem nome; mesmo literal repetido com valores levemente diferentes.

## 4. Datas e horas

- **Fuso horário:** local x UTC; servidor e navegador em fusos diferentes; horário de verão (em países e servidores que o adotam); `DateTime.Now` x `UtcNow`; `DateTimeKind` ignorado.
- **JavaScript:** `new Date('2024-01-05')` é interpretado em **UTC** e pode virar o **dia anterior** no horário local; `new Date('2024-01-05T00:00')` é local. **Mês começa em 0.** `getYear()` está obsoleto.
- **Bibliotecas mutáveis:** `moment().add(1, 'day')` **altera** o objeto original; clonar antes.
- **Virada de dia, mês e ano;** mês com 28 a 31 dias; ano bissexto; início da semana (domingo ou segunda).
- **Data sem hora** comparada com data e hora; `23:59:59` x `00:00` do dia seguinte; **fim de intervalo inclusivo ou exclusivo**.
- **Duração** que ignora mudança de fuso; diferença em dias calculada por milissegundos.
- **Formato de texto** (`dd/MM` x `MM/dd`) ao converter ou enviar para a API; preferir ISO 8601.
- **Serialização:** data enviada como texto local e lida como UTC (e o inverso).
- **Teste** que depende do relógio do dia.

## 5. Estado, ordem e concorrência

- **Condição de corrida:** duas operações que dependem da ordem (**resposta antiga chega depois da nova** em busca e filtro).
- **Verificar e depois usar (TOCTOU):** checar uma condição e agir depois, sem garantia de que ela ainda vale: "existe?" e depois cria, "está livre?" e depois reserva, `File.Exists` e depois abre, "tem no cache?" e depois lê. Saída: operação atômica (restrição única, `UPDATE ... WHERE` com a condição e checagem de linhas afetadas, `TryAdd`/`GetOrAdd`, abrir e tratar a falha). No banco, ver `banco-de-dados.md`. 🟡; 🔴 em reserva, saldo, vaga ou permissão.
- **Atualização sem efeito:** gravar, emitir evento ou `next()` mesmo quando o valor não mudou. Efeitos: data de alteração e auditoria falsas, mensagem publicada à toa, *loop* de detecção de mudança ou de `valueChanges`, requisição repetida. Saída: comparar antes de gravar ou emitir (`distinctUntilChanged`, `emitEvent: false`, checar se houve mudança). 🟢; 🟡 se dispara integração, notificação ou *loop*.
- **Atualização perdida:** dois usuários editando o mesmo registro sem controle de versão.
- **Estado compartilhado mutável** entre requisições, componentes ou testes (`static`, singleton, serviço com campos por requisição).
- **Estado que se mistura entre chamadas:** filtro adicionado ao serviço e a chamada disparada só depois de outro trabalho assíncrono.
- **Inicialização preguiçosa** sem proteção em ambiente concorrente.
- **Evento que dispara antes do estado atualizar** (`click` antes de o modelo mudar; `ngModelChange`).
- **Duplo envio:** botão clicado duas vezes cria dois registros; falta desabilitar, `exhaustMap` ou chave de idempotência.
- **Efeito colateral dentro de leitura:** `GET` que altera dados; *getter* que modifica estado.
- **Fechamento (*closure*) em laço:** `var` em laço com `setTimeout`/callback captura a última iteração.
- **Assíncrono esquecido:** `forEach(async ...)` não espera; `await` ausente; `Promise.all` falha ao primeiro erro; promessa sem `catch`; `async void` (C#); `.Result`/`.Wait()` com risco de *deadlock*.
- **`DbContext` ou objeto não *thread-safe*** usado em tarefas paralelas; serviço `Singleton` que captura `Scoped`.
- **Gravação não confirmada:** em frameworks com transação por requisição, retorno diferente do padrão pode descartar o *commit* sem erro.

## 6. Coleções e laços

- **Alterar a lista enquanto itera** (`splice`, `Remove` em `foreach`, `delete`); índice errado depois de remover.
- **Referência x cópia:** `slice`/*spread*/`Object.assign`/`ToList()` são rasos; os objetos internos continuam compartilhados.
- **`JSON.parse(JSON.stringify(x))` como cópia profunda:** transforma `Date` em texto, descarta `undefined`, funções, `Map`/`Set` e referências circulares (lançam). Preferir `structuredClone` ou cópia explícita.
- **`sort`/`reverse` alteram o original;** ordenação instável em ambientes antigos; ordenar texto onde se esperava número.
- **`indexOf` devolve `-1`**, que é *truthy*; `includes` x `indexOf` com `NaN`.
- **`for...in` em arrays** (percorre chaves, inclusive herdadas); `for...of` em objeto simples (não é iterável).
- **`Map` e conjunto** com chaves por referência; **chave duplicada** ao montar dicionário (`ToDictionary` lança; objeto sobrescreve em silêncio).
- **LINQ com execução adiada:** consulta enumerada várias vezes, variável capturada que muda, `Distinct` por referência.
- **Laço infinito** por condição de saída que nunca muda; recursão sem caso base.
- **`reduce` sem valor inicial** em lista vazia.

## 7. Fluxo de controle e lógica

- **Função referenciada sem ser chamada é sempre verdadeira:** `if (servico.ehAdministrador && ...)` testa a existência do método, e não o resultado (faltam os parênteses). A condição **libera tudo**. 🔴 em regra de acesso.
- **Precedência de `&&` e `||`** sem parênteses; negação dupla; condição invertida; `if (a = b)` (atribuição).
- **`switch` sem `default`** ou com *fall-through* acidental; `case` que repete valor.
- **Ordem de `else if`:** a condição mais geral antes da mais específica torna a outra inalcançável.
- **Curto-circuito com efeito colateral:** `a() && b()` não chama `b` quando `a` é falso.
- **Retorno antecipado** que pula a limpeza de recursos; **`finally` que sobrescreve** o retorno ou a exceção original.
- **Função de seta com chaves sem `return`** devolve `undefined`.
- **`break`/`continue`** no laço errado (aninhados); código inalcançável.
- **Regra repetida com variações:** a mesma decisão em dois lugares com condições levemente diferentes.

## 8. Recursos e limpeza

- **Conexões, arquivos, *streams*, ouvintes, assinaturas, temporizadores e observers** não liberados.
- **Liberação só no caminho feliz,** sem `finally`/`using`.
- **Referências guardadas** que impedem a coleta de memória; `URL.createObjectURL` sem `revokeObjectURL`.
- **Plugin de DOM** (calendário, gráfico) sem `destroy` ao sair da tela.
- Aprofundamento: `memoria-e-gc.md`.

## 9. Entrada e saída de dados

- **Entrada não validada** (tamanho, formato, caracteres especiais, valores fora da lista, arquivo de tipo ou tamanho inesperado).
- **Cultura e separadores:** `1,5` x `1.5`; formatação de moeda; CSV com `;` ou `,`; `toLocaleString` com o *locale* errado.
- **Codificação de caracteres** (acentos, emojis) e quebras de linha diferentes por sistema; **caminhos** (barra e barra invertida, maiúsculas).
- **Serialização:** campo renomeado ou removido que quebra quem consome; `camelCase` x `PascalCase`; nulos omitidos ou enviados; enum como número ou texto; tipos diferentes entre cliente e servidor; data em formato diferente.
- **JSON, SQL ou cabeçalho montado à mão** com texto livre sem escape (aspas, barra invertida, `%`, `'`): usar `JSON.stringify`/parâmetros.
- **Query string:** valor sem `encodeURIComponent`; `+` virando espaço; URL que já tem `?` recebendo outro.
- **Paginação, filtro e ordenação** no formato errado do endpoint (cabeçalho x query string; operador inexistente).
- **Arquivos e downloads:** `Content-Type`, nome com acento, *blob* não liberado, arquivo grande lido inteiro.

## 10. Contratos e integração

- **Resposta de erro tratada como sucesso** (camada que devolve o erro como valor): o consumidor precisa checar.
- **Código de status mal interpretado:** 400 que manda a mensagem para a fila de erros sem repetição, quando a falha era transitória.
- **Mudança de contrato** (campo, tipo, obrigatoriedade, nome de evento) que quebra consumidores; ordem de publicação ignorada (front antes do backend).
- **Id de enum que muda de significado** entre versões.
- **Chamada sem tempo limite** ou com repetição de operação não idempotente.
- **Chave nova de configuração** esquecida em algum ambiente.
- **Dependência de comportamento não documentado** do framework-base ou de terceiro.

## 11. Interface e experiência

- **Estado de carregamento que nunca termina** após erro; botão que continua habilitado durante o envio.
- **Formulário habilitado ou desabilitado** de forma incoerente com as regras; campos `required` escondidos; botão liberado cedo demais.
- **Lista vazia sem mensagem;** erro sem feedback; **texto longo** que quebra o layout.
- **Valores iniciais** diferentes entre criação e edição; **limpeza de campos** ao trocar uma opção, apagando o que o usuário já preencheu.
- **Valor sentinela de lista** (`0`, `-1`) tratado como seleção válida, ou o contrário.
- **Navegação:** botão voltar, recarregar e *deep link* perdem o estado; modal reaproveitado com dados da abertura anterior.
- **Eventos de alta frequência** (digitação, rolagem) sem `debounce`.
- **Idioma:** texto fixo; chave de tradução ausente em um dos idiomas.

## 12. Armadilhas por framework

### Angular
- `ExpressionChangedAfterItHasBeenChecked`, `ViewChild` indefinido antes da view, `ngOnChanges` ignorado, `OnPush` com objeto mutado, `async` pipe repetido, `subscribe` sem cancelamento, `setTimeout` para "forçar" a detecção. Ver `angular.md`.

### EF Core / SQL
- **Rastreamento obsoleto:** entidade lida e alterada em outro contexto; `AsNoTracking` seguido de `Update`.
- **`Contains` com lista vazia** (`IN ()`); avaliação no cliente; `DateTime` com `Kind` diferente do banco.
- **`BETWEEN` com datas e hora:** o fim do dia não entra; usar `< dia seguinte`.
- **`LIKE` com `%` e `_` vindos do usuário** (curingas); *collation* que muda o resultado.
- **Conversão implícita** que ignora índice; `ORDER BY` sem desempate (paginação instável).
- Ver `csharp-dotnet.md` e `desempenho.md`.

### ASP.NET Core
- Associação de modelo (*model binding*) que deixa campo nulo em silêncio; `[FromBody]` com maiúsculas e minúsculas diferentes; serviço com tempo de vida errado; ação que devolve o objeto fora do padrão da base (transação não confirma).

## 13. Testes que enganam

- **Teste que sempre passa:** sem asserção, *mock* que devolve exatamente o esperado, `Verify` da chamada errada.
- **`fit`/`fdescribe`/`xit`/`Skip` esquecidos:** parte da suíte deixa de rodar.
- **Dependência da ordem** entre testes ou de dados deixados por outro teste; estado compartilhado (storage, singleton).
- **Dependência do relógio, do fuso, de aleatoriedade ou de dados externos** sem isolamento.
- **Teste de implementação** (verifica chamadas internas) em vez do comportamento.
- **Caso de borda ausente:** nulo, vazio, limite, erro, concorrência.
- **Chamada direta do método** que não cobre o template, a rota ou a integração.
- ***Snapshot* atualizado sem leitura:** o teste aprova a regressão.
- **Teste que espera o `setTimeout` real** em vez de `fakeAsync`/relógio falso.

---

## Perguntas rápidas para cada trecho

- Que entrada faz isto quebrar? (vazia, nula, enorme, repetida, com acento ou aspas)
- Que ordem de eventos faz isto quebrar? E se duas pessoas (ou dois cliques) fizerem isto ao mesmo tempo?
- O que acontece na primeira e na última iteração? E com a lista vazia?
- Que fuso, cultura ou formato isto assume?
- Esta condição pode ser sempre verdadeira ou sempre falsa?
- O que acontece se a chamada falhar, demorar ou devolver 400?
- O teste falharia se este trecho estivesse errado?

## Como apontar no parecer

```
🔴 [bloqueante] src/app/seguranca/acesso.guard.ts:86, 88, 90
Condição sempre verdadeira: `perfilService.ehFinanceiro` é um método usado sem parênteses,
então o `if` testa a existência da função, e não o perfil do usuário. A rota abre para
qualquer perfil. Sugestão: chamar `ehFinanceiro()` nas três linhas e cobrir com teste de
um perfil diferente. (E lembrar que o guard é só conveniência: a regra precisa existir
no backend.)

🟡 [importante] src/app/agenda/agenda.component.ts:120
Dia anterior em alguns fusos: `new Date('2024-01-05')` é interpretado em UTC e, no horário
de Brasília, vira 04/01 à noite. O compromisso aparece um dia antes. Sugestão: montar a data
com `new Date(ano, mes - 1, dia)` ou usar a biblioteca de datas do projeto com o fuso
explícito.

🟡 [importante] src/app/cliente/cliente-lista.component.ts:64
Cópia que perde dados: `JSON.parse(JSON.stringify(filtro))` transforma `dataInicio` em
texto e descarta campos `undefined`. Depois da cópia, a comparação por data nunca é
verdadeira. Sugestão: `structuredClone(filtro)` (se a versão permitir) ou copiar os campos
explicitamente.

🟡 [importante] src/Servicos/RelatorioService.cs:88
Paginação instável: a consulta ordena por `DataCriacao`, que se repete. Entre uma página e
outra, itens aparecem duas vezes ou somem. Sugestão: desempatar com a chave
(`OrderBy(x => x.DataCriacao).ThenBy(x => x.Id)`).
```
