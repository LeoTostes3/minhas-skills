# claude-skills

Marketplace pessoal de **skills do [Claude Code](https://docs.claude.com/en/docs/claude-code)**, organizado em plugins por tema. Cada plugin agrupa skills relacionadas e é instalado e atualizado pelo próprio Claude Code.

---

## Plugins e skills

| Plugin | Skill | O que faz |
|---|---|---|
| `revisao-de-codigo` | [`pente-fino`](plugins/revisao-de-codigo/skills/pente-fino/README.md) | Revisão minuciosa de PRs, diffs e branches em português, contra a US e as convenções do projeto, com parecer por severidade e decisão clara |
| `criacao-de-skills` | [`skill-creator`](plugins/criacao-de-skills/README.md) | Skill oficial da Anthropic, copiada sem alterações: cria, melhora e testa skills e ajusta a `description` para a skill ser acionada na hora certa |

---

## Instalação

### 1. Clonar o repositório

```bash
# Linux/macOS
git clone https://github.com/LeoTostes3/claude-skills.git ~/claude-skills
```

```powershell
# Windows PowerShell
git clone https://github.com/LeoTostes3/claude-skills.git "$env:USERPROFILE\claude-skills"
```

### 2. Registrar o marketplace e instalar os plugins

```bash
claude plugin marketplace add ~/claude-skills
claude plugin install revisao-de-codigo@claude-skills
claude plugin install criacao-de-skills@claude-skills
```

```powershell
claude plugin marketplace add "$env:USERPROFILE\claude-skills"
claude plugin install revisao-de-codigo@claude-skills
claude plugin install criacao-de-skills@claude-skills
```

O marketplace também pode ser registrado direto pelo GitHub, sem clonar: `claude plugin marketplace add LeoTostes3/claude-skills` (o repositório é privado, então a conta do GitHub usada pelo `git` precisa ter acesso).

### 3. Reiniciar o Claude Code

As skills aparecem com o prefixo do plugin, por exemplo `revisao-de-codigo:pente-fino`.

### Atualização

```bash
cd ~/claude-skills && git pull
claude plugin update revisao-de-codigo@claude-skills
claude plugin update criacao-de-skills@claude-skills
```

---

## Estrutura

```text
claude-skills/
├── .claude-plugin/
│   └── marketplace.json          # lista os plugins do marketplace
├── README.md                     # este arquivo
├── CONTRIBUTING.md               # como criar skills e plugins, versionar e commitar
└── plugins/
    └── <plugin>/
        ├── .claude-plugin/
        │   └── plugin.json       # nome, descrição e versão do plugin
        └── skills/
            └── <skill>/
                ├── SKILL.md      # obrigatório: instruções da skill
                ├── README.md     # apresentação e uso, para pessoas
                └── ...           # reference/, assets/, scripts/, conforme a skill
```

---

## Contribuindo

Regras para criar uma skill ou um plugin, versionar e escrever commits: [`CONTRIBUTING.md`](CONTRIBUTING.md).
