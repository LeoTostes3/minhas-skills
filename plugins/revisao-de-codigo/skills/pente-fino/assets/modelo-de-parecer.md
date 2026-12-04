# Parecer de revisão

<!--
Como usar este modelo:
- Omitir as seções sem conteúdo, exceto Identificação, Resumo, Não verificado e Decisão.
- Todo comentário traz `arquivo:linha` (caminho relativo à raiz, linha do lado novo do diff).
- O mesmo assunto em várias linhas do mesmo arquivo vira um único comentário.
-->

## Identificação

- **US:** <número ou link> — <título> | <US não informada: conferência feita pela descrição do PR>
- **PR:** <link> — <título>
- **Autor / branch:** <autor> · `<origem>` → `<destino>`
- **CI:** <passou | falhou | não executou> · **Tamanho:** <n arquivos, ~n linhas>
- **Regras consideradas:** <AGENTS.md, CONTRIBUTING, …> · **Guias:** <seguranca.md, banco-de-dados.md, …>

## Pendências da revisão anterior

<Só em nova rodada de revisão do mesmo PR.>

| Item anterior | Situação | Observação |
|---|---|---|
| 🔴 `caminho/arquivo.ext:10` — <assunto> | ✅ resolvido / ⚠️ parcial / ❌ pendente | <o que mudou ou o que falta> |

## Conferência PR × US

| Critério de aceite | Situação | Observação |
|---|---|---|
| <critério 1> | ✅ atendido / ⚠️ parcial / ❌ não atendido | <onde está, ou o que falta> |

**Escopo extra (não pedido na US):** <nenhum | lista>
**Critérios sem teste:** <nenhum | lista>

<Sem US ou sem critérios de aceite: não inventar critérios; conferir o que a descrição do PR promete e registrar a ausência.>

## Resumo

**Achados:** 🔴 <n> · 🟡 <n> · 🟢 <n> · 💡 <n>

<2 a 4 frases: o que a mudança faz, veredito e preocupações principais.>

## Pontos positivos

- 🎉 `caminho/arquivo.ext:linha` — <o que ficou bom e por quê>

## Comentários

### 🔴 Bloqueantes

🔴 [bloqueante] `caminho/arquivo.ext:10, 25`
<Assunto>: <problema, risco concreto e cenário em que falha.>
Sugestão: <trecho corrigido, quando a correção é pequena e inequívoca>

```<linguagem>
<trecho corrigido>
```

### 🟡 Importantes

🟡 [importante] `caminho/arquivo.ext:40-52`
<Assunto>: <problema e motivo.> Sugestão: <direção a seguir, citando as alternativas, quando há mais de um caminho razoável>.

🟡 [importante] `caminho/outro-arquivo.ext:18`
<Assunto>: mesmo problema do comentário em `caminho/arquivo.ext:40-52`; aplicar a mesma correção.

### 🟢 Nits e 💡 sugestões

🟢 [nit] `caminho/arquivo.ext:7` — <Assunto>: <observação curta>.
💡 [sugestão] `caminho/arquivo.ext:60` — <Assunto>: <pergunta de design com prós e contras, quando é decisão do autor>.

### 📚 Aprendizado

📚 [aprendizado] `caminho/arquivo.ext:80` — <explicação breve, sem ação necessária>.

## Publicação e dependências

<Omitir se não houver. O que precisa acontecer fora do código para o PR funcionar.>

- **Banco:** <script a executar, por quem e antes de quê>
- **Ordem de publicação:** <banco → backend → frontend; sistemas envolvidos>
- **Configuração:** <chaves novas em cada ambiente; segredos no cofre>
- **Infraestrutura e gateway:** <rotas, filas, permissões novas>

## Não verificado

<O que não foi checado: testes não executados, build de produção, ambiente, endpoint de backend, etc.>

## Achados pré-existentes (fora do escopo do PR)

<Problemas que o diff não introduziu nem agravou; não contam para a decisão.>

- `caminho/arquivo.ext:linha` — <problema e risco>. Sugestão: tarefa separada <e, se houver, o item de trabalho>.

## Decisão

<✅ Aprovar | 💬 Comentar | 🔄 Pedir mudanças> — <justificativa em uma linha, coerente com a tabela "Como escolher a decisão" do SKILL.md>.
