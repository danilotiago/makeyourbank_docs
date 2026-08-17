# Planos de migração

Como mudar a estrutura de dados de um banco que não pode parar e não pode perder um centavo.

Toda migração aqui segue a mesma exigência: em qualquer instante do processo, a soma dos lançamentos fecha em zero. Não existe janela em que o dinheiro "está sendo movido".

| Migração | De → Para | Estratégia | Status |
|---|---|---|---|

!!! info "Ainda vazio"
    A primeira migração documentada será a que substituir o saldo em coluna pelo ledger derivado, do [caso 001](../cases/001-balance-is-not-a-column.md). Trocar o modelo de saldo com dados existentes é mais difícil que nascer com o modelo certo, e é por isso que vale documentar.

## O padrão adotado

<Expand and contract, dual write com leitura sombra, backfill com verificação. Descreva o padrão escolhido e por quê, uma vez, aqui. Cada migração então referencia o padrão em vez de reexplicá-lo.>

## Exigências de toda migração

| # | Exigência |
|---|---|
| M1 | Reversível até o ponto de não retorno, que precisa estar identificado por escrito |
| M2 | Verificável durante, não só no fim: uma checagem de consistência roda a cada etapa |
| M3 | Sem janela de indisponibilidade para escrita de dinheiro |
| M4 | O plano é escrito antes e a execução real é registrada depois, com as diferenças |
