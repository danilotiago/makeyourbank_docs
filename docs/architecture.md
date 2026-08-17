# Arquitetura

O desenho atual do sistema. Esta página é atualizada a cada caso que muda alguma coisa, e o motivo de cada mudança fica registrado no caso correspondente.

## O que o sistema faz

- Um cliente abre uma conta, que nasce com saldo zero
- Um cliente deposita dinheiro na própria conta
- Um cliente transfere dinheiro para outro cliente do mesmo banco
- Um cliente saca dinheiro da própria conta
- Um cliente consulta o próprio saldo

Saque e transferência recusam a operação quando o saldo é insuficiente. Essa checagem acontece no código da API, antes da escrita.

Não faz mais nada. Não existe liquidação com instituições externas, produto de crédito, verificação de identidade nem prevenção a fraude.

## O desenho

```mermaid
flowchart TB
    customer["Cliente<br/><i>pessoa</i>"]

    subgraph mkyb["makeyourbank"]
        spa["Web app<br/><i>Angular</i>"]
        api["API<br/><i>Java, Spring Boot</i><br/>instância única"]
        db[("Banco de dados<br/><i>PostgreSQL</i><br/>instância única, sem réplica")]
    end

    customer -->|HTTPS| spa
    spa -->|"REST / JSON"| api
    api -->|JDBC| db
```

Uma instância de cada coisa. Sem fila, sem cache, sem réplica, sem serviço auxiliar.

## O modelo de dados

Uma tabela relevante:

```
accounts(id, owner_name, balance_cents, created_at)
```

O saldo é uma coluna, alterada por leitura e escrita na aplicação. Não existe registro de movimentação, então o sistema sabe quanto a conta tem sem saber como ela chegou nesse valor.
