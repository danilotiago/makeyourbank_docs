# Casos

Um caso é um problema de engenharia do makeyourbank levado até o fim: o que quebrou, o que não podia ser mudado, quais opções foram pesadas, qual venceu e quanto a escolha custou.

Todo caso termina com uma medição feita dentro do próprio projeto. Enquanto essa medição não existe, o caso fica marcado como rascunho.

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

Todo caso segue o mesmo modelo, de propósito. Estrutura fixa elimina a página em branco e mantém as seções que costumam ser puladas, como restrições e alternativas descartadas.

[Ver o modelo](case-template.md)
