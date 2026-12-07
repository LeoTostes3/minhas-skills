# sabatina-me

Skill do [Claude Code](https://docs.claude.com/en/docs/claude-code) que **sabatina você sobre um plano, um design ou uma decisão** até vocês dois chegarem a um entendimento compartilhado. Em vez de sair executando a partir de um pedido vago, o Claude pergunta o que precisa ser decidido, recomenda uma resposta para cada pergunta e registra tudo numa ata antes de pôr a mão na massa.

Serve para qualquer assunto: arquitetura de software, escopo de uma feature, um programa de treinamento, uma decisão de carreira ou um projeto pessoal.

---

## Como funciona

1. **Rodada 0: o objetivo.** Três perguntas fixas: o que você quer decidir ou construir, como saber que ficou pronto e quais são as restrições. O que a conversa já respondeu é só confirmado.
2. **Árvore de decisões.** Cada decisão se abre nas decisões que dependem dela. A *fronteira* são as perguntas que já podem ser feitas sem adivinhar respostas que ainda não vieram.
3. **Rodadas de até 5 perguntas.** As decisões caras ou difíceis de desfazer vêm primeiro. Cada pergunta traz a resposta recomendada e o motivo, e um "sim" aceita a recomendação.
4. **Placar.** Toda rodada termina com o total de perguntas decididas, em aberto e estacionadas.
5. **Confronto.** Contradições com respostas anteriores são sempre apontadas, e as decisões de alto risco recebem um advogado do diabo (no máximo um por rodada).
6. **Fatos são do Claude, decisões são suas.** O que dá para descobrir lendo o projeto ou pesquisando, o Claude descobre sozinho, sem perguntar.
7. **Ata da Sabatina.** No fim, a skill entrega objetivo, decisões com justificativa, premissas provisórias, itens estacionados, riscos e próximos passos. Nada é executado antes de você responder "Ata aprovada".

---

## Instalação

A sabatina-me faz parte do plugin `planejamento` do marketplace [`minhas-skills`](../../../../README.md). Com o repositório clonado:

```bash
claude plugin marketplace add <pasta-do-repositorio>
claude plugin install planejamento@minhas-skills
```

Reinicie o Claude Code. A skill aparece como `planejamento:sabatina-me`.

### Permissões

O `SKILL.md` declara só ferramentas de leitura e pesquisa: `Read`, `Grep`, `Glob`, `WebFetch`, `WebSearch` e `Agent` (para mandar um subagente buscar um fato com o contexto limpo). Durante a sabatina a skill não altera nada.

---

## Como usar

Peça em linguagem natural ou chame a skill pelo nome:

```text
/planejamento:sabatina-me quero migrar a autenticação do sistema para OAuth
```

```text
Me sabatina sobre o plano de onboarding dos novos devs antes de eu montar o cronograma.
```

### Atalhos de resposta

| Resposta | Efeito |
|---|---|
| `sim`, `ok em tudo` | Aceita todas as recomendações da rodada |
| `Q2: B`, `Q3: <texto>` | Responde uma pergunta específica |
| `Q4 decide você` | Adota a recomendação como decisão |
| `não sei` | Estaciona a pergunta ou adota a recomendação como premissa provisória |
| `pula`, `depois` | Estaciona a pergunta |
| `chega`, `encerra` | Encerra e gera a Ata com o que já foi decidido |

### Exemplo de rodada

```text
## Rodada 2: a banca voltou

❓ **Q6** - **Armazenamento da sessão**: a sessão fica em cookie HttpOnly emitido pelo backend?

➡️ Sim. Evita expor o token ao JavaScript e simplifica o logout.

---

📊 **Placar:** 5 decididas · 3 em aberto · 1 estacionada
```

---

## Estrutura

```text
sabatina-me/
├── SKILL.md    # Regras, rodadas, atalhos, confronto e modelo da Ata
└── README.md   # Este arquivo
```

---

## Limitações

- A qualidade das recomendações depende do contexto disponível. Em temas sem nada para ler ou pesquisar, as recomendações partem só da conversa.
- A sabatina pode ser longa em planos grandes. Use `chega` para encerrar a qualquer momento com a Ata parcial.
- A skill não executa o plano por conta própria. Depois da Ata aprovada, a execução segue com as ferramentas normais do Claude Code.
