# Casos

Um caso é um problema de engenharia levado até o fim: o que quebrou, o que eu não podia mudar, o que pesei, o que escolhi e quanto a escolha custou.

Os casos são publicados a cada duas semanas. Se um ciclo atrasar, o documento sai mesmo sem o código. O documento é a entrega.

## Por área

### Dinheiro e dados

| # | Caso | Tags |
|---|---|---|
| 001 | [Saldo não é uma coluna](001-balance-is-not-a-column.md) | `data-modeling` `concurrency` `consistency` |

### Concorrência e consistência

*A seguir: lost update sob transferências concorrentes, lock pessimista vs otimista, níveis de isolamento.*

### Orientação a eventos

*Planejado: transactional outbox, saga para transferência interbancária, exactly-once como mentira.*

### IA em domínio regulado

*Planejado: triagem de fraude com LLM no caminho da requisição, auditabilidade, custo por decisão como requisito não funcional.*

### Observabilidade e confiabilidade

*Planejado: SLOs para uma API de pagamentos, o que alertar, postmortems.*

---

## O formato de todo caso

Cada caso segue o mesmo modelo, de propósito. Estrutura fixa elimina a página em branco, e uma coleção que parece um sistema lê melhor que uma coleção que parece um blog.

[Ver o modelo](case-template.md)
