# Checklist rápido

Consulta de uma página. Detalhes nos guias de `reference/`.

Percorra só as seções que combinam com o diff e marque apenas o que o PR introduz ou agrava.

## Contexto e escopo
- [ ] US e PR informados e lidos
- [ ] PR entrega os critérios de aceite, sem escopo extra
- [ ] Regras do projeto lidas (AGENTS.md, CLAUDE.md, CONTRIBUTING)
- [ ] CI verde; PR de tamanho revisável (senão, sugerir divisão)
- [ ] Sem CI que rode build e testes: evidência de que o autor rodou os dois (no Angular, inclusive o build AOT)

## Lógica e bugs
- [ ] Nulos, listas vazias, limites e "não encontrado" tratados
- [ ] Datas, fusos e comparações corretas
- [ ] Sem condição de corrida, duplo envio ou estado compartilhado perigoso
- [ ] Paralelismo com limite; chamadas externas com *timeout*; *worker* que sobrevive a erro na rodada
- [ ] Recursos, assinaturas e temporizadores liberados

## Erros
- [ ] Sem `catch` vazio; causa original preservada
- [ ] Erro HTTP ou de integração não tratado como sucesso pela camada de acesso a dados; `subscribe`/promessa com caminho de erro
- [ ] Caminho de falha tem mensagem clara e estado de tela restaurado
- [ ] Log sem dados pessoais, tokens ou corpos inteiros
- [ ] Log no ponto de falha, com contexto útil (operação, ID) e nível certo, sem repetir o mesmo erro em cada camada

## Segurança
- [ ] Entrada validada; sem injeção ou XSS
- [ ] Autorização garantida no backend, não só na interface
- [ ] Registro acessado pelo ID confere se pertence a quem pede (IDOR)
- [ ] Dado pessoal na resposta, na URL ou na telemetria só quando necessário (LGPD)
- [ ] Sem segredo no código, na URL ou no log

## Configuração e ambientes
- [ ] Chave nova presente em todos os ambientes (`environment*.ts`, `appsettings.*.json`, App Configuration)
- [ ] Segredo no cofre (Key Vault ou equivalente), nunca em arquivo de configuração versionado

## Interface e frontend
- [ ] Sem `any` novo nem `!` para calar o compilador
- [ ] Estados de carregamento, vazio e erro tratados; botão desabilitado durante o envio
- [ ] Acessibilidade: rótulo nos campos, uso pelo teclado, foco no modal, contraste, informação além da cor
- [ ] Estilo sem vazamento: `::ng-deep` sem escopo, `!important` novo, seletor global

## Desempenho
- [ ] Sem consulta ou chamada dentro de laço (N+1)
- [ ] Dados paginados; sem trabalho repetido evidente
- [ ] Ganho alegado tem medição

## Design
- [ ] Responsabilidade no lugar certo (regra de negócio fora de componente e controlador); sem dependência circular
- [ ] Reaproveita utilitários existentes
- [ ] Padrão novo responde a uma dor real

## Code smells e antipadrões
- [ ] Método ou classe grande demais, lista de parâmetros longa
- [ ] Duplicação, números e textos mágicos, nomes enganosos
- [ ] God Object, Copy-Paste, Lava Flow introduzidos pelo diff

## Clean Code, nomes e memória
- [ ] Funções fazem uma coisa, com pouco aninhamento e poucos parâmetros
- [ ] Nomes revelam a intenção e não enganam; seguem a convenção do projeto
- [ ] Sem `IDisposable`, evento, assinatura ou temporizador esquecido
- [ ] Cache e coleções estáticas com limite
- [ ] Object Calisthenics só como 💡, salvo regra do projeto

## Testes
- [ ] Cobrem critérios de aceite e casos de borda
- [ ] Falhariam se o código estivesse errado (asserção no resultado, não só no *mock*)
- [ ] Correção de bug traz teste que reproduz o bug, em área já coberta
- [ ] Independentes de ordem, relógio e dados externos
- [ ] Sem `fit`/`fdescribe`/`Skip` esquecido; expectativa alterada tem justificativa na US

## Banco de dados
- [ ] Mudança de esquema acompanha migração ou *script* no PR, conforme o projeto
- [ ] *Script* idempotente e compatível com a versão em produção (expandir e contrair)
- [ ] Consultas parametrizadas, com `WHERE`/`JOIN` corretos e ordem determinística na paginação
- [ ] Filtro sem função na coluna indexada; "verificar e depois gravar" protegido contra concorrência

## Contratos de API e integrações
- [ ] Mudança incompatível tem nova versão ou acordo com todos os consumidores
- [ ] Consumidor chama a versão certa; filtros e paginação no formato do endpoint
- [ ] Mensagens toleram campos novos, são idempotentes e saem depois do *commit*
- [ ] Ordem de publicação (banco → backend → frontend) registrada no PR

## Documentação e dependências
- [ ] `README`, `CHANGELOG` ou `AGENTS.md` atualizados quando mudam configuração, *script*, regra do projeto ou comportamento visível
- [ ] Mudança incompatível e dependência de outro sistema registradas no PR
- [ ] Dependência nova ou atualizada sem vulnerabilidade conhecida (`npm audit`, `dotnet list package --vulnerable`)

## Parecer
- [ ] Todo comentário com `arquivo:linha` e sugestão
- [ ] Assuntos iguais agrupados por arquivo
- [ ] Elogio específico incluído
- [ ] Achados pré-existentes separados, fora da decisão
- [ ] Decisão coerente com as severidades e itens não verificados informados
