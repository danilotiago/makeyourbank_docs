---
tags:
  - data-modeling
  - concurrency
  - consistency
---

# Case 001: Your account balance should not be a column

!!! warning "Draft"
    This case is in progress. Skeleton only: the sections below are the questions to answer, not the answers.

!!! abstract "In one line"
    <TODO: uma frase. Problema + decisao. Essa linha vira o post.>

| | |
|---|---|
| **Date** | TODO |
| **Area** | Data, Concurrency |
| **Related ADRs** | ADR-0001 (to be written) |
| **Code** | TODO |

## Context

<!--
Perguntas para responder aqui:
- O que e o makeyourbank neste momento? Quantas contas, qual volume de transferencias por segundo voce esta assumindo?
- Como o saldo esta modelado hoje (a versao ingenua): accounts.balance como coluna mutavel, UPDATE accounts SET balance = balance - :amount.
- Por que essa modelagem e a que quase todo mundo escreve primeiro?
-->

## The problem

<!--
NAO escreva este trecho de cabeca. Faca quebrar primeiro.
- Suba dois clientes concorrentes transferindo da mesma conta.
- Use READ COMMITTED e um read-modify-write na aplicacao (SELECT balance; calcula; UPDATE balance = :novo).
- Rode N=500 transferencias concorrentes de 1 centavo e conte quanto sumiu.
- Cole aqui o numero real de lost updates e a linha de log.
-->

## Constraints and NFRs

<!--
- Dinheiro nao pode sumir nem ser criado: a soma de todos os lancamentos tem que fechar em zero, sempre.
- Toda mudanca de saldo precisa ser auditavel e reconstruivel (regulatorio).
- Requisicoes duplicadas (retry de rede) nao podem debitar duas vezes.
- Qual seu orcamento de latencia?
-->

## Options considered

<!--
A: coluna mutavel + UPDATE atomico (balance = balance - :amount) com CHECK (balance >= 0)
B: coluna mutavel + SELECT FOR UPDATE (lock pessimista)
C: coluna mutavel + versao/optimistic locking com retry
D: ledger de partida dobrada, saldo derivado da soma dos lancamentos
E: D + snapshot de saldo materializado (o que bancos de verdade fazem)
F: nao fazer nada

Para cada uma: o que ela resolve, o que ela NAO resolve, e quanto custa em latencia e complexidade operacional.
Dica: A resolve o lost update e nao resolve a auditoria. Esse contraste e o coracao do caso.
-->

## Decision

<!-- O que escolheu e por que as outras perderam. Diga explicitamente o que voce esta abrindo mao. -->

## How I proved it

<!--
Obrigatorio. Rode o mesmo teste de carga contra as duas modelagens.
- Antes: X lancamentos perdidos em N transferencias concorrentes.
- Depois: 0 perdidos, e a soma dos lancamentos fecha em zero.
- Custo: p50/p99 antes e depois, e quanto o ledger encareceu a leitura de saldo.
-->

## Consequences

<!--
Bom: auditoria de graca, historico imutavel, reconciliacao possivel.
Ruim e aceito: ler saldo passa a custar um agregado. Isso cria o proximo problema.
O que quebra em seguida: performance da leitura de saldo conforme a tabela de lancamentos cresce. E o gancho para o caso 002.
-->

## What I would do differently

<!-- Escreva depois de terminar, com honestidade. -->

## References

- Martin Kleppmann, *Designing Data-Intensive Applications*, ch. 7 (Transactions)
- Martin Fowler, [Accounting patterns](https://martinfowler.com/eaaDev/AccountingNarrative.html)
