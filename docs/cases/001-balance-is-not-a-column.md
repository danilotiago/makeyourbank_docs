---
tags:
  - data-modeling
  - concurrency
  - consistency
---

# Caso 001: O saldo da sua conta não deveria ser uma coluna

!!! warning "Rascunho"
    Este caso está em andamento. Só o esqueleto: as seções abaixo são as perguntas a responder, não as respostas.

!!! abstract "Em uma linha"
    <TODO: uma frase. Problema + decisão. Essa linha vira o post.>

| | |
|---|---|
| **Data** | TODO |
| **Área** | Dados, Concorrência |
| **ADRs relacionados** | ADR-0001 (a escrever) |
| **Código** | TODO |

## Contexto

<!--
Perguntas para responder aqui:
- O que é o makeyourbank neste momento? Quantas contas, qual volume de transferências por segundo você está assumindo?
- Como o saldo está modelado hoje (a versão ingênua): accounts.balance como coluna mutável, UPDATE accounts SET balance = balance - :amount.
- Por que essa modelagem é a que quase todo mundo escreve primeiro?
-->

## O problema

<!--
NÃO escreva este trecho de cabeça. Faça quebrar primeiro.
- Suba dois clientes concorrentes transferindo da mesma conta.
- Use READ COMMITTED e um read-modify-write na aplicação (SELECT balance; calcula; UPDATE balance = :novo).
- Rode N=500 transferências concorrentes de 1 centavo e conte quanto sumiu.
- Cole aqui o número real de lost updates e a linha de log.
-->

## Restrições e requisitos não funcionais

<!--
- Dinheiro não pode sumir nem ser criado: a soma de todos os lançamentos tem que fechar em zero, sempre.
- Toda mudança de saldo precisa ser auditável e reconstruível (regulatório).
- Requisições duplicadas (retry de rede) não podem debitar duas vezes.
- Qual seu orçamento de latência?
-->

## Opções consideradas

<!--
A: coluna mutável + UPDATE atômico (balance = balance - :amount) com CHECK (balance >= 0)
B: coluna mutável + SELECT FOR UPDATE (lock pessimista)
C: coluna mutável + versão/optimistic locking com retry
D: ledger de partida dobrada, saldo derivado da soma dos lançamentos
E: D + snapshot de saldo materializado (o que bancos de verdade fazem)
F: não fazer nada

Para cada uma: o que ela resolve, o que ela NÃO resolve, e quanto custa em latência e complexidade operacional.
Dica: A resolve o lost update e não resolve a auditoria. Esse contraste é o coração do caso.
-->

## Decisão

<!-- O que escolheu e por que as outras perderam. Diga explicitamente do que você está abrindo mão. -->

## Como eu provei

<!--
Obrigatório. Rode o mesmo teste de carga contra as duas modelagens.
- Antes: X lançamentos perdidos em N transferências concorrentes.
- Depois: 0 perdidos, e a soma dos lançamentos fecha em zero.
- Custo: p50/p99 antes e depois, e quanto o ledger encareceu a leitura de saldo.
-->

## Consequências

<!--
Bom: auditoria de graça, histórico imutável, reconciliação possível.
Ruim e aceito: ler saldo passa a custar um agregado. Isso cria o próximo problema.
O que quebra em seguida: performance da leitura de saldo conforme a tabela de lançamentos cresce. É o gancho para o caso 002.
-->

## O que eu faria diferente

<!-- Escreva depois de terminar, com honestidade. -->

## Referências

- Martin Kleppmann, *Designing Data-Intensive Applications*, cap. 7 (Transactions)
- Martin Fowler, [Accounting patterns](https://martinfowler.com/eaaDev/AccountingNarrative.html)
