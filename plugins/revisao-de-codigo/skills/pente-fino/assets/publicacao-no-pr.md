# Publicação do parecer no PR

Ler só quando o usuário pede para publicar a revisão no PR. Sem esse pedido explícito, o parecer fica na conversa.

---

## 1. O que vai para o PR

Publicar **uma única review** por rodada, com duas partes.

### Corpo da review (obrigatório)

É o parecer resumido. Quem abre o PR precisa entender a revisão só pelo corpo, sem ler cada comentário:

```markdown
## Revisão: pente-fino

**US:** AB#<id> · **Decisão:** 💬 Comentar

<uma a três frases: a US está atendida? escopo extra? veredito geral>

**Contagem:** 🔴 0 · 🟡 1 · 🟢 3 · 💡 1

**Pontos positivos**
- 🎉 <específico, com arquivo>

**Ponto principal:** <o achado mais grave, em uma frase, com o arquivo onde está o comentário>

**Publicação:** <ordem entre sistemas, script de banco, configuração por ambiente; omitir se não houver>

**Não verificado:** <testes não executados, backend, ambiente>

**Achados pré-existentes (fora da decisão):** <omitir se não houver>
```

Em nova rodada do mesmo PR, incluir também "Pendências da revisão anterior" (resolvido, parcial ou pendente).

### Comentários nas linhas

- Um comentário por apontamento 🔴, 🟡, 🟢 ou 💡, com o mesmo texto do parecer: severidade e assunto em negrito na primeira linha, depois o motivo e a sugestão (com bloco de código quando a correção for pequena).
- Assuntos iguais do mesmo arquivo continuam num único comentário, ancorado na ocorrência principal e citando as outras linhas no texto.
- 📚 e 🎉 ficam no corpo, para não poluir a conversa do código.
- **Linha fora do diff:** a API recusa o comentário. Ancorar numa linha do diff relacionada, se houver; senão, levar o apontamento para o corpo com `arquivo:linha`.

---

## 2. Tipo da review

| Decisão do parecer | Evento |
|---|---|
| ✅ Aprovar | `APPROVE` |
| 💬 Comentar | `COMMENT` |
| 🔄 Pedir mudanças | `REQUEST_CHANGES` |

- Seguir a decisão do parecer. Se o usuário pedir outro tipo (por exemplo aprovar com 🟡 pendente), avisar a diferença e publicar só com a confirmação dele.
- `REQUEST_CHANGES` bloqueia o merge até a pessoa aprovar depois ou a review ser dispensada; `COMMENT` não bloqueia.

---

## 3. Passo a passo (GitHub)

1. **Conta certa:** se o `gh` tiver mais de uma conta, usar a que tem acesso ao repositório, sem trocar a conta ativa: `GH_TOKEN=$(gh auth token -u <conta>) gh ...`. Se o repositório não for encontrado, verificar a conta antes de concluir que ele não existe.
2. **Commit revisado ainda é o head:** `gh pr view <n> --json headRefOid`. Se mudou, avisar o usuário e oferecer nova rodada, sem publicar.
3. **Montar o JSON** num arquivo temporário, gravado em UTF-8 por um script (evita problemas de acentuação e de aspas no terminal):

   ```json
   {
     "commit_id": "<sha revisado>",
     "event": "COMMENT",
     "body": "<corpo da review>",
     "comments": [
       { "path": "src/app/relatorio/relatorio.component.ts", "line": 42, "side": "RIGHT", "body": "🟡 **[importante] ...**" },
       { "path": "src/app/relatorio/relatorio.component.ts", "start_line": 50, "line": 58, "side": "RIGHT", "body": "🟢 **[nit] ...**" }
     ]
   }
   ```

   `line` é o número da linha no arquivo na versão do PR; `start_line` + `line` marcam um trecho.
4. **Publicar:** `gh api -X POST repos/<org>/<repo>/pulls/<n>/reviews --input <arquivo.json>`.
5. **Conferir:** `gh api repos/<org>/<repo>/pulls/<n>/comments` e confirmar que todos os comentários foram publicados e que o corpo não está vazio.
6. **Devolver ao usuário** o link da review (`html_url`), a conta usada e a lista `arquivo:linha` dos comentários.

Se a API recusar algum comentário (422), nada é publicado: corrigir a âncora ou levar o apontamento para o corpo e tentar de novo, sem publicar em partes.

## 4. Outros provedores

Mesmo conteúdo e mesmas regras (corpo obrigatório, comentários nas linhas, tipo pela decisão), pela ferramenta do provedor. No Azure Repos, cada comentário de linha é uma *thread* com `filePath` e `rightFileStart`/`rightFileEnd`, o corpo vai numa *thread* geral e a decisão vira o voto do revisor (aprovar, aguardar o autor ou rejeitar).

## 5. O que publicar não autoriza

Resolver conversas, dispensar reviews de outras pessoas, fazer merge, alterar o board ou editar a descrição do PR.
