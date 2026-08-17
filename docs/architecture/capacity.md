# Plano de capacidade

Quanto o sistema precisa aguentar, e o que quebra primeiro quando esse número dobra.

Este documento existe para que decisões de arquitetura sejam dirigidas por número calculado, e não por instinto. "Vamos precisar de sharding" é opinião; "com 5k escritas por segundo o nó satura em 40% de CPU" é uma restrição.

## Premissas de volume

| Dimensão | Hoje | Alvo do exercício | Origem da estimativa |
|---|---|---|---|
| Contas ativas | | | |
| Transferências por segundo (pico) | | | |
| Leituras de saldo por segundo | | | |
| Lançamentos gerados por dia | | | |
| Retenção obrigatória | | | |

!!! info "Ainda não calculado"
    As estimativas entram quando o ledger existir e houver o que medir. Estimativa sem medição para calibrá-la é chute com casas decimais.

## Derivações

<Storage por ano, banda, tamanho de índice, custo por operação. Mostre a conta, não só o resultado: a conta é o que pode ser conferido.>

## O que satura primeiro

| Recurso | Limite estimado | Sinal de que chegou perto | Resposta planejada |
|---|---|---|---|

## O que este plano decide NÃO fazer

<Onde a complexidade não se paga no volume alvo. Dizer "aqui não faria sharding, porque a réplica resolve e sharding traz custo operacional que este volume não justifica" é uma decisão, e ela pertence a este documento.>
