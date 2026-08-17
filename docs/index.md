---
hide:
  - navigation
---

# makeyourbank

**Um banco de varejo fictício, documentado como se fosse real.**

O makeyourbank simula o núcleo do que um banco faz: abrir contas, mover dinheiro entre elas, liquidar transferências com sistemas externos e defender a plataforma contra fraude.

Este site é o registro de engenharia do projeto: as decisões tomadas, as alternativas descartadas, os problemas que apareceram e quanto custou resolver cada um.

Duas regras governam o que entra aqui:

1. **O documento é a entrega. O código é a evidência.** Toda decisão registrada aponta para o commit que a implementa.
2. **Nada é publicado sem medição.** Um caso sem número medido não está terminado.

---

## Casos

| #                                           | Problema                                                                         | Decisão                                                            | Área                | Status   |
| ------------------------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------ | ------------------- | -------- |
| [001](cases/001-balance-is-not-a-column.md) | Transferências concorrentes na mesma conta perdem dinheiro em silêncio sob carga | Ledger de partida dobrada, saldo derivado de lançamentos imutáveis | Dados, Concorrência | Rascunho |

<!-- Uma linha por caso, mais novo em cima. Mantenha o "Problema" em UMA frase. -->

[Todos os casos](cases/index.md){ .md-button } [Log de decisões](decisions/index.md){ .md-button } [Arquitetura](architecture/index.md){ .md-button }

---

## Como ler este site

| Seção | O que tem nela |
| --- | --- |
| **[Propostas](proposals/index.md)** | O que vem antes da decisão: PRDs (por que fazer) e RFCs (como fazer, com as perguntas ainda em aberto). |
| **[Decisões](decisions/index.md)** | Cada decisão de arquitetura como um ADR, em um log cronológico, incluindo as que foram revertidas. |
| **[Casos](cases/index.md)** | Formato longo. Um problema de engenharia por caso: contexto, restrições, opções, decisão e resultado medido. |
| **[Operação](operations/index.md)** | Postmortems dos incidentes provocados em laboratório e os runbooks que nascem deles. |
| **[Arquitetura](architecture/index.md)** | O sistema em si: contexto C4, requisitos não funcionais, capacidade, migrações, contratos de dados e ameaças. |
| **[Referência](reference/index.md)** | Glossário do domínio e o modelo de documentação do projeto. |

!!! note "Sobre a ficção"
    O makeyourbank não existe. Os problemas documentados aqui existem: vêm de sistemas de pagamento reais ou são reproduzidos deliberadamente em laboratório para serem observados. A empresa é inventada justamente para que os problemas possam ser discutidos abertamente, com código aberto e números publicados.

---

_Código: [backend](https://github.com/danilotiago/makeyourbank_backend) · [frontend](https://github.com/danilotiago/makeyourbank_frontend) · [docs](https://github.com/danilotiago/makeyourbank_docs) · [Sobre o projeto](about.md)_
