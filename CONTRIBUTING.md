# Contribuindo

Regras comuns a todas as skills deste repositório. Cada skill pode ter regras próprias num `MANUTENCAO.md` dentro da sua pasta; quando houver, elas valem junto com estas.

---

## 1. Onde editar

- **O repositório é a fonte.** Edite aqui e reinstale ou atualize o plugin; não edite a cópia instalada pelo Claude Code.
- **Para testar uma mudança** antes de publicar: `claude plugin marketplace update claude-skills` (marketplace registrado pela pasta local) e `claude plugin update <plugin>@claude-skills`, depois reinicie o Claude Code.

---

## 2. Criar uma skill

1. Escolher o plugin pelo tema. Se nenhum servir, criar um plugin novo (seção 3).
2. Criar `plugins/<plugin>/skills/<skill>/SKILL.md` com o frontmatter:
   - `name`: kebab-case, igual ao nome da pasta;
   - `description`: o que a skill faz **e quando usar**, com as palavras que o usuário diria. Tema ausente da descrição não aciona a skill;
   - `allowed-tools`: só o necessário; skills de análise ficam em ferramentas de leitura.
3. Manter o `SKILL.md` enxuto e levar o detalhe para arquivos carregados sob demanda (`reference/`, `assets/`, `scripts/`), indicando no `SKILL.md` quando ler cada um.
4. Criar o `README.md` da skill (o que faz, pré-requisitos, como usar, estrutura, limitações).
5. Se a skill tem regras de manutenção próprias (molde de guias, calibragens), registrá-las num `MANUTENCAO.md`.
6. Acrescentar a skill na tabela "Plugins e skills" do `README.md` da raiz.
7. Subir a versão do plugin (seção 4).

---

## 3. Criar um plugin

1. Criar `plugins/<plugin>/.claude-plugin/plugin.json` com `name`, `description`, `version` (`1.0.0`) e `author`.
2. Registrar o plugin em `.claude-plugin/marketplace.json` (`name`, `source`, `description`).
3. Acrescentar os comandos de instalação no `README.md` da raiz.

Agrupar por tema (revisão de código, documentação, planejamento…), não um plugin por skill.

---

## 4. Versionamento

- Cada plugin tem sua versão [SemVer](https://semver.org/lang/pt-BR/) no `plugin.json`:
  - **MAJOR:** skill removida ou renomeada, mudança que altera o resultado de forma incompatível (formato de saída, entradas obrigatórias);
  - **MINOR:** skill nova, guia novo, regra nova;
  - **PATCH:** correção de texto, de link ou de calibragem pontual.
- A cada versão publicada, criar a tag `<plugin>-v<versão>` (por exemplo `revisao-de-codigo-v1.1.0`).

---

## 5. Commits e branches

- Conventional Commits, **texto em português e escopo com o nome da skill ou do plugin**:
  - `feat(pente-fino): adicionar guia de concorrência`
  - `fix(pente-fino): corrigir severidade de script ausente`
  - `chore(revisao-de-codigo): subir versão para 1.1.0`
  - `docs(repo): atualizar instalação no README`
- Tipos: `feat`, `fix`, `docs`, `refactor`, `chore`, `test`, `style`, `perf`.
- Mudança grande em branch `feature/<descricao>` ou `bugfix/<descricao>`, com PR para `main`.

---

## 6. Regras de conteúdo

- **Nunca versionar segredos**: tokens, senhas, chaves, `.env`, `.npmrc` com credencial.
- **Sem dados de terceiros**: nada de nomes de clientes, sistemas internos, pessoas ou trechos de código de projetos de trabalho. Exemplos usam nomes genéricos.
- **Texto próprio**: skills de terceiros servem de inspiração, nunca de texto copiado ou traduzido.
  - **Exceção, skill de terceiros inteira:** pode entrar uma cópia **sem nenhuma alteração** de uma skill de terceiros cuja licença permita (por exemplo Apache 2.0 ou MIT), mantendo o arquivo de licença original na pasta e registrando no `README.md` do plugin o repositório e o commit de origem. Não edite a cópia: para atualizar, copie de novo a pasta oficial; para adaptar, crie uma skill própria.
- **Visibilidade**: o repositório começa privado. Antes de torná-lo público, revisar cada skill quanto a conteúdo específico de trabalho.
