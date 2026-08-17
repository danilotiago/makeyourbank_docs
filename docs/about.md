---
hide:
  - navigation
---

# Sobre o projeto

## O que é o makeyourbank

Um banco de varejo fictício, construído para servir de laboratório de engenharia.

O sistema faz o mínimo que um banco faz: contas, depósito, transferência entre clientes e saque. A partir daí ele cresce, e cada aumento de exigência acaba quebrando alguma coisa que hoje funciona. Cada uma dessas quebras vira um caso documentado aqui.

## Por que ele existe

Sistemas financeiros são o melhor lugar para estudar concorrência, consistência, idempotência e auditoria, e o pior lugar para experimentar. Dinheiro de gente de verdade não é ambiente de teste.

Um banco fictício remove a restrição sem remover o problema. Aqui dá para forçar uma condição de corrida, quebrar a conservação do dinheiro ou derrubar um nó no meio de uma transferência, e depois olhar com calma o que aconteceu.

## Escopo

**Dentro:** contas e saldos, movimentação de dinheiro, idempotência, escala de escrita e leitura, observabilidade e resposta a incidente.

**Fora:** produtos de crédito, câmbio e investimento; conformidade regulatória real (as restrições aqui são simuladas, não certificadas); interface completa de cliente; qualquer dado de pessoa real.

## As regras da casa

- **A empresa é inventada. Os problemas não são.** Todo caso parte de um modo de falha real de sistemas de pagamento, reproduzido aqui para ser observado.
- **Nada é publicado sem medição.** Um caso que não termina com um número produzido pelo próprio projeto não está terminado.
- **Decisões revertidas permanecem registradas.** Um histórico em que tudo continua certo depois de um ano significa que nada foi arriscado.
- **Nenhuma organização real é descrita.** Nenhuma arquitetura, métrica ou incidente de empresa alguma aparece neste site.

## Os repositórios

| Repositório | O que é |
|---|---|
| [makeyourbank_docs](https://github.com/danilotiago/makeyourbank_docs) | Este site |
| [makeyourbank_backend](https://github.com/danilotiago/makeyourbank_backend) | O sistema |
| [makeyourbank_frontend](https://github.com/danilotiago/makeyourbank_frontend) | Interface |

---

*Mantido por [Danilo Tiago](https://www.linkedin.com/in/danilo-tiago-933254108/).*
