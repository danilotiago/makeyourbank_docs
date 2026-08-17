# Contratos de dados

Os eventos que o makeyourbank publica e as garantias que ele dá sobre eles.

Num sistema orientado a eventos, o esquema do evento é a API. Mudá-lo sem contrato quebra consumidores que ninguém lembrava que existiam.

| Evento | Produtor | Versão | Compatibilidade |
|---|---|---|---|

!!! info "Ainda vazio"
    Nenhum evento publicado. Esta seção nasce quando o ledger começar a emitir eventos de lançamento e houver mais de um consumidor.

## Garantias

| # | Garantia | O que significa na prática |
|---|---|---|
| C1 | **Compatibilidade retroativa por padrão** | Campo novo é opcional; campo existente nunca muda de tipo nem some sem deprecação anunciada |
| C2 | **Chave de particionamento estável** | A ordem por conta é preservada; entre contas não há garantia de ordem |
| C3 | **Entrega ao menos uma vez** | O consumidor precisa ser idempotente. Exactly-once não é oferecido, e o motivo está documentado |
| C4 | **Evento é fato, não comando** | Nome no passado, sem instrução ao consumidor sobre o que fazer |

## Como um esquema muda

<Etapas para evoluir um evento sem quebrar consumidor: adicionar, migrar consumidores, deprecar, remover. Quanto tempo cada fase dura e quem confirma que ninguém mais lê o campo antigo.>
