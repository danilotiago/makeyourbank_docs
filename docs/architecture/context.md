# Contexto do sistema

C4 nível 1. Atualizado sempre que um caso muda a fronteira.

```mermaid
flowchart TB
    customer["Cliente<br/><i>pessoa</i>"]
    ops["Analista de operações<br/><i>pessoa</i>"]

    subgraph mkyb["makeyourbank"]
        core["Core bancário<br/><i>ledger, contas, transferências</i>"]
    end

    scheme["Arranjo de pagamento<br/><i>sistema externo</i>"]
    bureau["Bureau de identidade / risco<br/><i>sistema externo</i>"]

    customer -->|"abre conta, movimenta dinheiro"| core
    ops -->|"revisa atividade sinalizada"| core
    core -->|"liquida transferências interbancárias"| scheme
    core -->|"verifica identidade"| bureau
```

!!! note "O nível 2 vem depois"
    O diagrama de contêineres só vale a pena quando existir mais de um contêiner. Agora existe um serviço e um banco, e um diagrama dizendo isso não acrescenta nada.
