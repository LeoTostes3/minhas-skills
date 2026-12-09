# pente-fino

Skill do [Claude Code](https://docs.claude.com/en/docs/claude-code) para **revisão minuciosa de código em português**. Ela lê a US e o pull request, revisa o diff contra os critérios de aceite e as convenções do próprio projeto, e entrega um parecer com localização `arquivo:linha`, severidades, sugestões de correção na medida certa e uma decisão clara.

A skill **só lê**: não altera código, não mexe no board e não roda build nem testes. Ela só publica o parecer no PR quando você pede explicitamente, depois de entregá-lo na conversa.

---

## O que ela revisa

- **Correção da lógica:** casos de borda, nulos, datas e fusos, concorrência, coleções.
- **Segurança:** injeção, XSS, autorização no backend, acesso a registro de outro usuário (IDOR), segredos, dados pessoais (LGPD).
- **Testes:** se existem onde deveriam e se falhariam com o código errado.
- **Banco de dados:** consultas, transações, *scripts* de esquema idempotentes e compatíveis com produção.
- **Contratos de API e integrações:** compatibilidade com consumidores, versionamento, mensageria, ordem de publicação.
- **Desempenho, memória e concorrência:** N+1, paginação, recursos não liberados, estado compartilhado, *workers*.
- **Design e estilo:** arquitetura, SOLID, Clean Code, nomenclatura, code smells, antipadrões e Object Calisthenics (como sugestão).

**Stacks com guia próprio:** Angular, TypeScript, C#/.NET e CSS/Sass (com acessibilidade). Os guias transversais valem para qualquer linguagem.

**Princípios:** aponta só o que o diff introduz ou agrava (a dívida antiga vai para uma seção separada, fora da decisão); a convenção do projeto, lida de `AGENTS.md`, `CLAUDE.md` e `CONTRIBUTING`, prevalece sobre preferência pessoal; o rigor acompanha o risco da mudança.

---

## Instalação

A pente-fino faz parte do plugin `revisao-de-codigo` do marketplace [`minhas-skills`](../../../../README.md). Com o repositório clonado:

```bash
claude plugin marketplace add <pasta-do-repositorio>
claude plugin install revisao-de-codigo@minhas-skills
```

Reinicie o Claude Code. A skill aparece como `revisao-de-codigo:pente-fino`. Detalhes de clone, atualização e instalação direto pelo GitHub no README da raiz do repositório.

### Pré-requisitos

| Ferramenta | Para quê | Obrigatória? |
|---|---|---|
| `git` | Diff, histórico e `git blame` (separar o que é novo do que já existia) | Sim |
| [GitHub CLI](https://cli.github.com/) (`gh`), autenticada | Ler o PR, o diff, os comentários e o estado do CI | Para PRs no GitHub |
| [Azure CLI](https://learn.microsoft.com/cli/azure/) com a extensão `azure-devops` | Ler a US no Azure Boards (`az boards work-item show`) | Só se a US estiver no Azure Boards |

Sem acesso ao board, a skill pede que você cole o título e os critérios de aceite da US.

### Permissões

O `SKILL.md` declara apenas ferramentas de leitura: `Read`, `Grep`, `Glob`, `WebFetch` e os comandos `git fetch`, `git diff`, `git log`, `git show`, `git blame`, `gh pr view`, `gh pr diff`, `gh pr checks` e `az boards work-item show`. O `git fetch` só traz o commit do PR para leitura (`git show FETCH_HEAD:<arquivo>`); a skill nunca troca a branch nem altera a pasta de trabalho. A consulta à web serve só para documentação pública e avisos de segurança, sem enviar código ou nomes do projeto.

A publicação no PR (`gh api .../reviews`) fica de fora do `allowed-tools` de propósito: o Claude Code pede a sua permissão antes de publicar.

---

## Como usar

Peça a revisão em linguagem natural ou chame a skill pelo nome. Ela precisa da **US** e do **PR**: se o PR já cita a US (por exemplo `AB#4567` na descrição), ela usa essa; senão, pergunta antes de começar.

```text
/revisao-de-codigo:pente-fino revisar o PR https://github.com/<org>/<repo>/pull/123, US AB#4567
```

```text
Passa um pente-fino na branch feature/cadastro-cliente contra a develop.
A US é a 4567 do board.
```

```text
Segunda rodada de revisão do PR 123: o autor diz que corrigiu os apontamentos.
```

Também funciona para: caça a code smells e antipadrões numa mudança, auditoria rápida de segurança ou desempenho e segunda opinião antes de pedir a aprovação do time.

**Publicar no PR:** depois do parecer na conversa, peça "publica no PR". A skill publica uma única review, com o resumo e a decisão no corpo, cada apontamento como comentário na linha e o tipo da review seguindo a decisão (aprovar, comentar ou pedir mudanças). O passo a passo está em `assets/publicacao-no-pr.md`.

**Sem PR aberto:** informe a branch e a branch de destino. **Sem US:** a skill revisa pela descrição do PR e registra a ausência no parecer, sem inventar critérios.

---

## O parecer

O parecer segue o modelo de `assets/modelo-de-parecer.md`: identificação, conferência PR × US, resumo com contagem por severidade, pontos positivos, comentários do mais grave ao mais leve, publicação e dependências, o que não foi verificado, achados pré-existentes e a decisão.

| Rótulo | Significado |
|---|---|
| 🔴 `[bloqueante]` | Deve ser corrigido antes do merge |
| 🟡 `[importante]` | Deveria ser corrigido |
| 🟢 `[nit]` | Opcional |
| 💡 `[sugestão]` | Alternativa a considerar |
| 📚 `[aprendizado]` | Comentário educativo, sem ação |
| 🎉 `[elogio]` | Algo bem feito |

**Decisão:** algum 🔴 ou critério de aceite não atendido leva a 🔄 **pedir mudanças**; só 🟡 leva a 💬 **comentar** (ou 🔄 quando afeta dado, regra de negócio ou outro sistema); o restante leva a ✅ **aprovar**.

Exemplo de comentário:

```text
🟡 [importante] src/app/pedidos/pedido-lista.component.ts:48, 73
Resposta fora de ordem: cada mudança no filtro dispara uma nova consulta sem
cancelar a anterior; se a resposta antiga chegar depois, a lista mostra o
resultado errado. Sugestão: `switchMap` sobre o fluxo do filtro.
```

---

## Estrutura

```text
pente-fino/
├── SKILL.md                  # Regras, processo, severidades, mapa de guias, formato e decisão
├── README.md                 # Este arquivo
├── MANUTENCAO.md             # Guia para quem mantém a skill (não é lido na revisão)
├── assets/
│   ├── checklist-rapido.md   # Checklist de uma página, conferido em toda revisão
│   ├── modelo-de-parecer.md  # Modelo do parecer final
│   └── publicacao-no-pr.md   # Como publicar o parecer no PR, só quando o usuário pede
└── reference/                # Guias carregados sob demanda
    ├── angular.md, typescript.md, csharp-dotnet.md, css.md
    ├── seguranca.md, testes.md, banco-de-dados.md, contratos-de-api.md
    ├── tratamento-de-erros.md, concorrencia-e-assincronia.md
    ├── desempenho.md, memoria-e-gc.md, bugs-comuns.md, arquitetura.md
    └── code-smells.md, antipadroes.md, clean-code.md, nomenclatura.md, object-calisthenics.md
```

O `SKILL.md` é carregado sempre; os guias de `reference/` entram só quando o diff pede (a tabela "Como escolher os guias" liga cada sinal do diff ao guia certo). Isso mantém o contexto enxuto.

---

## Contribuindo

Antes de criar ou mudar um guia, uma severidade ou o `SKILL.md`, leia o [`MANUTENCAO.md`](MANUTENCAO.md): ele traz o molde dos guias, os lugares que precisam ficar sincronizados, a verificação de links e o registro das calibragens já decididas.

Regras de conteúdo em resumo: skill genérica, exemplos com nomes genéricos, texto próprio, português do Brasil e somente leitura (a publicação no PR só acontece a pedido).

---

## Limitações

- Não executa build nem testes: o que depende disso aparece em "Não verificado".
- A decisão é uma recomendação; a aprovação do PR continua sendo das pessoas do time.
- Guias específicos só para Angular, TypeScript, C#/.NET e CSS; em outras stacks valem os guias transversais e as convenções do projeto.
