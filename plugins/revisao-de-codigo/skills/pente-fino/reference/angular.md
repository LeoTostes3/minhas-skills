# Angular

Guia de revisão para projetos Angular de qualquer idade e estilo. Ele cobre desde bases NgModule legadas (Angular 8 a 15, com bibliotecas de UI antigas) até projetos modernos (standalone, signals, control flow novo).

**Regra de ouro:** primeiro descubra **como o projeto é**, depois revise **de acordo com ele**. Não exija signals, standalone ou `OnPush` numa base NgModule que não os usa; não aceite padrão antigo em código novo de um projeto moderno. O padrão do módulo vizinho prevalece sobre preferência pessoal.

**Severidade de referência (resumo):** 🔴 vazamento comprovado, falha silenciosa em fluxo crítico, brecha de segurança, regra só no front, dado pessoal em log; 🟡 `subscribe` aninhado, estado compartilhado perigoso, erro HTTP não tratado, tipagem frouxa em contrato novo, teste ausente para regra alterada; 🟢 `trackBy`, nomes, formatação, preferência de API; 💡 modernização opcional.

---

## 0. Antes de revisar: descubra o projeto

Leia, nesta ordem, o que existir: `AGENTS.md`/`CLAUDE.md`/`CONTRIBUTING`, `package.json`, `angular.json`, `tsconfig*.json`, `.prettierrc`/`.editorconfig`, e uma ou duas telas vizinhas à mudança. Registre mentalmente:

| Pergunta | Onde olhar | Muda o quê |
|---|---|---|
| Versão do Angular e do TypeScript | `package.json` | O que pode ser sugerido (tabela abaixo) |
| NgModule ou standalone | `*.module.ts`, `standalone: true` | Onde declarar componentes e rotas |
| Biblioteca de UI | `primeng`, `@angular/material`, `ng-bootstrap`, `ngx-bootstrap`, IDS/design system | Modais, tabelas, ícones, estilos |
| Camada HTTP | serviço-base próprio, biblioteca interna ou `HttpClient` direto | Como filtros, versão da API e erros são tratados |
| Estado | serviço com `BehaviorSubject`, NgRx, signals, `sessionStorage` | Onde o dado deve morar |
| Testes | Karma/Jasmine, Jest, outro; script de teste do `package.json` | Qual runner e qual sintaxe |
| Lint e formatação | `ng lint`, ESLint/TSLint, Prettier, hooks (Husky) | O que deixar para a ferramenta |
| Bibliotecas presas à versão | View Engine/`ngcc`, peer dependencies forçadas | Atualizar uma lib isolada quebra o build |

Se o projeto tem documento de arquitetura ou lista de "o que evitar", **ele manda** e deve ser citado no comentário.

### O que cada versão permite sugerir

| Recurso | Disponível a partir de | Observação |
|---|---|---|
| Formulários tipados, `inject()` em contexto de injeção, standalone (prévia) | 14 | Em 14 o standalone ainda é prévia |
| Standalone estável, guards e interceptors funcionais (`CanActivateFn`, `HttpInterceptorFn`) | 15 | Classes continuam válidas |
| `takeUntilDestroyed` | 16 | Não sugerir em 15 ou anterior |
| Signals (`signal`, `computed`) | 16 (prévia); estáveis a partir da 17 | Em projeto sem signals, não exigir |
| `@if`, `@for`, `@switch` (control flow) e `@defer` | 17 (prévia); estáveis a partir da 18 | `@for` exige `track` |
| `input()`, `model()`, `output()` | 17.1, 17.2 e 17.3 | Substituem `@Input`/`@Output` |
| Zoneless | 18 (experimental); prévia a partir da 20 | Só em projeto que decidiu adotar |
| Bibliotecas View Engine | até 15 | Angular 16+ remove o `ngcc` e quebra libs antigas |

---

## 1. RxJS e assinaturas

- **`subscribe` sem encerramento** em fluxo que não completa sozinho (`interval`, `fromEvent`, `valueChanges`, `Subject`, rota, store, `BehaviorSubject`): 🔴 se confirmado; usar `Subscription` + `unsubscribe()` no `ngOnDestroy`, `takeUntil`, `takeUntilDestroyed`, `async` pipe ou a convenção do projeto (por exemplo, decorator de auto-cancelamento).
  - Chamadas HTTP completam sozinhas: o risco é menor, mas **componente destruído com resposta pendente** ainda pode atualizar tela que não existe mais.
- **Cancelar a requisição anterior** quando o usuário dispara outra antes da resposta chegar (busca, filtro, troca de aba, cliques rápidos): guardar a `Subscription` e cancelar a anterior, ou `switchMap`. Sem isso, a resposta velha pode sobrescrever a nova.
- **`subscribe` dentro de `subscribe`:** 🟡 quase sempre vira `switchMap`, `concatMap`, `forkJoin` ou `combineLatest`.
- **Vários `subscribe` em sequência para montar uma tela** (carrega A, depois B, depois C): `forkJoin` para independentes, `switchMap` para dependentes; atenção ao tratamento de erro único.
- **Operador de achatamento:**
  - `switchMap`: descarta o anterior (busca, filtros, atualização automática)
  - `concatMap`: preserva a ordem
  - `exhaustMap`: ignora repetições enquanto há uma em andamento (envio de formulário, clique duplo)
  - `mergeMap`: só quando a concorrência for desejada, com limite
- **Erro:** `catchError` no fluxo **interno** para o erro não encerrar a assinatura externa; `subscribe` de HTTP sem manipulador de erro deixa o usuário sem retorno e o *loading* travado.
- **Estado de carregamento** (`loading = true`) que só é desligado no caminho de sucesso: usar `finalize` ou desligar no erro também.
- **`forkJoin` com fluxo que não completa** nunca emite; **`forkJoin` com um `catchError` ausente** cancela todos.
- **Cálculo dentro do `subscribe`:** preferir `map`/`combineLatest` e deixar o template consumir com `async` pipe.
- **`Subject`/`BehaviorSubject` público e mutável** exposto por serviço: expor `asObservable()`.
- **`shareReplay`** sem `refCount` mantém a fonte viva; em dado que muda, cuidado com cache velho.
- **`toPromise()`** (obsoleto): `firstValueFrom`/`lastValueFrom`.
- **Conversão para signals** (`toSignal`/`toObservable`) só em projeto que usa signals.

## 2. Templates

- **Função chamada no template** (`{{ calcular() }}`, `*ngIf="ehAdmin()"`, `[disabled]="validar()"`) roda a cada ciclo de detecção. 🟡 se a função é cara, 🟢 se é um getter trivial; preferir propriedade, pipe puro ou valor calculado uma vez.
- **`*ngFor` sem `trackBy`** (ou `@for` sem `track` adequado) em lista grande ou que muda: o DOM é recriado a cada atualização. 🟢, e 🟡 em lista com formulários ou muitos itens.
- **Lógica demais no template:** condições longas, cadeias de `&&`/`||`, transformações e formatação pesada pertencem ao componente ou a um pipe.
- **`async` pipe repetido** para o mesmo observable: assinar uma vez com `*ngIf="x$ | async as x"` (ou `@if (x$ | async; as x)`).
- **Dois `*ngIf` equivalentes** para exibir/ocultar o mesmo bloco, ou `*ngIf` e `*ngFor` no mesmo elemento: usar `ng-container`.
- **`ngModel` + `ngModelChange`/`(click)`:** conferir a ordem dos eventos (o `click` pode disparar antes de o modelo atualizar).
- **`[(ngModel)]` dentro de formulário reativo** ou misturado ao mesmo controle.
- **`innerHTML`, `bypassSecurityTrust*`, `[href]`/`[src]` dinâmicos** (risco de `javascript:`), HTML montado por *template string*: ver seção "Segurança".
- **Textos fixos** no template quando o projeto usa tradução; chaves de idioma que existem em um idioma e faltam em outro.
- **Acesso a propriedade possivelmente nula** sem `?.`/`*ngIf`.
- **Estilo em linha e `!important`** onde o projeto tem folha de estilo e sistema de design.

## 3. Componentes e detecção de mudanças

- **`ChangeDetectionStrategy.OnPush`** em componente novo, **se o padrão do projeto permitir**; conferir que os dados chegam de forma imutável ou via `async` pipe. Em projeto sem `OnPush`, não exigir.
- **Componente que faz tudo:** busca dados, aplica regra de negócio, controla modal e monta tela no mesmo arquivo. Sintomas: centenas de linhas, dezenas de campos públicos, mais de ~7 dependências injetadas. Sugerir extrair serviço e subcomponentes (ver `clean-code.md` e `arquitetura.md`).
- **Herança entre componentes** só para reaproveitar código: preferir serviço ou composição.
- **Localizador de serviços** (receber `Injector` e chamar `inject.get(...)` em todo lugar): esconde as dependências reais e dificulta testar. Se é o padrão da casa, **seguir o vizinho** em código existente, mas apontar quando o PR o introduz em arquivo novo sem necessidade.
- **Mutação de `@Input`:** não alterar objetos recebidos do pai.
- **`@Output` com nome de evento nativo** (`click`, `change`, `input`).
- **Ciclo de vida:**
  - construtor só para injeção; inicialização em `ngOnInit`
  - `@ViewChild` só existe depois de `ngAfterViewInit` (com `static: true`, só se não estiver dentro de `*ngIf`)
  - mudar estado na `ngAfterViewInit` causa `ExpressionChangedAfterItHasBeenChecked`
  - `ngOnChanges` ignorado quando o `@Input` pode mudar depois da criação
  - `setTimeout` usado para "forçar" a detecção ou esperar o DOM: sintoma de problema de ciclo de vida
- **`ChangeDetectorRef.detectChanges()`/`markForCheck()` espalhados:** indício de dado mutado fora do fluxo do Angular.
- **Acesso direto ao DOM** (`document.getElementById`, `querySelector`, `nativeElement`, jQuery `$`): 🟡 fora de integração com biblioteca legada; preferir `ViewChild`, `Renderer2` e diretivas. Quando houver plugin jQuery/calendário, conferir a **destruição no `ngOnDestroy`** e o uso de `NgZone.runOutsideAngular` para eventos de alta frequência.
- **Modais (dialog/modal service):** conferir a limpeza das assinaturas do modal, o retorno do resultado e que o componente do modal está declarado no módulo certo.
- **Navegação com `window.location`** (`href`, `reload`) no lugar do `Router`: perde estado e contorna guards.

## 4. Formulários

- **Tipados** (14+): `FormControl<T>`, `FormGroup`, `FormBuilder.nonNullable`; em projeto antigo, não exigir.
- **Validações duplicadas** no template e no componente: escolher uma fonte.
- **`required` e validação no front não substituem o backend.** Conferir se a regra existe no servidor.
- **Valor de "não selecionado"** representado por `0`, `-1` ou `''` combinado com `Validators.min(1)`: frágil; considerar `null` e validador explícito. Conferir se o valor sentinela é enviado à API.
- **Controle desabilitado ou escondido** (`*ngIf`, `[disabled]`): conferir se ainda valida e se entra no payload (`getRawValue()` x `value`).
- **`valueChanges` sem cancelamento** e sem `debounceTime`/`distinctUntilChanged` em busca ou chamada de API.
- **`patchValue`/`setValue` disparando `valueChanges` em cascata:** conferir `emitEvent: false` onde houver laço de atualização.
- **Envio duplo:** botão de salvar sem desabilitar durante a requisição, ou `exhaustMap`.
- **Perda de dados:** formulário sujo sem `canDeactivate` ou aviso, quando o fluxo do projeto o exige.
- **Campos customizados** devem implementar `ControlValueAccessor` em vez de manipular o formulário por fora.
- **Máscaras e conversões** (datas, moeda, CPF): conferir o que vai para a API, o formato e o fuso.
- **Reactive Forms** para formulário complexo; em projeto *template-driven*, seguir o padrão local.

## 5. Serviços, HTTP e interceptors

- **Um serviço por recurso**, com a URL base vinda de configuração (`environment`); sem URL fixa no código.
- **Camada HTTP própria ou biblioteca interna:** conferir se o PR a usa, e não `HttpClient` direto por fora (o token, a versão da API e o log de erro costumam passar por ela).
- **Retorno `any`:** serviço que devolve `any`/`Observable<any>` propaga a falta de tipo para a tela. 🟡 em serviço novo: tipar a resposta com interface/modelo.
- **Contrato do endpoint:** filtros, ordenação, paginação, versão da API e cabeçalhos seguem o **contrato do backend**, e não um formato inventado (header, query string ou corpo, conforme o endpoint). Conferir o caso de valores com aspas ou barras quando o filtro é montado como texto JSON à mão (`JSON.stringify`).
- **Estado em serviço singleton compartilhado** (filtros, cabeçalhos, página atual guardados em campos do serviço e limpos "a cada requisição"): 🔴/🟡 quando duas chamadas se intercalam, porque os parâmetros se misturam. Aplicar e disparar a chamada em sequência, sem trabalho assíncrono no meio, ou passar os parâmetros como argumento.
- **URL com `?` já presente** concatenada a uma base que acrescenta `?api-version=`: gera dois `?`.
- **Tratamento de erro HTTP:** conferir 400, 401, 403, 404, 409 e 500. **Atenção a bases que devolvem erro como valor de sucesso** (o `catchError` devolve o erro com `of(...)`): o consumidor precisa checar o resultado.
- **Interceptors:** não registrar o mesmo interceptor duas vezes (classe + `HTTP_INTERCEPTORS`); conferir a ordem; um interceptor escrito mas **não registrado** é código morto.
- **401 e renovação de token:** evitar laço de repetição e múltiplas renovações simultâneas.
- **Repetição (*retry*)** de requisição **não idempotente** (`POST`) pode duplicar efeito.
- **`HttpContext`/cabeçalhos** para ignorar interceptors em casos específicos, em vez de condicionais por URL.
- **Download/upload:** `responseType: 'blob'`, liberar `URL.createObjectURL`, limite e tipo de arquivo no upload.
- **Operações em lote com várias chamadas** (uma por item): tratar falha parcial, mostrar resumo e limitar concorrência (`mergeMap` com limite).
- **Dados pessoais em log:** o corpo de requisições que falham pode ir parar em ferramentas de observabilidade; não acrescentar mais dados pessoais ao log.
- **Cache e deduplicação:** `shareReplay` para chamadas repetidas, com cuidado com dados que mudam.
- **Carregamento (*loader*) global** acionado à mão: conferir que é desligado em todos os caminhos.

## 6. Roteamento e guards

- **Guards e menus são conveniência, não segurança.** A autorização de verdade precisa estar no backend. 🔴 se uma regra sensível depende só do front.
- **Guard que lê estado global** (`window.location`, `sessionStorage`, flag em memória) em vez da rota recebida (`ActivatedRouteSnapshot`/`RouterStateSnapshot`): pode avaliar a URL anterior ou um estado ainda não carregado.
- **Guard assíncrono:** devolver `Observable`/`Promise` corretamente; guard que depende de dados ainda não carregados deve esperar, e não negar.
- **Condição sempre verdadeira por engano** (chamar um método sem parênteses, `&&` com função): conferir.
- **Rotas ausentes:** sem `''`, sem `**` (URL desconhecida) ou sem destino pós-login; deep link e *refresh* perdem a rota original.
- **Mesma tela roteada em vários módulos ou perfis:** a rota nova precisa entrar em **todos** os módulos que a acessam, junto com menu e permissões.
- **Lazy loading** para módulos de feature; `PreloadAllModules` anula parte do ganho; módulo importado de forma *eager* e também *lazy* gera duplicação.
- **`canMatch`/`canActivateChild`/`canDeactivate`/`resolve`** quando o fluxo pede (acesso por perfil, formulário sujo, dado necessário antes da tela).
- **Parâmetros de rota:** `snapshot` não reage à mudança de parâmetro na mesma tela; usar `paramMap` observável quando o componente é reutilizado.
- **Menu estático (JSON)** e perfis: item novo exige editar o menu, os perfis e o controle de acesso; conferir a invalidação de cache do JSON.

## 7. Módulos, standalone e signals

- **NgModule:** componente declarado em **um único** módulo; módulo compartilhado reexporta o reutilizável; não importar o módulo compartilhado inteiro por um único item; conferir **onde o componente vizinho está declarado** antes de declarar o novo.
- **Import de barril** (`from 'primeng'`, `from 'rxjs/Rx'`): puxa a biblioteca inteira; preferir importar por módulo/sub-caminho.
- **Escopo de providers:** serviço em `providedIn: 'root'` x provido em módulo lazy (instâncias diferentes); serviço que deveria ser único e foi provido em dois lugares.
- **Standalone:** `imports` só com o necessário.
- **Signals:** `computed` para valor derivado; evitar `effect` que escreve em outro signal; não misturar com `subscribe` manual sem necessidade.
- **Control flow novo e `@defer`:** em projeto 17+, preferir `@if/@for`; `@defer` para blocos pesados.
- **Migração:** não misturar estilos (NgModule/standalone, `*ngIf`/`@if`) sem decisão do time; migração grande vai em PR próprio.

## 8. Estado e dados no navegador

- **`sessionStorage`/`localStorage` como canal de comunicação entre telas** ou como estado global: difícil de rastrear e editável pelo usuário. Preferir serviço de estado ou parâmetros de rota. Se é o padrão do projeto, não crescer o uso.
- **Dado sensível em storage** (token, perfil, permissões, dados pessoais): 🟡/🔴; o que fica no navegador pode ser lido e alterado. **Base64 não é criptografia.**
- **Perfil e permissão lidos de storage editável** para decidir segurança: apenas cosmético.
- **Estado por aba:** `sessionStorage` é por aba; uma aba nova começa sem estado.
- **Estado duplicado** (no serviço, no componente e na rota ao mesmo tempo): definir uma fonte.
- **Quando pedir gerenciador de estado** (NgRx, signals store): só diante de problema concreto (vários componentes distantes compartilhando e alterando o mesmo dado); caso contrário, um serviço com `BehaviorSubject` basta.

## 9. Bibliotecas e UI de terceiros

- **Versão da biblioteca de UI** (PrimeNG, Material, ng-bootstrap): consultar a documentação da **versão instalada**, não a mais recente; não sugerir componente que não existe nela.
- **Bibliotecas antigas (View Engine, `ngcc`)** prendem o projeto numa versão do Angular; **atualizar Angular, bibliotecas internas, SDK de observabilidade ou UI isoladamente** costuma quebrar o build ou as dependências entre pares (*peer*). Apontar PR que mexe nelas sem plano.
- **`--legacy-peer-deps` e `overrides`** escondem conflito: dependência nova deve ser justificada.
- **Dependência nova:** necessária? mantida? licença? tamanho do pacote? já existe algo equivalente no projeto?
- **Dependências declaradas e não usadas:** conferir uso antes de removê-las ou de contar com elas (às vezes um import de barril puxa uma delas indiretamente).
- **jQuery/FullCalendar e plugins de DOM:** inicializar depois da view, destruir no `ngOnDestroy`, não ampliar o uso do `$` global.
- **Scripts de CDN:** integridade (SRI), versão fixa, e não duplicar a mesma biblioteca por CDN e por npm.
- **Ícones e CSS global:** seguir o conjunto já usado (Font Awesome, PrimeIcons etc.); não misturar famílias sem motivo.

## 10. Segurança específica de Angular

- **`bypassSecurityTrust*`:** só com conteúdo controlado e justificado; 🔴 com texto vindo do usuário ou da API.
- **`innerHTML` e HTML montado por texto** (tooltips, calendários, e-mails): não interpolar texto livre sem sanitizar.
- **`[href]`/`[src]`/`[attr.*]` dinâmicos:** URL vinda do usuário pode ser `javascript:`; validar o esquema.
- **`target="_blank"`** sem `rel="noopener noreferrer"`.
- **Tokens, perfis e dados pessoais** em `localStorage`, na URL (`?token=`) ou em log; limpar a URL antes de o monitoramento capturá-la quando a navegação traz credenciais.
- **Segredos em `environment*.ts`:** esses arquivos vão no pacote final e são públicos. Identificadores públicos (tenant, `clientId`, chaves de monitoramento do navegador) são esperados; **client secret, senha, chave privada e *connection string* não.** Conferir também arquivos soltos no repositório com credenciais antigas.
- **CORS, CSP, cabeçalhos de segurança:** configuração de hospedagem; apontar quando o PR a altera.
- **Autorização:** repetir que a regra tem de existir no backend (ver seção 6).
- Aprofundamento: `seguranca.md`.

## 11. Idioma, datas e configuração regional

- **Textos** em arquivo de idioma quando o projeto usa tradução (chave nova em **todos** os idiomas); sem texto fixo misturado.
- **Datas:** `DatePipe`/biblioteca do projeto com o `LOCALE_ID` correto; cuidado com fuso horário e com data sem hora.
- **Moeda e números:** formatar com locale, e enviar à API no formato esperado.
- **Evitar várias bibliotecas de data** para a mesma função.

## 12. Observabilidade e logs

- **`console.log`** esquecido, principalmente com objetos de negócio ou dados pessoais.
- **Dados pessoais no contexto do monitoramento** (RUM, replay, logs): não acrescentar CPF, telefone, e-mails, nem reduzir a máscara.
- **Tratamento global de erros** (`ErrorHandler`): erros não tratados chegam ao monitoramento?
- **Erros de bootstrap** (`APP_INITIALIZER`, busca de perfil) sem tratamento deixam a aplicação em branco; conferir o caminho de falha.
- Versões de SDK de monitoramento alinhadas à biblioteca que as usa.

## 13. TypeScript no Angular

- **`any` e `as` forçado:** 🟡 em código **novo** (contratos, serviços, modelos); em código antigo, não cobrar o legado que o diff não tocou. Pedir interface/modelo.
- **Modelos** (`interface`/`class`) para respostas de API, em vez de objetos soltos; enums e constantes em vez de números e textos mágicos (ex.: tipo de programa, status, perfil).
- **`!` (non-null assertion)** em dado que pode ser nulo em execução.
- **`strict`:** conferir se o projeto usa; não enfraquecer opções do `tsconfig` para fazer o PR passar.
- **Comparação por texto/substring** para decidir perfil, status ou tipo: frágil; usar enum ou chave explícita.
- Aprofundamento: `typescript.md`.

## 14. Testes

- **Descubra o runner** (Karma/Jasmine, Jest ou outro) e escreva no padrão dele; resíduos de um runner abandonado não valem.
- **Mudança de regra sem teste novo ou ajustado:** apontar, principalmente em cálculo, filtro, validação e permissão. Pedir teste para os critérios de aceite da US.
- **Utilitários puros** (cálculo, datas, conversão) testados sem `TestBed`.
- **`TestBed`** com módulo mínimo; `NO_ERRORS_SCHEMA` só quando for deliberado.
- **Timers e debounce:** `fakeAsync` + `tick`; evitar `setTimeout` real no teste.
- **Serviços HTTP:** `HttpClientTestingModule`/`provideHttpClientTesting` e `HttpTestingController`; verificar método, URL, cabeçalhos e corpo.
- **Espiões (`spyOn`, `createSpyObj`):** conferir que o teste realmente falharia se o código estivesse errado.
- **Testes que chamam o método direto** não pegam erro de template (ordem de eventos, `required`, `*ngIf`): considerar um teste de DOM para o comportamento visível.
- **`fdescribe`/`fit`/`xit`** esquecidos, expectativas ausentes, `done` nunca chamado.
- **Dependência de ordem e de estado compartilhado** (storage, singleton, `afterEach` sem limpar).
- **Hook de commit que roda a suíte inteira:** não contornar com `--no-verify`.

## 15. Acessibilidade e UI

- **Elementos clicáveis** que não são `button` ou `a`: sem teclado e sem leitor de tela.
- **`label` associado** ao campo (`for`/`id`); `aria-*` quando o componente é customizado.
- **Ícones sem texto alternativo** em ações importantes.
- **Foco e modais:** foco entra e volta ao fechar.
- **Estados** de carregamento, vazio e erro tratados.
- **Estilos:** seguir o sistema de design do projeto; evitar `!important`, `::ng-deep` e seletores muito profundos.
- **Responsividade** e textos longos que quebram o layout.

## 16. Build, ambientes e configuração

- **Chave nova em `environment*.ts`** precisa ir a **todos** os arquivos de ambiente; configuração só no build (mudar URL exige novo build de cada ambiente).
- **Build sem AOT em desenvolvimento:** erro de template pode aparecer só no build AOT; pedir um build AOT antes do PR.
- **`base-href`, `budgets`, `fileReplacements` e `serviceWorker`:** conferir quando o PR os altera; service worker gerado e nunca registrado é inerte.
- **Scripts do `package.json`** (`lint`, `e2e`, `build`) que não funcionam: não tratar como validação.
- **Arquivos de hospedagem** (`Web.config`, `nginx.conf`) fora do build: mudanças precisam de cópia à parte.
- **Segredos:** nunca em `environment`, `.npmrc` ou arquivos soltos.

## 17. Calibragem em projeto legado

Projetos grandes e antigos têm **centenas de `subscribe` sem cancelamento, milhares de `any` e quase nenhum `trackBy`**. Se o revisor comentar tudo, o parecer vira ruído.

- Aponte **o que o diff introduz ou agrava**, e não o estoque existente.
- Em arquivo antigo tocado pelo PR, comente a linha **nova**; para o resto, sugira uma tarefa separada de pagamento de dívida.
- **Siga o padrão do vizinho** quando ele é antigo e consistente (por exemplo, localizador de serviços, camada HTTP própria), mas não deixe o PR **espalhar** o padrão ruim.
- Registre o padrão recorrente **uma vez** ("em todo o PR há N ocorrências, ver comentário principal") em vez de repetir.
- Não exija modernização (signals, standalone, `OnPush`) em base que não a adotou; sugira como 💡 em PR de migração.

---

## Perguntas úteis para o PR

- Esta assinatura é encerrada quando a tela sai? E se o usuário disparar de novo antes da resposta?
- O que acontece se a chamada HTTP falhar, demorar ou devolver 400? O *loading* termina?
- A regra está também no backend, ou só no front?
- Existe teste cobrindo o comportamento que mudou e os critérios de aceite?
- O padrão usado aqui é o mesmo dos módulos vizinhos? Onde o componente vizinho foi declarado e roteado?
- Este dado precisa estar no navegador? Quem mais pode lê-lo ou alterá-lo?
- A chave, a rota ou o texto novo entrou em todos os ambientes, módulos e idiomas?

## Como apontar no parecer

```
🟡 [importante] src/app/reserva/reserva.component.ts:120, 145
Resposta antiga pode sobrescrever a nova: a busca é disparada a cada letra e as
requisições anteriores não são canceladas. Sugestão: guardar a `Subscription` e cancelar
a anterior antes de assinar de novo, ou usar `switchMap` sobre o campo de busca.

🟡 [importante] src/app/docente/docente.service.ts:48-52
Estado compartilhado em serviço singleton: o filtro é adicionado ao serviço e a chamada
só acontece depois de uma operação assíncrona; duas telas ao mesmo tempo misturam filtros.
Sugestão: aplicar o filtro imediatamente antes do `get`, ou passar o filtro por argumento.

🟢 [nit] src/app/sala/sala-lista.component.html:14
`*ngFor` sem `trackBy` em lista que recarrega a cada filtro: o DOM é recriado a cada
atualização. Sugestão: `trackBy` por `id`.
```
