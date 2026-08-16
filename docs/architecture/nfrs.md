# Requisitos não funcionais

Todo caso precisa respeitá-los, ou dizer explicitamente qual deles está trocando e por quê.

| # | Requisito | Alvo | Por quê |
|---|---|---|---|
| N1 | **Dinheiro se conserva** | A soma de todos os lançamentos do ledger é sempre zero | Nada mais importa se isso falhar |
| N2 | **Toda mudança de saldo é auditável** | Qualquer saldo reconstruível a partir de lançamentos imutáveis, em qualquer ponto do tempo | Regulatório, e é o que torna incidentes sobrevivíveis |
| N3 | **Requisições duplicadas não movimentam dinheiro duas vezes** | A mesma chave de idempotência retorna o resultado original | Retry de rede não é excepcional, é normal |
| N4 | **Latência de leitura** | p99 abaixo de 200 ms para saldo e extrato | TODO: justificar com um orçamento real de timeout do chamador |
| N5 | **Corretude vence disponibilidade na escrita** | Recusar a transferência em vez de adivinhar | Um pagamento negado é um aborrecimento, um saldo errado é um incidente |

!!! warning "Isto são alegações até serem testadas"
    Um requisito não funcional sem um teste que falhe quando ele é violado é um desejo. Conforme cada um ganhar teste, referencie aqui.
