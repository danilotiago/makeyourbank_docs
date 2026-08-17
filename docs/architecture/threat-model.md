# Modelo de ameaças

Quem ataca um banco, como, e o que o sistema faz a respeito.

Num banco, segurança não é uma camada adicionada no fim: ela é requisito funcional. A maior parte dos ataques relevantes não quebra criptografia, ela usa o sistema exatamente como ele foi desenhado.

| # | Ameaça | Vetor | Defesa | Status |
|---|---|---|---|---|
| T1 | Tomada de conta | Credencial vazada, SIM swap, engenharia social | | Não endereçado |
| T2 | Fraude de primeira parte | Titular legítimo contesta operação que ele mesmo fez | | Não endereçado |
| T3 | Débito duplicado por retry | Cliente reenvia requisição sem chave de idempotência | | Parcial |
| T4 | Corrida em saldo | Duas transferências simultâneas na mesma conta | | [Caso 001](../cases/001-balance-is-not-a-column.md) |
| T5 | Enumeração de contas | Resposta da API distingue conta inexistente de conta sem saldo | | Não endereçado |
| T6 | Vazamento de PII em log | Dado sensível impresso em log ou trace | | Não endereçado |

!!! info "Tabela viva"
    Esta tabela é preenchida conforme as capacidades existem. Ameaça listada e não endereçada é informação honesta; ameaça não listada é ponto cego.

## Fora do modelo

<O que este projeto explicitamente não defende: ataque físico, comprometimento do provedor de nuvem, insider com acesso administrativo. Dizer o que está fora é parte do modelo.>
