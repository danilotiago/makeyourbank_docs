---
hide:
  - navigation
---

# Sobre o projeto

## O que é o makeyourbank

Um banco de varejo fictício, construído para servir de laboratório de engenharia.

O sistema implementa o núcleo do que um banco faz: um ledger de partida dobrada, contas, movimentação de dinheiro entre elas, liquidação com sistemas externos e verificação de identidade. Cada capacidade nova entra pelo mesmo caminho: um problema concreto, as opções pesadas, uma decisão registrada e uma medição que comprova.

## Por que ele existe

Sistemas financeiros são o melhor lugar para estudar concorrência, consistência, idempotência e auditoria, e o pior lugar para experimentar. Dinheiro de gente de verdade não é ambiente de teste.

Um banco fictício remove a restrição sem remover o problema. Aqui dá para forçar uma condição de corrida, quebrar a conservação do dinheiro, derrubar um nó no meio de uma transferência e observar exatamente o que acontece. O que num sistema real seria um incidente, aqui é um capítulo.

## Escopo

**Dentro:**

- Ledger de partida dobrada, contas e saldos
- Movimentação de dinheiro entre contas, com idempotência e reprocessamento
- Liquidação com arranjos de pagamento externos
- Prevenção a fraude ao longo do ciclo de vida da conta
- Observabilidade, SLOs e resposta a incidente

**Fora:**

- Produtos de crédito, câmbio e investimento
- Conformidade regulatória real: as restrições regulatórias são simuladas, não certificadas
- Interface completa de cliente
- Qualquer dado de pessoa real

## Como a documentação funciona

| Artefato | Quando é escrito | O que responde |
|---|---|---|
| [PRD](proposals/prd-index.md) | Antes de qualquer desenho | Por que fazer, para quem, como se mede sucesso |
| [RFC](proposals/rfc-index.md) | Antes de decidir | Como fazer, quais opções, o que ainda não se sabe |
| [ADR](decisions/index.md) | No momento da decisão | O que foi escolhido e por que as alternativas perderam |
| [Caso](cases/index.md) | Depois, com o resultado medido | O que quebrou, o que foi decidido e quanto custou |
| [Postmortem](operations/postmortem-index.md) | Depois de um incidente | O que falhou, por quê, e o que muda |
| [Runbook](operations/runbook-index.md) | Depois do primeiro postmortem | Como responder quando acontecer de novo |
| [Arquitetura](architecture/index.md) | Continuamente | Como o sistema está desenhado e sob quais restrições |

Nem todo trabalho passa pelos sete. O critério de quando usar cada um está no [modelo de documentação](reference/documentation-model.md).

## As regras da casa

- **A empresa é inventada. Os problemas não são.** Todo caso parte de um modo de falha real de sistemas de pagamento, reproduzido aqui para ser observado.
- **Nada é publicado sem medição.** Um caso que não termina com um número produzido pelo próprio projeto não está terminado.
- **Decisões revertidas permanecem no log.** Um registro em que tudo continua aceito depois de um ano significa que nada foi arriscado.
- **Nenhuma organização real é descrita.** Nenhuma arquitetura, métrica ou incidente de empresa alguma aparece neste site.

## Os repositórios

| Repositório | O que é |
|---|---|
| [makeyourbank_docs](https://github.com/danilotiago/makeyourbank_docs) | Este site: casos, ADRs, arquitetura, requisitos |
| [makeyourbank_backend](https://github.com/danilotiago/makeyourbank_backend) | O sistema: ledger, contas, transferências |
| [makeyourbank_frontend](https://github.com/danilotiago/makeyourbank_frontend) | Interface |

Todo caso aponta para o commit ou o módulo do backend que sustenta o que está escrito. Documento sem código que o comprove é opinião.

---

*Mantido por [Danilo Tiago](https://www.linkedin.com/in/danilo-tiago-933254108/).*
