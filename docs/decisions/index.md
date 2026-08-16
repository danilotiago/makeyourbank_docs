# Log de decisões

Toda decisão de arquitetura do makeyourbank, na ordem em que foi tomada. Incluindo as que foram revertidas, que costumam ser as mais úteis.

Um ADR é curto de propósito: uma decisão, uma página, sem narrativa. O formato longo mora em [Casos](../cases/index.md).

| ADR | Data | Decisão | Status | Tags |
|---|---|---|---|---|
| 0001 | TODO | Saldo é derivado de um ledger imutável, não guardado como coluna mutável | Proposto | `data-modeling` |

**Valores de status:** `Proposto` · `Aceito` · `Descontinuado` · `Substituído pelo ADR-XXXX`

!!! tip "Por que manter as reversões"
    Um log em que toda decisão continua `Aceita` depois de um ano significa que ou nada foi aprendido ou nada foi arriscado. `Substituído pelo ADR-0014` com o motivo em uma linha é a entrada mais forte desta tabela.

[Modelo de ADR](adr-template.md)
