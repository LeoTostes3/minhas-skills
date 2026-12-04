# Nomenclatura

Guia para revisar **nomes** de variáveis, métodos, classes, arquivos, rotas, estilos e objetos de banco no código novo. Nome bom dispensa comentário; nome ruim obriga cada leitor a reconstruir a intenção e, quando **engana**, produz bug. Baseia-se em *Clean Code* (Robert C. Martin, cap. 2), *Domain-Driven Design* (Eric Evans: linguagem ubíqua), nas *Framework Design Guidelines* da Microsoft e no *Angular Style Guide*.

**Regra de ouro:** **a convenção do projeto manda**, mesmo quando difere do padrão da linguagem. Antes de apontar, confira `AGENTS.md`, `.editorconfig`, analisadores, lint e, principalmente, **o código vizinho**. Se a ferramenta valida, deixe para ela. Aponte apenas nomes que o diff **cria ou altera**.

### Resumo de severidade

| Severidade | Quando |
|---|---|
| 🔴 bloqueante | Nome que **contrato externo** expõe de forma errada e difícil de mudar depois (rota pública, campo de API consumido por outro sistema, coluna, chave de configuração) **e** que contradiz o domínio a ponto de induzir erro; raro, combine com o guia do tema |
| 🟡 importante | Nome que **engana** (diz uma coisa, faz outra); booleano com sentido invertido; mesmo conceito com dois nomes no mesmo fluxo; termo que contradiz a US ou o negócio; nome de contrato público novo (DTO, rota, evento) fora do padrão do projeto |
| 🟢 nit | Nome vago, genérico ou abreviado; verbo inconsistente com o vizinho; arquivo ou classe fora do formato do projeto; idioma misturado no mesmo conceito |
| 💡 sugestão | Alternativa mais expressiva quando o nome atual não está errado |

---

## 0. Antes de apontar: descubra a convenção do projeto

| O que descobrir | Onde olhar | Por que muda o parecer |
|---|---|---|
| Regras escritas | `AGENTS.md`, `CONTRIBUTING`, guia de estilo, ADRs | Regra escrita é referência; sem ela, compare com o vizinho |
| Ferramentas | `.editorconfig` (regras `dotnet_naming_*`), ESLint (`@typescript-eslint/naming-convention`, `@angular-eslint/component-selector`), Sonar | O que a ferramenta valida **não se aponta** à mão |
| Idioma | Domínio em português e termos técnicos em inglês? Tudo em inglês? | Define se `obterReserva` ou `getReserva` é o esperado; aponte só a mistura **no mesmo conceito** |
| Papel por prefixo ou sufixo | `PedidoService` / `ServicePedido`, `PedidoRepository` / `RepositoryPedido`, `IPedidoService` | Frameworks internos às vezes impõem **prefixo**; siga o que existe |
| Verbos de acesso a dados | `Get`, `Obter`, `Buscar`, `Listar`, `Carregar` | Muitos projetos alternam; cobre consistência **dentro do arquivo ou do recurso**, não do projeto inteiro |
| Sufixo `Async` (C#) | Métodos `Task` vizinhos têm `Async`? | Em bases que não usam o sufixo de forma consistente, não cobre; cobre em projeto que adota |
| `$` em observables (Angular) | Propriedades `Observable`/`Subject` vizinhas | Só cobre se o projeto usa |
| Formato de arquivos | kebab-case, PascalCase, sufixos `.component`, `.service`, `.util` | Exceções legadas (camelCase) não justificam novas |
| Glossário do domínio | US, documentação de negócio, nomes das entidades e tabelas | O nome no código deve ser o termo que o negócio usa |
| Contratos externos | DTOs, rotas, nomes de eventos e filas, colunas, chaves de configuração | Renomear depois quebra consumidores: aqui o nome merece mais cuidado |

---

## 1. Princípios gerais

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Revela a intenção** | Nome que exige ler o corpo para entender | Nome que responde "o que é" ou "o que faz" | 🟢 |
| **Não engana** | `getUsuario` que grava; `lista` que é um mapa; `isValido` que devolve texto; `total` que é a média | Renomear para o que realmente é, ou separar comportamentos | 🟡 |
| **Nome genérico** | `data`, `dados`, `info`, `obj`, `item`, `valor`, `aux`, `tmp`, `x`, `retorno` em escopo maior que poucas linhas; classes `Manager`, `Helper`, `Utils`, `Processor` sem contexto | Nome pelo conteúdo (`reservasDoDia`, `filtroDeSala`) | 🟢 |
| **Abreviação obscura** | `qtd`, `vl`, `nr`, `dt`, `cod`, `usr`, `lst`, siglas internas | Nome completo; siglas só se forem do domínio e conhecidas (`CPF`, `CNPJ`, `URL`, `ID`) | 🟢 |
| **Distinção sem diferença** | `dados` e `informacoes`, `pedido` e `pedido2`, `ProdutoInfo` e `ProdutoData` | Nomes que dizem a diferença (`pedidoOriginal`, `pedidoAtualizado`) | 🟢 |
| **Um termo por conceito** | O mesmo conceito chamado de `Cliente`, `Usuario` e `Pessoa` no mesmo fluxo | Usar o termo do domínio de forma consistente | 🟡 se confunde regra; senão 🟢 |
| **Mesmo termo, conceitos diferentes** | `status` para status do pedido e do pagamento no mesmo método | Qualificar (`statusPedido`, `statusPagamento`) | 🟡 |
| **Vocabulário do negócio** | Nome técnico ou inventado onde a US usa outro termo | Usar o termo da US (linguagem ubíqua) | 🟢 (🟡 em contrato público) |
| **Tamanho proporcional ao escopo** | `i` num laço de três linhas está ok; campo de classe chamado `r` não | Quanto maior o escopo, mais completo o nome | 🟢 |
| **Ruído no nome** | Tipo repetido no nome (`listaDeReservasArray`, `strNome`, notação húngara) | Remover o tipo; o compilador já sabe | 🟢 |
| **Idioma misturado** | `getReservaAtiva`, `salvarOrder` no mesmo conceito, fora do padrão do projeto | Seguir o idioma do projeto para o domínio | 🟢 |
| **Erros de grafia** | `Recurrencia`, `adress`, `cancelamento` x `cancelameto` | Corrigir enquanto não virou contrato | 🟢 (🟡 se já é contrato ou chave de configuração e vai se espalhar) |

## 2. Métodos e funções

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Verbo + objeto** | `reserva()`, `dadosSala()` como método que executa ação | `cancelarReserva`, `buscarSalas` | 🟢 |
| **Consulta × comando** | `obter`/`get`/`verificar`/`is` que altera estado, grava, envia | Separar consulta de comando, ou nome que mostre o efeito | 🟡 |
| **Nome promete menos do que faz** | `validar` que também salva; `carregar` que também navega | Renomear ou dividir | 🟡 |
| **Nome promete mais do que faz** | `validarReserva` que só checa se não é nula | Nome preciso (`garantirReservaInformada`) ou completar | 🟢 |
| **Nome com "E"** | `validarESalvar`, `ObterEAtualizar` | Indício de duas responsabilidades (ver `clean-code.md`) | 💡 |
| **Verbo consistente** | No mesmo recurso: `buscarX`, `obterY`, `carregarZ` para a mesma operação | Escolher o verbo do arquivo ou do recurso | 🟢 |
| **Verbos com significado** | Diferença entre `obter` (um, ou erro), `buscar`/`find` (um ou nenhum), `listar` (vários), `contar`, `existe` | Usar o verbo que corresponde ao retorno | 🟢 |
| **Assíncrono (C#)** | Método `Task` novo sem `Async` em projeto que usa o sufixo; ou `Async` em método síncrono | Seguir o padrão do projeto | 🟢 |
| **Manipuladores de evento** | `click()`, `handle()`, `onChange2()` | Nome pelo que acontece (`aoSelecionarSala`, `onSalaSelecionada`) no padrão do projeto | 🟢 |
| **Fábrica e conversão** | `converter(x)` genérico | `paraDto`, `DeEntidade`, `criarPedidoPadrao` | 🟢 |

## 3. Booleanos

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Forma de afirmação** | `flag`, `controle`, `status` (booleano), `check`, `FlagIntegracao` | Pergunta ou adjetivo: `estaAtivo`, `podeCancelar`, `possuiPendencia`, `integrado`; em inglês `isActive`, `canCancel`, `hasItems` | 🟢 |
| **Negação no nome** | `naoEhValido`, `isNotEmpty`, `desabilitarBotao = false` | Forma positiva (`ehValido`, `habilitado`); evita `!naoEh…` | 🟢; 🟡 se gera dupla negação em condição de regra |
| **Sentido invertido** | `ativo` que fica `true` quando o item está inativo; `exibirModal` que esconde | Corrigir o nome ou a lógica | 🟡 (verifique se não é bug, ver `bugs-comuns.md`) |
| **Adjetivo do domínio** | `Ativo`, `Liberada`, `Cancelado` em português | Aceitável sem prefixo `is`; não cobrar prefixo se o projeto usa adjetivos | — |
| **Estado de tela** | `loading`, `carregando`, `exibir…` | Aceitável; consistência com o vizinho | — |

## 4. Classes, interfaces, tipos e arquivos

| Item | Procurar | Saída | Severidade |
|---|---|---|---|
| **Substantivo** | Classe com nome de verbo (`ProcessarPedido`) fora de padrão de *command/handler* | Substantivo (`ProcessadorDePedido`) ou o padrão de *handler* do projeto | 🟢 |
| **Papel explícito** | `Service`, `Repository`, `Controller`, `Component`, `Dto`, `Validator`, `Mapper`, como prefixo ou sufixo conforme o projeto | Seguir o padrão do vizinho | 🟢 |
| **Sufixo vazio** | `Manager`, `Data`, `Info`, `Helper`, `Common` sem assunto | Nome pelo assunto (`CalculadoraDeTarifa`) | 💡 |
| **Interfaces** | C#: `I` + nome (`IServicoPedido`); TypeScript: sem `I` na maioria dos guias, mas siga o projeto | Seguir o padrão | 🟢 |
| **DTO, modelo e entidade** | Três classes `Pedido` em camadas diferentes sem distinção, ou `PedidoDTO`/`PedidoDto`/`PedidoModel` alternados | Sufixo consistente por camada | 🟢 |
| **Enums** | Enum no plural ou no singular conforme o projeto; membros com nome do negócio, não `Tipo1`, `Opcao2` | Membros expressivos | 🟢 |
| **Arquivo = tipo principal** | `reserva.ts` contendo `SalaService`; arquivo C# com nome diferente da classe | Alinhar | 🟢 |
| **Formato do arquivo** | Arquivo novo em camelCase onde o padrão é kebab-case, ou sem sufixo de papel | Formato do projeto (`reserva-lista.component.ts`, `data.util.ts`) | 🟢 |
| **Pasta** | Arquivo novo fora da organização por feature ou camada existente | Mover para a pasta coerente (ver `arquitetura.md`) | 🟢 |
| **Namespace e módulo** | Namespace diferente da pasta (C#); módulo Angular com nome que não corresponde à feature | Alinhar | 🟢 |

## 5. Nomes que viram contrato

Estes nomes saem do código e passam a ser usados por outros sistemas, telas, relatórios ou pessoas. Renomear depois custa caro.

| Onde | Cuidados |
|---|---|
| **Rotas de API e de tela** | Recurso no plural ou singular conforme o projeto, kebab-case, sem verbo na rota REST quando o projeto segue REST; consistentes com as rotas vizinhas |
| **Propriedades de DTO e JSON** | Mesmo nome do conceito em todos os contratos; `camelCase` no JSON se for o padrão; evitar `Id` e `id` alternados |
| **Eventos, filas e tópicos** | Verbo no passado para evento (`ReservaCriada`), imperativo para comando (`CriarReserva`), padrão do *broker* |
| **Banco de dados** | Tabelas, colunas, *procedures* e índices no padrão do banco existente (singular/plural, `snake_case`/`PascalCase`, prefixos como `tb_`, `sp_`, `IX_`) |
| **Chaves de configuração e variáveis de ambiente** | Hierarquia consistente (`Secao:SubSecao:Chave`, `SECAO__CHAVE`); o mesmo nome em todos os ambientes |
| **Classes CSS e seletores de componente** | Prefixo do projeto no seletor; classes pelo propósito (`.alerta-erro`), não pela aparência (`.vermelho`) |
| **Chaves de tradução (i18n)** | Hierarquia por tela ou feature, consistente com o arquivo de idioma |

Para estes, nome errado é 🟡 (🔴 só se contradiz o domínio de forma que induz erro e não poderá ser trocado depois). Sinalize **antes do merge**, enquanto ainda é barato.

## 6. Convenções por stack (padrão da linguagem, se o projeto não definir outro)

| Stack | Padrão comum |
|---|---|
| **C# / .NET** | `PascalCase` para tipos, métodos, propriedades, eventos, constantes e membros públicos; `camelCase` para parâmetros e variáveis locais; `_camelCase` para campos privados; `I` em interfaces; `T` em genéricos (`TEntidade`); `Async` em métodos assíncronos se o projeto adota; namespace = pasta |
| **TypeScript** | `camelCase` para variáveis, funções e propriedades; `PascalCase` para classes, interfaces, tipos e enums; constantes em `UPPER_SNAKE_CASE` ou `camelCase` conforme o projeto; sem prefixo `I` em interfaces, salvo padrão do projeto; `_` só para parâmetro não usado |
| **Angular** | Arquivos em kebab-case com sufixo de papel (`reserva-lista.component.ts`, `reserva.service.ts`, `rotulo.pipe.ts`); classe com sufixo (`ReservaListaComponent`); seletor com prefixo do projeto; `@Output` sem prefixo `on` (o evento é `selecionado`, o manipulador é `aoSelecionar`); `$` em observables se o projeto usa |
| **CSS** | Classes em kebab-case, ou BEM se adotado; pelo propósito, não pela aparência |
| **SQL / banco** | Padrão do banco existente; nunca misturar dois padrões na mesma tabela |
| **Testes** | Nome que descreve cenário e resultado: `Deve_RetornarErro_Quando_SalaOcupada`, `deve exibir aviso quando a lista estiver vazia`; padrão do projeto |

## 7. O que não apontar

- Preferência pessoal sem regra no projeto (`obter` × `buscar` quando o arquivo já mistura).
- Nome fora do padrão que analisador ou lint já verifica.
- Renomear código legado que o diff não tocou, ou espalhar renomeação em PR de funcionalidade.
- Troca de sinônimos sem ganho de clareza.
- Nomes impostos pelo framework, por bibliotecas ou por contrato externo existente (`ngOnInit`, `ConfigureServices`, propriedades de JSON de terceiros, colunas legadas).
- `i`, `j`, `x`, `e`, `_` em escopos de poucas linhas, *lambdas* curtas (`x => x.Id`) e parâmetros de evento.
- Siglas do domínio conhecidas por todos.
- Prefixo `is` ausente em booleano que usa adjetivo do domínio (`ativo`, `liberada`).

## 8. Calibragem em projeto legado

Bases antigas costumam alternar `Get`/`Obter`/`Buscar`/`Listar` no mesmo serviço, usar `Async` em parte dos métodos, misturar idiomas (`getReservaAtiva`), ter arquivos legados fora do formato e variáveis como `resultado`, `dto` e `retorno` por toda parte.

- Cobre **consistência com o vizinho imediato** (o arquivo, o recurso), não com um ideal que o projeto não segue.
- **Não proponha renomeação em massa** no PR; se a inconsistência atrapalha de verdade, sugira tarefa separada.
- Em **código novo de contrato** (rota, DTO, evento, coluna), seja mais exigente: é o momento barato de acertar.
- Exceções legadas documentadas (arquivos em camelCase, prefixos antigos) não justificam novas.

---

## Perguntas úteis para o PR

- Alguém que não conhece esta tela entende o que isto faz só pelo nome?
- O nome diz tudo o que o método faz, inclusive o efeito colateral?
- Este booleano, lido numa condição, soa natural (`if (podeCancelar)`)?
- Existe um termo do domínio (da US) mais preciso para isto?
- O mesmo conceito tem o mesmo nome nos outros arquivos deste fluxo?
- Este nome vai virar contrato (rota, JSON, coluna, evento)? Ainda dá para acertar barato?

## Como apontar no parecer

```
🟡 [importante] src/app/clientes/cliente.service.ts:72
Nome engana: `obterCliente` também grava o último acesso no `localStorage`. Quem lê o
nome espera uma consulta sem efeito colateral. Sugestão: separar em `obterCliente` e
`registrarAcesso`, ou renomear para refletir os dois efeitos.

🟡 [importante] src/Api/Dtos/PedidoResponseDto.cs:14, 22
Um conceito, dois nomes no mesmo contrato: `ClienteId` e `IdComprador` se referem à
mesma pessoa. Como o DTO é novo e ainda não tem consumidores, vale unificar agora em
`ClienteId`, o termo usado na US e nas outras respostas.

🟢 [nit] src/app/agenda/agenda.component.ts:34, 58, 91
Nomes vagos: `dados`, `obj` e `aux` não dizem o que contêm. Sugestão: `eventosDoDia`,
`filtroSelecionado` e `eventoEmEdicao`.

🟢 [nit] src/Domain/Services/ServicoFatura.cs:120
Booleano genérico: `flagControle` não diz o que controla. Pela condição, parece
`possuiPendencia`.
```

---

## Referências

- Robert C. Martin, *Clean Code* (2008), cap. 2, "Meaningful Names".
- Eric Evans, *Domain-Driven Design* (2003): linguagem ubíqua.
- Microsoft, *Framework Design Guidelines* e convenções de codificação C# (docs.microsoft.com).
- Angular, *Style Guide* oficial (angular.dev/style-guide).
- Phil Karlton: "só há duas coisas difíceis em ciência da computação: invalidar cache e dar nomes".
