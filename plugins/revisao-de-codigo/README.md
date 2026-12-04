# revisao-de-codigo

Plugin do Claude Code com skills de **revisão de código em português**. As skills leem o pull request ou o diff, comparam a mudança com a US e com as convenções do próprio projeto e entregam um parecer com localização `arquivo:linha`, severidades e uma decisão clara. São somente leitura: não alteram código nem publicam comentários.

## Skills

| Skill | O que faz |
|---|---|
| [`pente-fino`](skills/pente-fino/README.md) | Revisão minuciosa de PRs, diffs e branches: lógica, segurança, testes, banco de dados, contratos de API, desempenho, concorrência e design, com guias para Angular, TypeScript, C#/.NET e CSS |

## Instalação

```bash
claude plugin marketplace add LeoTostes3/claude-skills
claude plugin install revisao-de-codigo@claude-skills
```

Instruções completas no [README da raiz](../../README.md).
