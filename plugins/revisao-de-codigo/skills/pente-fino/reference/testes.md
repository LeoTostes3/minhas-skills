# Testes

Guia para revisar **os testes do PR**: se existem onde deveriam, se testam a regra certa e se continuarão confiáveis. Teste ruim é pior que nenhum: dá falsa segurança, quebra sem motivo e trava refatorações. Baseia-se em *Unit Testing: Principles, Practices, and Patterns* (Vladimir Khorikov), *xUnit Test Patterns* (Gerard Meszaros), *Test-Driven Development* (Kent Beck) e na documentação de testes do Angular e do .NET.

**Regra de ouro:** cobre **a regra nova ou alterada pela US**, não um percentual. A pergunta central é: **se eu introduzir um bug nesta regra, algum teste falha?** Siga as ferramentas e o estilo do projeto (framework, biblioteca de *mocks* e de asserções, convenção de nomes). Aponte apenas o que o diff introduz ou deixa sem cobertura.

Temas vizinhos: código de produção difícil de testar indica acoplamento (`arquitetura.md`); testes de caminho de erro em `tratamento-de-erros.md`; tipagem em testes em `typescript.md`.

### Resumo de severidade

| Severidade | Quando |
|---|---|
| 🔴 bloqueante | Correção de bug sem teste que reproduza o bug, **quando o projeto tem testes na área**; teste que sempre passa (sem asserção, asserção sobre o *mock*, `async` não aguardado) cobrindo regra crítica; teste desligado (`xit`, `Skip`, `fit`/`fdescribe` que silencia o resto) entrando no PR; teste alterado para "passar" mudando a expectativa sem justificativa na US |
| 🟡 importante | Regra nova de negócio sem teste em área que tem cobertura; só o caminho feliz testado; teste dependente de data/hora atual, ordem ou fuso; asserção fraca (`toBeTruthy`, `NotNull`) onde o valor importa; *mock* excessivo que testa a implementação; teste que acessa recurso externo real |
| 🟢 nit | Nome que não descreve o cenário; AAA misturado; dado de teste repetido; asserção duplicada; *magic numbers* no teste |
| 💡 sugestão | `[Theory]`/`it.each` para casos tabelados; *builder*/*factory* de dados; teste de integração ou de contrato; teste de propriedade |

---

## 0. Antes de apontar: descubra a estratégia de testes do projeto

| O que descobrir | Onde olhar | Por que muda o parecer |
|---|---|---|
| **Ferramentas** | Front: Karma/Jasmine, Jest, Vitest, Cypress/Playwright; back: xUnit, NUnit, MSTest; *mocks*: Moq, NSubstitute, AutoMocker, `jasmine.createSpyObj`; dados: Bogus, AutoFixture; asserções: FluentAssertions, `Assert` | Peça na ferramenta do projeto; não peça FluentAssertions onde o padrão é `Assert` |
| **Onde há cobertura** | Pastas de teste, `*.spec.ts`, projetos `*.Tests`; quais serviços e telas têm teste | Regra nova em área coberta sem teste é 🟡; em área sem nenhum teste, 💡 (calibragem) |
| **Regra escrita** | `AGENTS.md`, `CONTRIBUTING`, definição de pronto, *quality gate* (cobertura mínima) | Regra escrita sobe a severidade |
| **Como roda** | *Script* de teste, CI que executa (ou não), modo *headless* | Se a CI não roda testes, quebra passa despercebida: o revisor confere se o autor rodou |
| **Tipos de teste** | Unidade, integração (banco em memória, *WebApplicationFactory*, *Testcontainers*), e2e | Define onde cada regra deveria ser testada |
| **Convenções** | Nome do teste (`Metodo_Cenario_Resultado`, `deve ... quando ...`), AAA, uma classe de teste por classe | Siga o padrão do vizinho |
| **Relógio e aleatoriedade** | Abstração de tempo (`IDateTimeProvider`, `TimeProvider`, `jasmine.clock`), *seed* fixo | Sem abstração, teste com `DateTime.Now` é frágil por natureza |

---

## 1. Existência e alvo

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Regra nova sem teste** | Cálculo, validação, transição de status, filtro, permissão adicionados sem teste correspondente | Teste de unidade da regra | 🟡 em área com cobertura; 💡 em área sem |
| **Correção de bug sem teste** | PR de *bugfix* que não reproduz o bug num teste | Teste que falha sem a correção e passa com ela | 🔴 em área coberta; 🟡 nas demais |
| **Só o caminho feliz** | Nenhum teste de erro, vazio, nulo, limite | Casos de borda e de falha da regra nova | 🟡 |
| **Teste no nível errado** | Regra de negócio testada só via componente com DOM inteiro; ou integração crítica (SQL, contrato) testada só com *mock* | Unidade para regra; integração para o que o *mock* não prova | 💡 |
| **Teste de *boilerplate*** | `should create` como único teste de componente com regra | Testar o comportamento da tela | 🟢 |
| **Cobertura como meta** | Teste que executa linhas sem verificar nada, só para subir o percentual | Asserções sobre o resultado | 🟡 |

## 2. Asserções: o teste prova alguma coisa?

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Sem asserção** | `it` ou `[Fact]` que só chama o método | Verificar resultado, estado ou interação relevante | 🔴 se é o teste da regra crítica; 🟡 nos demais |
| **Asserção fraca** | `toBeTruthy()`, `toBeDefined()`, `NotNull`, `Should().NotBeNull()` onde o valor exato importa | `toEqual(valorEsperado)`, `Should().Be(...)`, `BeEquivalentTo` | 🟡 |
| **Asserção sobre o *mock*** | Configura o *mock* para devolver X e verifica que o resultado é X, sem lógica no meio | Verificar a transformação ou a decisão do código | 🔴 se é a única prova da regra |
| **Exceção mal verificada** | `try { ... } catch { }` no teste; `ThrowsAsync` sem verificar o tipo ou a mensagem relevante | `Should().ThrowAsync<TipoEsperado>()`, `expect(() => ...).toThrowError(...)` | 🟡 |
| **Excesso de `Verify`** | Verifica cada chamada interna, na ordem | Verificar só interações que são o **efeito** esperado (gravou, enviou, publicou) | 🟢 (🟡 se trava refatoração) |
| **Muitas asserções sem relação** | Um teste verificando vários comportamentos | Um comportamento por teste (várias asserções sobre o mesmo resultado são normais) | 🟢 |

## 3. Confiabilidade (testes frágeis e intermitentes)

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Data e hora atuais** | `DateTime.Now`, `DateTime.Today`, `new Date()` no teste **e** no código testado | Abstração de tempo (`TimeProvider`, provedor injetado), `jasmine.clock().mockDate`, datas fixas | 🟡 (falha em virada de dia, mês, fuso ou horário de verão) |
| **Espera real** | `Thread.Sleep`, `Task.Delay`, `setTimeout` com tempo fixo | `fakeAsync`/`tick`, `jasmine.clock`, sincronização explícita | 🟡 |
| **Ordem entre testes** | Estado estático compartilhado, teste que depende de outro ter rodado | Montar o estado em cada teste | 🟡 |
| **Recurso externo real** | Banco, API, fila, arquivo de rede chamados no teste de unidade | *Mock*/*fake*, ou mover para suíte de integração isolada | 🟡 |
| **Aleatoriedade** | Dado gerado (Bogus, Faker) que pode cair num caso que muda o resultado | Fixar os campos que importam para a regra, ou *seed* | 🟢 (🟡 se já falhou de forma intermitente) |
| **Fuso e cultura** | Formatação de data, número ou moeda dependendo da máquina | Fixar cultura e fuso no teste | 🟢 |
| **`async` não aguardado** | Teste que termina antes da promessa ou do *observable* | `await`, `fakeAsync` + `flush`, `done` | 🔴 se o teste sempre passa por isso |
| **Foco e pulo esquecidos** | `fit`, `fdescribe` (silenciam o resto da suíte), `xit`, `xdescribe`, `Skip =` | Remover; se pular é necessário, com motivo e item de trabalho | 🔴 para `fit`/`fdescribe`; 🟡 para os demais |

## 4. *Mocks* e isolamento

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Mock de tudo** | Até classes de valor e utilitários puros simulados | Simular só dependências de fronteira (repositório, HTTP, fila, relógio) | 🟡 se o teste só confirma a implementação |
| **Mock que diverge do real** | *Mock* devolvendo formato que a API real não devolve | Dados que reflitam o contrato; *factories* tipadas | 🟡 |
| **Simular o próprio alvo** | `spyOn(componente, 'metodoTestado')` e depois verificar a chamada | Executar o método real | 🔴 se é a prova da regra |
| ***Setup* gigante** | *Arrange* de dezenas de linhas | *Builder*/*factory* de dados; ou sinal de que a classe tem dependências demais | 🟢 (💡 refatorar a classe) |
| **`NO_ERRORS_SCHEMA` / *shallow*** | Uso que esconde erro de template do próprio componente | Declarar ou simular os filhos relevantes | 🟢 |

## 5. Legibilidade e manutenção

- **Nome descreve cenário e resultado:** `CalcularMulta_QuandoAtrasoMaiorQueTrintaDias_AplicaTeto`, `deve desabilitar o botão quando o formulário for inválido`. 🟢
- **AAA visível:** *Arrange*, *Act*, *Assert* separados; um único *Act*. 🟢
- **Sem lógica no teste:** `if`, `for`, cálculo que replica a regra de produção (o teste passa a ter o mesmo bug). 🟡 se replica a regra
- **Casos tabelados:** `[Theory]` + `[InlineData]`, `it.each`, laço sobre tabela de casos com nome claro. 💡
- **Dados com significado:** valores que mostram por que o caso é especial (`diasDeAtraso = 31`), não aleatórios sem nome. 🟢
- **Teste alterado junto com a regra:** expectativa mudou? Precisa estar coerente com a US, não só "ajustada para passar". 🔴 se não há justificativa

## 6. Notas por stack

**Angular (Karma/Jasmine, Jest)**
- `TestBed` com o mínimo necessário; serviços simulados com `jasmine.createSpyObj<Servico>` tipado.
- HTTP: `HttpClientTestingModule` + `HttpTestingController`, verificando URL, método, cabeçalhos (filtros e paginação) e `verify()` no fim.
- Tempo: `fakeAsync`/`tick`/`flush` para *debounce*, *timers* e atualização automática.
- Componentes: testar o que o usuário vê e faz (texto, botão desabilitado, evento emitido), não campos privados.
- Assinaturas: testar que `ngOnDestroy` encerra o que a tela abriu, quando é regra do componente.

**C# / .NET (xUnit, NUnit)**
- `[Fact]` para um caso, `[Theory]` com `[InlineData]`/`[MemberData]` para tabela.
- *Mocks* com a biblioteca do projeto (Moq, NSubstitute, AutoMocker); `Verify` só para efeitos.
- Asserções com a biblioteca do projeto (FluentAssertions ou `Assert`); não misture no mesmo projeto sem motivo.
- `async Task` nos testes assíncronos (nunca `async void`).
- Integração: `WebApplicationFactory`, banco em memória ou *Testcontainers*, conforme o projeto; banco em memória do EF **não** reproduz SQL cru, *procedures* nem restrições reais.

## 7. O que não apontar

- Falta de teste em código sem lógica (DTO, mapeamento trivial, configuração, *getters*).
- Falta de teste em tela sem nenhum teste, num projeto sem cobertura nessa área (sugira, não cobre).
- Estilo de nome de teste diferente da sua preferência, se segue o vizinho.
- Uso de `Assert` em vez de FluentAssertions (ou o contrário) quando é o padrão do projeto.
- Percentual de cobertura, sem um cenário concreto descoberto.
- Testes legados frágeis que o diff não tocou.

## 8. Calibragem em projeto legado

Bases antigas costumam ter cobertura concentrada em poucas áreas, telas sem nenhum teste além do `should create`, centenas de usos de `DateTime.Now` em testes, asserções por `toBeTruthy` e CI que não executa testes.

- **Área com testes:** regra nova sem teste é 🟡; correção de bug sem teste é 🔴.
- **Área sem testes:** 💡 sugerindo o primeiro teste da regra nova, com o caminho mais barato (utilitário puro, serviço com *mocks*).
- **CI sem testes:** peça, no parecer, a evidência de que o autor rodou a suíte localmente (e o build que compila o que a CI não compila).
- **Padrão frágil copiado** (`DateTime.Now` no teste novo): aponte no teste novo; não peça corrigir os antigos.

---

## Perguntas úteis para o PR

- Se eu introduzir um bug nesta regra, algum teste falha?
- O teste da correção falharia sem a correção?
- O que acontece com entrada vazia, nula, no limite, ou quando a dependência falha? Há teste?
- Este teste passa amanhã, no fim do mês, em outro fuso?
- O teste verifica o resultado, ou só que o *mock* devolveu o que foi configurado?
- Por que esta expectativa mudou? A US pede isso?

## Como apontar no parecer

```
🔴 [bloqueante] tests/Servicos/ServicoFaturaTests.cs (ausente)
Correção sem teste: o PR corrige o cálculo da multa para atrasos acima de 30 dias, mas
nenhum teste reproduz o caso. A classe já tem testes para o cálculo. Sugestão:
`[Theory]` com 30, 31 e 60 dias, verificando o teto da multa.

🟡 [importante] src/app/agenda/agenda.component.spec.ts:88-104
Teste dependente da data atual: o cenário usa `new Date()` e o componente calcula
"amanhã"; no último dia do mês ou em outro fuso, o resultado muda. Sugestão:
`jasmine.clock().mockDate(new Date(2026, 2, 31))` e expectativa fixa.

🟡 [importante] tests/Servicos/ServicoPedidoTests.cs:142
Asserção sobre o mock: o teste configura o repositório para devolver 3 pedidos e
verifica que o resultado tem 3 itens, sem passar pelo filtro de status que é a regra
nova. Sugestão: devolver pedidos com status variados e verificar que só os ativos
chegam ao resultado.

🔴 [bloqueante] src/app/pedidos/pedido-lista.component.spec.ts:12
`fdescribe` esquecido: com ele, a suíte executa só este arquivo e todos os outros
testes deixam de rodar. Remover antes do merge.
```

---

## Referências

- Vladimir Khorikov, *Unit Testing: Principles, Practices, and Patterns* (2020): valor de um teste, *mocks* só na fronteira.
- Gerard Meszaros, *xUnit Test Patterns* (2007): *test smells*, dublês de teste.
- Kent Beck, *Test-Driven Development: By Example* (2002).
- Angular: guia oficial de testes (`TestBed`, `HttpTestingController`, `fakeAsync`).
- Microsoft: boas práticas de testes de unidade no .NET; `TimeProvider` (.NET 8) para tempo testável.
