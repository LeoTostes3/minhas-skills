# Segurança

Guia de revisão de segurança, independente de tecnologia, com notas para Angular/TypeScript e C#/.NET. Baseia-se no **OWASP Top 10**, no **OWASP API Security Top 10 (2023)**, no **OWASP ASVS**, no **CWE Top 25** e na **LGPD** para dados pessoais. O foco é o que o diff **introduz, agrava ou copia**.

**Regra de ouro:** segurança é o único tema em que **o padrão da casa não justifica o problema**: se o diff repete uma prática insegura que já existe no projeto, ela continua sendo apontada. Em compensação, descreva sempre o **risco concreto** (quem explora, com o quê, o que obtém). Sem cenário plausível, rebaixe a severidade ou faça uma pergunta.

> **Segredos:** nunca reproduza no parecer um segredo encontrado, nem parcialmente. Cite arquivo e linha, peça a **rotação** da credencial e a remoção do histórico quando possível. Valor que vazou para o Git deve ser considerado comprometido, mesmo depois de apagado.

> **Correções sem quebrar:** ao sugerir correção, avalie o impacto no funcionamento (contratos, consumidores, sessões) e prefira **uma correção por vez**. Uma correção de segurança que derruba o sistema também é incidente.

### Resumo de severidade

| Severidade | Quando |
|---|---|
| 🔴 bloqueante | Segredo real no código ou no histórico; injeção (SQL, comando, caminho, expressão) com entrada controlável; endpoint ou operação sem autenticação ou sem autorização onde deveria haver; IDOR (acesso a registro de outro usuário pelo ID); XSS com conteúdo não confiável; dado pessoal ou sensível vazando para log, URL, telemetria ou resposta; validação de certificado desligada; *fail open* |
| 🟡 importante | Validação de entrada ausente sem exploração clara; CORS amplo demais; dependência com vulnerabilidade conhecida sem exploração evidente; mensagem de erro que revela detalhe interno; dado pessoal devolvido além do necessário; armazenamento no navegador de dado sensível; CI com permissão ou interpolação perigosa |
| 🟢 nit | Endurecimento opcional (cabeçalho de segurança, `rel="noopener"`, SRI em script de CDN) sem vetor claro |
| 💡 sugestão | Melhoria estrutural (centralizar validação, política de autorização, *rate limiting*) |

---

## 0. Antes de apontar: descubra o modelo de segurança do projeto

| O que descobrir | Onde olhar | Por que muda o parecer |
|---|---|---|
| **Onde está a autenticação** | `[Authorize]`, *middlewares*, `AddAuthentication`, API gateway, guards de rota, interceptors | Muitos backends confiam no gateway para validar o token; nesse caso a falta de `[Authorize]` não é achado, mas **a autorização por registro (IDOR) continua sendo responsabilidade da API** |
| **Onde está a autorização** | Políticas, *roles*, *claims*, filtros por usuário nas consultas, checagens no serviço | Autorização só no front é cosmética; descubra se o backend filtra por usuário ou perfil |
| **Provedor de identidade** | MSAL/Entra ID, Keycloak, IdentityServer, JWT próprio | Cada um tem armadilhas (validação de *issuer*, *audience*, expiração, assinatura) |
| **Acesso a dados** | ORM (EF Core, Dapper), SQL cru, *procedures*, `FromSqlInterpolated`, `FormattableString` | Define o que é parametrizado de fato e o que é concatenação disfarçada |
| **Gestão de segredos** | Key Vault, App Configuration, variáveis de ambiente, *secret manager*, `appsettings*.json`, `environment*.ts` | Separa segredo de identificador público (ID de cliente, chave pública de telemetria) |
| **Dados pessoais tratados** | Entidades e DTOs com CPF, e-mail, telefone, endereço, dados de saúde, notas, salário | Define o que não pode ir para log, URL ou telemetria (LGPD) |
| **Observabilidade** | Interceptors de log, Datadog, Application Insights, Sentry, gravação de sessão | Ferramentas que enviam corpo de requisição ou gravam tela podem vazar dados |
| **Exposição** | API pública, interna, atrás de gateway, VPN; SPA pública | Calibra a severidade de CORS, cabeçalhos e *rate limiting* |
| **Regras escritas** | `AGENTS.md`, seção de segurança, `SECURITY.md`, ADRs | Riscos conhecidos e aceitos não precisam ser repetidos a cada PR, só quando o diff os agrava |

---

## 1. Segredos e credenciais (OWASP A02/A05, CWE-798)

| Procurar | Severidade |
|---|---|
| Senha, token, chave de API, *connection string* com senha, chave privada, SAS do Azure, PAT em código, configuração versionada, testes, *scripts* ou documentação | 🔴 |
| `.env`, `.npmrc` com credencial, `appsettings.*.json` com segredo, `launchSettings.json` com variável sensível entrando no commit | 🔴 |
| Segredo em URL, log, mensagem de erro ou exceção | 🔴 |
| Segredo "temporário" para teste local | 🔴 (o histórico do Git é permanente) |
| Identificador público (ID de cliente OAuth, *tenant*, chave pública de telemetria, URL de API) | Não é segredo; confira antes de afirmar |

**Saída:** cofre de segredos ou variável de ambiente; *placeholder* no arquivo versionado; rotação da credencial exposta.

## 2. Autenticação (OWASP A07)

| Procurar | Severidade |
|---|---|
| Endpoint novo sem autenticação em API que não está atrás de gateway, ou `[AllowAnonymous]` novo sem justificativa | 🔴 |
| Token validado só no cliente; JWT aceito sem verificar assinatura, *issuer*, *audience* ou expiração no servidor | 🔴 |
| `ValidateLifetime = false`, `ValidateIssuer = false`, `RequireHttpsMetadata = false` fora de desenvolvimento | 🔴 |
| Token de longa duração ou *refresh token* em `localStorage` | 🟡 |
| Token ou credencial em query string (aparece em histórico, log de servidor, *referer*, telemetria) | 🔴 |
| Mensagens diferentes para "usuário não existe" e "senha errada" (enumeração) | 🟡 |
| Fluxo de login, recuperação de senha ou troca de e-mail sem limite de tentativas | 🟡 |

## 3. Autorização e controle de acesso (OWASP A01, API1 e API5)

| Procurar | Severidade |
|---|---|
| **IDOR (BOLA):** registro buscado ou alterado pelo ID recebido sem conferir se pertence ao usuário ou se o perfil permite | 🔴 |
| **Autorização por função (BFLA):** operação administrativa sem checar perfil no backend | 🔴 |
| Restrição feita só no front (menu escondido, botão desabilitado, guard de rota, `*ngIf` por perfil) para dado ou operação sensível | 🔴 se não há checagem no backend; o front é cosmético |
| **Atribuição em massa (API3):** entidade recebida direto do corpo da requisição e gravada, permitindo alterar campos como `perfil`, `aprovado`, `usuarioId` | 🔴 |
| Usuário consegue alterar o próprio perfil, o de outro, ou aprovar a própria solicitação | 🔴 |
| Identificador do usuário vindo do corpo ou da query em vez do token | 🟡 (🔴 se usado para autorizar) |
| Regra de autorização com operador ambíguo (`a && b \|\| c` sem parênteses) | 🔴 se a condição libera indevidamente (ver `bugs-comuns.md`) |
| Falha na checagem que **libera** em vez de negar (*fail open*: `catch` que retorna `true`, perfil ausente tratado como permitido) | 🔴 |

## 4. Injeção (OWASP A03, CWE-89, CWE-78, CWE-22)

| Procurar | Severidade |
|---|---|
| **SQL** montado por concatenação ou interpolação com valor externo: `"... WHERE nome LIKE '%" + nome + "%'"`, `$"... IN ({string.Join(",", ids)})"` passado a `FromSqlRaw`/`ExecuteSqlRaw`/`SqlCommand` | 🔴 |
| Interpolação "segura" usada errado: `FromSqlInterpolated`/`FormattableString` parametrizam; montar a string antes (`var sql = $"..."` e depois `FromSqlRaw(sql)`) **não** parametriza | 🔴 |
| Nome de tabela, coluna ou `ORDER BY` vindo do usuário sem lista de valores permitidos | 🔴 |
| `IN (...)` com lista concatenada, mesmo de inteiros: aceitável só se o tipo garante número (`List<int>`); com `string` é 🔴 | 🟢 a 🔴 conforme o tipo |
| **Filtros estruturados** (JSON em cabeçalho, OData, consultas dinâmicas) montados por concatenação com texto livre | 🔴 se altera a consulta; 🟡 se só quebra a requisição |
| **Comando do sistema** com entrada externa (`Process.Start`, `child_process`, *shell*) | 🔴 |
| **Caminho de arquivo** composto com entrada (`Path.Combine(raiz, nomeRecebido)`) sem normalizar e conferir que continua dentro da raiz | 🔴 |
| **Expressões e templates** avaliados com entrada (`eval`, `new Function`, `Dynamic LINQ` com texto do usuário, template de e-mail com HTML do usuário) | 🔴 |
| **LDAP, XPath, cabeçalhos HTTP, log** com entrada sem escape (injeção de CRLF em cabeçalho ou log) | 🟡 |

## 5. XSS e conteúdo no navegador (OWASP A03, CWE-79)

| Procurar | Severidade |
|---|---|
| `bypassSecurityTrustHtml/Script/Url/ResourceUrl` com valor que vem do usuário, da API ou da URL | 🔴 |
| `bypassSecurityTrust*` com **constante** (URL de relatório vinda do *environment*) | Não é achado; no máximo 🟢 pedindo que continue constante |
| `[innerHTML]` com conteúdo não confiável: o Angular sanitiza, mas remove só parte (estilos e atributos são descartados e o resultado pode não ser o esperado); risco real quando combinado com `bypass` | 🟡 (🔴 com `bypass`) |
| `element.innerHTML = ...`, `document.write`, `insertAdjacentHTML`, jQuery `.html(texto)`, `ElementRef.nativeElement.innerHTML` com dado externo (fora da sanitização do Angular) | 🔴 |
| `href`/`src` montado com valor do usuário (`javascript:`) | 🔴 |
| `target="_blank"` para domínio externo sem `rel="noopener noreferrer"` | 🟢 (navegadores atuais já aplicam `noopener` por padrão) |
| Script de CDN sem `integrity` (SRI) ou de origem não confiável | 🟢 (🟡 em script novo) |
| Mudança em CSP ou cabeçalhos que enfraquece proteção | 🟡 |
| Razor/MVC: `@Html.Raw` com dado externo | 🔴 |

## 6. Validação de entrada e regras de negócio (OWASP A04, API6)

| Procurar | Severidade |
|---|---|
| Entrada externa (formulário, query, cabeçalho, arquivo, mensagem de fila, resposta de terceiro) usada sem validação no servidor | 🟡 (🔴 se leva a injeção ou a violação de regra crítica) |
| Validação só no cliente para regra que protege dado ou dinheiro | 🔴 |
| Ausência de limite de tamanho (texto, lista, página) que permite consulta ou payload enorme | 🟡 |
| Lista de bloqueio em vez de lista de permitidos | 🟡 |
| **Upload:** tipo real não conferido, sem limite de tamanho, nome do arquivo usado no caminho, arquivo servido do mesmo domínio sem `Content-Disposition` | 🔴 a 🟡 conforme o uso |
| **Fluxos de negócio abusáveis:** operação que pode ser repetida para obter vantagem (reserva em massa, cupom reaplicado) | 🟡 |
| Desserialização insegura (`TypeNameHandling.All/Auto`, `BinaryFormatter`) | 🔴 |

## 7. CSRF, CORS, SSRF e redirecionamento

| Procurar | Severidade |
|---|---|
| Operação que altera estado autenticada **só por cookie**, sem proteção CSRF (*antiforgery*, `SameSite`) | 🔴 |
| CORS com `AllowAnyOrigin` **e** credenciais, ou origem refletida sem validar | 🔴 |
| CORS com `AllowAnyOrigin` sem credenciais, em API autenticada por *bearer token* | 🟡 se a API é exposta diretamente; 🟢 se fica atrás de gateway que controla origem |
| **SSRF:** servidor busca URL ou *host* informado pelo usuário sem lista de destinos permitidos | 🔴 |
| **Redirecionamento aberto:** `returnUrl` ou `redirect` aceito sem validar que é do próprio domínio | 🟡 |

## 8. Dados pessoais e sensíveis (LGPD, OWASP A09, API3)

| Procurar | Severidade |
|---|---|
| Log com CPF, e-mail, telefone, endereço, token, senha, corpo inteiro de requisição ou resposta | 🔴 |
| Interceptor ou *middleware* que envia o corpo de toda requisição com erro para a ferramenta de observabilidade | 🟡 se o diff passa a trafegar dado pessoal por ele |
| Dado pessoal ou identificador sensível em URL ou query string | 🔴 |
| `localStorage`/`sessionStorage` com dado pessoal ou token | 🟡 |
| Gravação de sessão (*session replay*) sem mascaramento em produção, ou campo sensível novo sem máscara | 🟡 |
| API devolvendo mais campos pessoais do que a tela usa (exposição excessiva) | 🟡 |
| Dado pessoal em mensagem de exceção, em arquivo exportado sem controle ou em ambiente de teste com dado real | 🟡 |
| `console.log` com objeto de usuário ou resposta da API | 🟡 |

## 9. Criptografia e transporte (OWASP A02)

| Procurar | Severidade |
|---|---|
| MD5 ou SHA-1 para senha ou assinatura; senha sem *hash* adaptativo (bcrypt, Argon2, PBKDF2) | 🔴 |
| Chave ou IV fixo no código, modo ECB | 🔴 |
| `Random`/`Math.random()` para token, código de verificação ou senha temporária | 🔴 (use gerador criptográfico) |
| Validação de certificado desligada (`ServerCertificateCustomValidationCallback = (...) => true`, `rejectUnauthorized: false`) | 🔴 |
| HTTP sem TLS para dado sensível; *downgrade* de HTTPS | 🔴 |
| Criptografia própria em vez de biblioteca da plataforma | 🟡 |

## 10. Erros, mensagens e registro (OWASP A05, A09)

| Procurar | Severidade |
|---|---|
| Resposta com *stack trace*, SQL, caminho interno, versão de servidor (`ex.ToString()`, `ex.Message` de exceção de banco) | 🟡 |
| Página de exceção de desenvolvimento ativa fora de `IsDevelopment()` | 🔴 |
| Falha de segurança que não gera registro (tentativa de acesso negado, erro de autenticação) quando o projeto audita | 🟢 |
| Exceção engolida em código de segurança, resultando em acesso liberado | 🔴 (ver `tratamento-de-erros.md`) |

## 11. Dependências e cadeia de suprimento (OWASP A06, A08)

| Procurar | Severidade |
|---|---|
| Pacote novo com vulnerabilidade conhecida explorável no uso feito | 🔴 |
| Pacote novo com vulnerabilidade conhecida sem exploração evidente | 🟡 |
| Pacote novo desnecessário, abandonado, com nome parecido com pacote popular (*typosquatting*) | 🟡 |
| Manifesto alterado sem o *lockfile* (ou o contrário) | 🟡 |
| Registro ou fonte de pacotes nova ou diferente da usual (`.npmrc`, `nuget.config`) | 🟡 |
| Script de instalação ou de *build* que baixa e executa código externo | 🔴 |
| Atualização isolada de biblioteca com versões casadas (framework, libs internas) | 🟡 (risco de quebra, não de segurança; ver `csharp-dotnet.md` e `angular.md`) |

## 12. Configuração, CI e infraestrutura (OWASP A05)

| Procurar | Severidade |
|---|---|
| Workflow de CI que interpola título, corpo ou nome de *branch* do PR direto em `run:` (`${{ github.event.pull_request.title }}`) | 🔴 (injeção de comando; passar por `env:`) |
| `pull_request_target` com *checkout* do código do PR | 🔴 |
| Permissões de CI (`permissions:`, *service principal*) mais amplas que o necessário | 🟡 |
| Ação de terceiros sem versão fixa (`@main`) | 🟡 |
| Cabeçalhos de segurança removidos ou enfraquecidos (`X-Frame-Options`, CSP, HSTS) | 🟡 |
| Configuração de produção com *debug*, *swagger* aberto ou *log level* detalhado sem justificativa | 🟡 |
| Recurso de nuvem público por padrão (container de *storage*, banco com IP liberado) | 🔴 |

---

## 13. Notas por stack

**Angular / TypeScript**
- O template já escapa interpolação (`{{ }}`) e sanitiza `[innerHTML]`; o risco nasce em `bypassSecurityTrust*`, manipulação direta do DOM, jQuery e bibliotecas que renderizam HTML.
- Guards, `*ngIf` por perfil e menus são **experiência do usuário**, não controle de acesso.
- Tudo em `environment*.ts` vai para o *bundle* público: só identificadores, nunca segredos.
- Interceptors de log e telemetria enviam URL e corpo: confira o que trafega.
- Remover dados sensíveis da URL **antes** de a telemetria iniciar, se o app recebe algo assim.

**C# / .NET**
- EF Core: `FromSqlInterpolated`/`ExecuteSqlInterpolated` e `FormattableString` parametrizam; `FromSqlRaw`/`ExecuteSqlRaw` só são seguros **com parâmetros explícitos** (`SqlParameter`, `{0}`).
- Dapper: use parâmetros (`@nome`), nunca interpolação na string de SQL.
- Prefira DTOs de entrada a entidades na assinatura do controlador (evita atribuição em massa).
- `[Authorize]` ausente pode ser decisão de arquitetura (gateway); a checagem **por registro** continua na API.
- `UseDeveloperExceptionPage` só dentro de `IsDevelopment()`.
- Segredos via Key Vault, App Configuration ou variáveis de ambiente; nunca em `appsettings*.json` versionado.

## 14. O que não apontar (falsos positivos comuns)

- Identificadores públicos (ID de cliente OAuth, *tenant*, chave pública de telemetria, URL de API) tratados como segredo.
- `bypassSecurityTrustResourceUrl` com URL constante da configuração.
- `{{ valor }}` em template Angular (já escapado).
- Concatenação de **número tipado** em filtro ou `IN` (`List<int>`), embora valha sugerir 🟢 a forma parametrizada.
- Falta de `[Authorize]` quando o projeto documenta que a autenticação é feita no gateway (aponte IDOR se houver).
- Dados de exemplo e *fixtures* evidentemente fictícios.
- "Poderia usar criptografia mais forte" sem dado sensível envolvido.
- Riscos já registrados e aceitos no `AGENTS.md`/ADR que o diff não agrava.

## 15. Calibragem em projeto legado

- **Vulnerabilidade pré-existente fora do diff:** não bloqueia o PR. Registre como achado pré-existente, sugira item de trabalho próprio e correção isolada com análise de impacto.
- **Diff que toca, copia ou estende o padrão vulnerável** (novo método no mesmo repositório que concatena SQL, novo filtro com texto concatenado): 🔴, mesmo que o projeto inteiro faça igual. Sugira a forma segura **para o código novo** e, se possível, o utilitário que poderá corrigir o restante depois.
- **Não exija refatoração de segurança ampla no PR de funcionalidade:** uma correção por vez, cada uma com seu PR e teste.
- **Mudanças de segurança não podem quebrar o sistema:** ao sugerir trocar CORS, cabeçalhos, validação de token ou formato de filtro, aponte quem pode ser afetado (consumidores, ambientes, sessões ativas).

---

## Perguntas úteis para o PR

- Um usuário mal-intencionado, enviando qualquer valor neste campo, consegue algo além do previsto?
- Se eu trocar o ID desta requisição pelo ID de outro registro, o servidor percebe?
- O servidor repete esta checagem, ou ela só existe no front?
- Este dado é realmente necessário aqui? Para onde ele vai (log, URL, telemetria, terceiros)?
- O que acontece se esta chamada falhar: o sistema nega ou libera?
- Este valor é segredo ou identificador público? Onde ele deveria morar?
- Este pacote novo é necessário, mantido e sem vulnerabilidade conhecida?

## Como apontar no parecer

```
🔴 [bloqueante] src/Infrastructure/Repositories/RepositoryPessoa.cs:55, 60
Injeção de SQL: o nome digitado pelo usuário é concatenado na consulta
(`LIKE '%{nome}%'`) e executado com `FromSqlRaw`. Um valor com aspas altera o SQL.
Sugestão: usar `FromSqlInterpolated` (ou parâmetro explícito) e montar o curinga no
valor: `$"... LIKE {"%" + nome + "%"}"`. O mesmo padrão em outros métodos fora do diff
pode virar um item separado.

🔴 [bloqueante] src/Api/Controllers/PedidoController.cs:48
Controle de acesso (IDOR): `ObterPorId(id)` devolve qualquer pedido pelo ID recebido,
sem conferir se pertence ao usuário do token. Trocar o ID na URL expõe pedidos de
outros clientes. Sugestão: filtrar pelo usuário autenticado no serviço ou no
repositório e devolver 404 quando não pertencer.

🟡 [importante] src/app/pedidos/pedido-filtro.service.ts:54
Filtro montado por concatenação: o texto digitado entra direto no cabeçalho de filtros
(`'"Value": "' + titulo + '"'`). Aspas e barras invertidas quebram o JSON e podem
alterar a consulta. Sugestão: montar o objeto e serializar com `JSON.stringify`.

🟡 [importante] src/app/core/interceptors/log.interceptor.ts:30
Dado pessoal em log: o interceptor passa a enviar o corpo das requisições com erro do
novo cadastro, que inclui CPF e e-mail, para a ferramenta de observabilidade.
Sugestão: remover ou mascarar esses campos antes de registrar.
```

---

## Referências

- OWASP Top 10 (edição 2021 e revisões posteriores): A01 Controle de acesso, A02 Falhas criptográficas, A03 Injeção, A04 Design inseguro, A05 Configuração, A06 Componentes vulneráveis, A07 Autenticação, A08 Integridade de software, A09 Registro e monitoramento, A10 SSRF.
- OWASP API Security Top 10 (2023): BOLA, autenticação, propriedade de objeto, consumo de recursos, BFLA, fluxos de negócio.
- OWASP ASVS e as *Cheat Sheets* (SQL Injection, XSS, CSRF, Secrets Management, Logging).
- MITRE CWE Top 25.
- Angular, guia oficial de segurança (sanitização e `DomSanitizer`).
- Microsoft, documentação de segurança do ASP.NET Core e do EF Core (consultas SQL cruas).
- Lei 13.709/2018 (LGPD): necessidade, minimização e segurança de dados pessoais.
