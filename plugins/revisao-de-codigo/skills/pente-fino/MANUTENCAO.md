# Manutenção da skill pente-fino

Guia para **quem mantém** a skill. A skill não lê este arquivo durante uma revisão: ele não ocupa contexto e não muda o comportamento do parecer. Leia antes de criar, renomear ou reescrever um guia, mudar severidades ou alterar o `SKILL.md`.

---

## 1. Estrutura

| Caminho | Papel | Carregado na revisão? |
|---|---|---|
| `SKILL.md` | Regras, processo, severidades, calibragem, mapa de sinais, tabelas de guias, formato do parecer e decisão | Sempre |
| `reference/*.md` | Guias por tecnologia e transversais | Só os que o mapa de sinais indicar |
| `assets/checklist-rapido.md` | Checklist de uma página | Em toda revisão |
| `assets/modelo-de-parecer.md` | Modelo do parecer final | Na montagem do parecer |
| `assets/publicacao-no-pr.md` | Como publicar o parecer no PR (corpo, comentários nas linhas, tipo da review) | Só quando o usuário pede para publicar |
| `README.md` | Apresentação, instalação e uso, para pessoas | Nunca |
| `MANUTENCAO.md` | Este guia | Nunca |

---

## 2. Regras de conteúdo

- **Genérica:** a skill serve a qualquer projeto e cliente. Os repositórios usados como evidência são **base**, não destino: nada de regra que só vale para um projeto.
- **Exemplos com nomes genéricos** (`ServicoPedido`, `relatorio.component.ts`, `src/Workers/WorkerExportacao.cs`), nunca nomes de arquivos, classes, sistemas ou clientes reais.
- **Texto próprio:** skills de terceiros servem de inspiração de estrutura, nunca de texto copiado ou traduzido.
- **Português do Brasil**, com termos técnicos em inglês quando são o nome usual (*commit*, *worker*, `DbContext`); itálico para termo estrangeiro em prosa.
- **Somente leitura:** nada nos guias pode orientar a skill a alterar código, mudar o board ou rodar build e testes. Publicar o parecer no PR só acontece a pedido explícito do usuário e segue `assets/publicacao-no-pr.md`; nenhum guia pode orientar a publicar por conta própria, e o `allowed-tools` não inclui o comando de publicação, para que a permissão seja sempre pedida.
- **Evidência antes de regra:** item novo de catálogo nasce de um caso observado num repositório ou de referência reconhecida; contagens e exemplos reais ficam fora do guia (servem só para decidir a severidade).
- **Sem números que envelhecem:** não citar contagem de linhas, de guias ou de ocorrências em texto que a skill carrega.

---

## 3. Molde de um guia em `reference/`

Seguir esta ordem; omitir só o que não se aplica ao tema.

1. **Título e parágrafo de abertura:** o que o guia revisa, por que importa e as fontes (livros, documentação oficial).
2. **Regra de ouro:** a pergunta central do tema, em uma frase, mais "aponte apenas o que o diff introduz ou agrava".
3. **Temas vizinhos** ou tabela **"guia dono"**: o que fica em outro guia, para não duplicar.
4. **Resumo de severidade:** tabela 🔴 / 🟡 / 🟢 / 💡 com critérios concretos.
5. **Seção 0 — "Antes de apontar: descubra o projeto":** tabela *O que descobrir / Onde olhar / Por que muda o parecer*.
6. **Catálogo** em seções numeradas, com tabelas *Item / Procurar / Saída / Severidade* (severidade por item, com a condição que a faz subir).
7. **Notas por stack** (Angular, .NET), quando o tema muda de uma para outra.
8. **O que não apontar:** falsos positivos e estilo próprio do projeto.
9. **Calibragem em projeto legado:** como o tom muda em base antiga; o padrão ruim copiado é apontado no trecho novo, o legado vai para tarefa separada.
10. **Perguntas úteis para o PR.**
11. **Como apontar no parecer:** de dois a quatro exemplos no formato do parecer (`🟡 [importante] caminho:linha`, `Assunto:`, problema, risco, `Sugestão:`), com nomes genéricos.
12. **Referências.**

Tamanho de referência: entre 160 e 280 linhas. Acima disso, verificar se parte do conteúdo pertence a outro guia.

---

## 4. Ao criar, renomear ou remover um guia

As listas de guias aparecem em vários lugares e se desencontram com facilidade. Conferir todos:

- [ ] `SKILL.md` → tabela "Guias por tecnologia" ou "Guias transversais" (nome, caminho e temas principais)
- [ ] `SKILL.md` → tabela "Como escolher os guias" (sinal no diff → guia)
- [ ] `SKILL.md` → "Calibragem por tema", se o tema tem severidade própria
- [ ] `SKILL.md` → `description` do frontmatter, se o tema é novo: **tema ausente da descrição não aciona a skill**
- [ ] Remissões nos guias vizinhos ("Temas vizinhos", "guia dono", "ver `x.md`")
- [ ] `assets/checklist-rapido.md` → item ou seção que leve ao guia
- [ ] `assets/modelo-de-parecer.md`, se o tema pede seção própria no parecer
- [ ] `README.md` → "O que ela revisa" e a árvore de "Estrutura"
- [ ] Nenhum caminho quebrado:

```bash
# a partir da pasta da skill: plugins/revisao-de-codigo/skills/pente-fino
for f in $(grep -rhoE '(reference|assets)/[a-z-]+\.md' SKILL.md reference assets | sort -u); do
  [ -f "$f" ] || echo "FALTA $f"
done
for f in $(grep -rhoE '`[a-z-]+\.md`' reference | tr -d '`' | sort -u); do
  [ -f "reference/$f" ] || [ -f "$f" ] || echo "FALTA $f"
done
```

---

## 5. Ao mudar severidades ou a decisão

- A mesma situação precisa ter a **mesma severidade** no guia dono, na "Calibragem por tema" do `SKILL.md` e nos guias que a citam. Mudou num lugar, procurar nos outros (`grep` pelo nome do item).
- A tabela "Como escolher a decisão" do `SKILL.md`, a linha "Decisão" do modelo de parecer e o resumo da decisão no `README.md` devem continuar coerentes.
- Registrar a mudança na seção 7, com o motivo.

---

## 6. Antes de dar a manutenção por concluída

- [ ] Rodar a verificação de caminhos da seção 4
- [ ] Ler o `SKILL.md` de ponta a ponta procurando contradições com o que mudou (entradas, princípios, formato e decisão)
- [ ] Testar a skill num PR real e comparar o parecer com o modelo
- [ ] Atualizar a seção 7 se alguma calibragem mudou

---

## 7. Registro de calibragens

Decisões tomadas de propósito. Antes de mudar uma delas, ler o motivo.

| Decisão | Motivo |
|---|---|
| Apontar só o que o diff introduz ou agrava; dívida antiga vai para "Achados pré-existentes" e não conta na decisão | Revisão que cobra o legado inteiro trava a entrega e perde credibilidade |
| Exceção: em segurança, copiar um padrão vulnerável existente é achado do PR (🔴) | O PR espalha o risco; "já era assim" não reduz o impacto |
| Correção de bug sem teste é 🔴 só em área que já tem testes; nas demais é 🟡, e regra nova em área sem testes é 💡 | Em base sem cobertura, exigir teste como bloqueio trava tudo; onde há cobertura, o teste que reproduz o bug é barato e evita regressão |
| Object Calisthenics é 💡 por padrão e nunca bloqueia | São exercícios de disciplina, não regras de correção; só sobem para 🟡 com adoção escrita no projeto |
| Nomenclatura é 🟢, sobe para 🟡 só quando o nome engana ou há regra escrita | Preferência de nome não justifica retrabalho |
| Alocação, GC e desempenho sem medição ficam em 🟢 | Otimização sem evidência é palpite; sobe com medição, caminho quente ou N+1 |
| Código depende de esquema sem *script* ou migração no PR: 🔴 | Quebra na publicação, e o problema só aparece em produção |
| Contrato incompatível sem nova versão ou acordo com os consumidores: 🔴 | Quebra outro sistema, fora da vista do autor |
| Estado compartilhado sem proteção em regra de negócio e *worker* que para em silêncio: 🔴 | Falham só sob carga ou sem alerta; o teste não pega |
| Trava em memória para regra crítica com uma única instância: 💡 citando o que muda ao escalar | O risco é real só com mais de uma instância |
| Sem US, a revisão segue pela descrição do PR e registra "US não informada", sem inventar critérios | Critério inventado vira cobrança indevida |
| US citada na descrição do PR é usada sem perguntar, com a origem registrada no parecer | Perguntar o que o PR já informa só adiciona atrito; registrar a origem permite corrigir se for a US errada |
| A skill lê os arquivos do PR com `git fetch` + `git show FETCH_HEAD:<arquivo>`, nunca com `checkout` | `gh api` liberaria gravação no GitHub; `checkout` mexeria na pasta de quem pediu |
| Algum 🔴 ou critério de aceite não atendido → 🔄 pedir mudanças; só 🟡 → 💬 comentar, ou 🔄 quando afeta dado, regra de negócio ou outro sistema | Decisão previsível e justificada, em vez de depender do humor do revisor |
| Item não verificado não muda a decisão; vira ressalva na justificativa | A skill não executa build nem testes; a ressalva deixa isso claro sem bloquear por suposição |
| Formatação e lint só como 🟢, e só quando o projeto não tem ferramenta que rode | O que a ferramenta resolve não se aponta à mão |
| Identificadores públicos (ID de cliente OAuth, *tenant*, chave pública de telemetria) não são segredo | Tratá-los como segredo gera falso positivo e desvia a atenção dos segredos de verdade |
| Estilo próprio do projeto (verbos na rota, filtros em cabeçalho, versão por endpoint, `Assert` em vez de FluentAssertions) não é apontado | A convenção do projeto prevalece sobre a preferência do revisor |
