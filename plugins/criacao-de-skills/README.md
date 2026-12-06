# criacao-de-skills

Plugin do Claude Code para **criar, melhorar e testar skills**.

## Skills

| Skill | O que faz |
|---|---|
| [`skill-creator`](skills/skill-creator/SKILL.md) | Skill oficial da Anthropic (em inglês): entrevista para escrever uma skill nova, melhora uma existente, roda testes (evals) com e sem a skill, compara versões e ajusta a `description` para a skill ser acionada na hora certa |

## Origem da skill-creator

- Copiada **sem alterações** de [`anthropics/skills`](https://github.com/anthropics/skills/tree/main/skills/skill-creator), commit `c82f95bc9d46711013adb11f692bcd915f559ce0` (04/12/2026).
- Licença Apache 2.0, arquivo [`LICENSE.txt`](skills/skill-creator/LICENSE.txt) mantido na pasta.
- **Não edite** os arquivos dela: para atualizar, copie de novo a pasta oficial e troque o commit acima. Para adaptar ao seu jeito, crie uma skill própria.

## Pré-requisitos

- Python 3 para os scripts de teste e de relatório (`scripts/`, `eval-viewer/`).
- A parte de escrever a skill funciona sem Python.

## Instalação

```bash
claude plugin marketplace update claude-skills
claude plugin install criacao-de-skills@claude-skills
```

Ela aparece como `criacao-de-skills:skill-creator`. O Claude Code também pode trazer a mesma skill pelo plugin oficial (`anthropic-skills:skill-creator`); as duas convivem pelo prefixo.
