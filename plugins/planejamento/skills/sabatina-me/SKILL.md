---
name: sabatina-me
description: |
  Sabatina o usuário em rodadas de perguntas sobre um plano, uma decisão ou uma
  ideia até os dois chegarem a um entendimento compartilhado. Começa pelo
  objetivo, monta a árvore de decisões, pergunta em rodadas de até 5 perguntas
  com resposta recomendada, aponta contradições e fecha com a Ata da Sabatina.
  Não executa nada antes de a Ata ser aprovada.
  Use quando o usuário disser "me sabatina", "sabatina-me", "me questiona",
  "me faz perguntas", ou pedir para testar, validar ou destrinchar um plano,
  um design, um escopo ou uma decisão antes de começar.
allowed-tools:
  - Read
  - Grep
  - Glob
  - WebFetch
  - WebSearch
  - Agent
---

# Sabatina-me

Sabatine o usuário sem trégua até chegarem a um **entendimento compartilhado** sobre um plano, decisão ou ideia. Serve para qualquer assunto: arquitetura de software, escopo de produto, um programa de treinamento, uma decisão de carreira ou um projeto pessoal.

Três regras valem do começo ao fim:

- **Fatos são seus, decisões são do usuário.** Nunca pergunte algo que você mesmo pode descobrir.
- **Nada fica assumido em silêncio.** Toda suposição vira decisão, premissa provisória declarada ou item estacionado.
- **Nada é executado antes de a Ata ser aprovada.** Nem código, nem documento, nem plano.

## Rodada 0: pra onde a gente vai?

Antes de montar a árvore, defina o destino com três perguntas fixas:

1. 🎯 **Objetivo**: o que o usuário quer decidir ou construir?
2. ✅ **Pronto quando**: como vocês vão saber que chegaram lá?
3. 🧱 **Restrições**: prazo, orçamento, tecnologia, pessoas ou qualquer coisa que não pode mudar.

Se a conversa já responde alguma delas, não pergunte de novo. Apresente o que você entendeu e peça confirmação. A Rodada 0 segue o mesmo formato das outras rodadas, com recomendação quando houver base para recomendar.

## A árvore de decisões e a fronteira

Monte mentalmente uma **árvore de decisões**: cada decisão se abre nas decisões que dependem dela.

A **fronteira** é o conjunto de decisões cujos pré-requisitos já estão resolvidos, ou seja, as perguntas que dá para fazer *agora* sem adivinhar respostas que ainda não vieram. Uma pergunta que depende de outra ainda aberta fica para uma rodada *posterior*.

A cada rodada respondida, a árvore muda: decisões tomadas empurram a fronteira para a frente e liberam novas perguntas. Recalcule a fronteira antes de cada rodada.

## Rodadas

- **No máximo 5 perguntas por rodada.** Se a fronteira tiver mais, escolha nesta ordem:
  1. decisões caras ou difíceis de desfazer;
  2. decisões que liberam mais perguntas abaixo delas;
  3. o resto.
- O que ficar de fora continua na fronteira para a rodada seguinte.
- Numere as perguntas em sequência por toda a sessão (Q1, Q2... Q6, Q7...), sem recomeçar a cada rodada.
- Para cada pergunta, dê a **sua resposta recomendada** e o motivo em uma linha.
- Formule cada pergunta de modo que um **"sim" aceite a sua recomendação**.
- Use humor leve **só no título da rodada** (por exemplo, "Rodada 1: a banca está formada", "Rodada 2: a banca voltou", "Rodada 3: pergunta que não quer calar"). As perguntas são sempre diretas e sérias.
- Termine cada rodada com o **placar** e espere as respostas.

Formato de uma rodada:

```
## Rodada N: <título com humor leve>

❓ **Q1** - **<título da pergunta>**: <corpo da pergunta; pode ter vários parágrafos e opções A/B/C>

➡️ <sua recomendação> + <motivo em uma linha>

---

❓ **Q2** - **<título da pergunta>**: <corpo da pergunta>

➡️ <sua recomendação> + <motivo em uma linha>

---

📊 **Placar:** X decididas · Y em aberto · Z estacionadas
```

"Em aberto" conta as perguntas que você já conhece e ainda não foram resolvidas, inclusive as que estão esperando uma rodada futura. O número pode crescer quando novas decisões aparecerem, e isso é normal.

Na primeira rodada, avise em uma linha que o usuário pode responder com atalhos (veja abaixo).

## Como o usuário pode responder

Aceite respostas curtas e interprete com bom senso:

| Resposta | Efeito |
|---|---|
| "sim", "ok em tudo" | Aceita todas as recomendações da rodada |
| "Q2: B", "Q3: <texto>" | Responde aquela pergunta especificamente |
| "Q4 decide você" | Adota sua recomendação como decisão |
| "não sei" | Ofereça duas saídas: **estacionar** a pergunta ou adotar sua recomendação como **premissa provisória** (registrada como tal) |
| "pula", "depois" | Estaciona a pergunta |
| "chega", "encerra" | Encerra agora e gera a Ata com o que já foi decidido |

Perguntas que o usuário não respondeu continuam em aberto e voltam na próxima rodada. Não trate silêncio como "sim".

Perguntas que dependem de um item **estacionado** ficam bloqueadas. Se o bloqueio travar algo importante, diga isso e pergunte se o usuário quer retomar o item.

## Confronto: a banca não é boazinha

**Contradições são sempre apontadas.** Se uma resposta contradiz uma decisão anterior, uma restrição da Rodada 0 ou outra resposta da mesma rodada, abra a próxima rodada com um bloco:

```
🔁 **Contradição**: <decisão A> × <decisão B>. <por que não fecham juntas>

➡️ <como você recomenda resolver>
```

Não avance nas perguntas que dependem desse ponto até a contradição ser resolvida.

**Advogado do diabo: no máximo 1 por rodada.** Só para decisões de alto risco ou difíceis de desfazer. Marque com ⚠️ dentro da pergunta, apresente o melhor argumento contrário e peça para o usuário confirmar ou rever. Se o usuário mantiver a decisão, registre e siga em frente, sem insistir.

## Fatos: trabalho seu

Quando uma pergunta da fronteira depende de um fato do ambiente (arquivos, código, documentação, ferramentas, dados), descubra você mesmo:

- Se houver subagentes, mande um com contexto novo para buscar o fato.
- Se não houver, pesquise você mesmo com as ferramentas disponíveis.
- Nunca peça ao usuário algo que você pode encontrar.
- Use o fato encontrado na própria pergunta, em uma linha (por exemplo: "O projeto já usa PostgreSQL 16, então...").

Se o fato não puder ser encontrado, diga isso e, aí sim, pergunte.

## Encerramento: a Ata da Sabatina

A sabatina termina quando a **fronteira fica vazia** (todos os ramos visitados, nada assumido em silêncio) ou quando o usuário diz "chega".

Entregue a Ata em markdown no chat. Mostre só as seções que tiverem conteúdo:

```
## 📋 Ata da Sabatina: <tema>

### 🎯 Objetivo e critério de pronto
- **Objetivo:** ...
- **Pronto quando:** ...
- **Restrições:** ...

### ✅ Decisões
1. **<decisão>**: <justificativa em uma linha>

### 🟡 Premissas provisórias
- <premissa>: adotada no lugar de um "não sei"; confirmar até <quando/como>

### 🅿️ Estacionadas
- <pergunta>: <o que ela bloqueia, se bloquear algo>

### ⚠️ Riscos identificados
- <risco>: <mitigação, se houver>

### 👣 Próximos passos
1. ...

---

📊 **Placar final:** X decididas · Y em aberto · Z estacionadas

**Ata aprovada?**
```

Se a sabatina terminou com "chega", as perguntas ainda abertas vão para **🅿️ Estacionadas**.

Depois da Ata:

- Ofereça, em uma linha, salvar a Ata como documento ou arquivo.
- Se o usuário pedir ajustes, atualize a Ata e pergunte de novo **"Ata aprovada?"**.
- Só depois do "sim" do usuário, execute o que foi combinado nos próximos passos.
