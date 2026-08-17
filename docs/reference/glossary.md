# Glossário

O vocabulário do domínio usado neste projeto. Termos entram aqui quando aparecem pela primeira vez em um caso ou decisão.

Um glossário não é enfeite: em domínio bancário, "saldo", "lançamento" e "liquidação" têm significado preciso, e discussão de arquitetura em que duas pessoas usam a mesma palavra para coisas diferentes termina em bug.

## A

**ACID**
: Conjunto de garantias de uma transação: atomicidade, consistência, isolamento e durabilidade. O que exatamente cada letra garante depende do nível de isolamento configurado, e essa diferença é fonte constante de erro.

## C

**Chargeback**
: Reversão de um pagamento iniciada por contestação do titular. Do ponto de vista do ledger, é uma nova operação e não a edição da operação original.

**Conciliação**
: Processo de conferir que dois registros independentes do mesmo fato concordam. Num banco é a checagem diária de que a soma dos lançamentos bate com o que os sistemas externos dizem ter liquidado.

## I

**Idempotência**
: Propriedade de uma operação que, repetida com a mesma entrada, produz o mesmo resultado sem efeito adicional. Em pagamentos não é otimização: retry de rede é normal, e sem idempotência ele vira débito duplicado.

## L

**Lançamento (entry)**
: Registro imutável de movimentação em uma conta. Nunca é editado nem apagado; correção se faz com um lançamento novo em sentido contrário.

**Ledger**
: O livro-razão. A fonte de verdade sobre movimentação de dinheiro, composta de lançamentos imutáveis.

**Liquidação (settlement)**
: Momento em que o dinheiro efetivamente muda de mãos entre instituições. Não coincide com o momento em que a transferência é autorizada, e essa diferença é a origem de boa parte da complexidade de pagamentos.

**Lost update**
: Perda de uma escrita quando duas transações leem o mesmo valor, calculam sobre ele e gravam de volta. Em saldo de conta, significa dinheiro que some sem erro registrado.

## P

**Partida dobrada (double-entry)**
: Técnica contábil em que toda movimentação gera pelo menos dois lançamentos de sinais opostos e soma zero. A garantia de que o dinheiro se conserva vira uma propriedade verificável do dado.

## S

**Saldo**
: Neste projeto, resultado derivado da soma dos lançamentos de uma conta, e não um valor armazenado. A razão está no [caso 001](../cases/001-balance-is-not-a-column.md).

!!! tip "Como este glossário cresce"
    Um termo entra quando é usado pela primeira vez em outro documento, com a definição que aquele documento assume. Definição escrita antes do uso costuma ser genérica e inútil.
