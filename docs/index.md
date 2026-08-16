---
hide:
  - navigation
---

# makeyourbank

**Um banco de varejo fictício, documentado como se fosse real.**

O makeyourbank simula o núcleo do que um banco faz: abrir contas, mover dinheiro entre elas, liquidar transferências com sistemas externos e defender a plataforma contra fraude. O sistema é pequeno de propósito. A documentação não é.

Este site é o registro de engenharia do projeto: as decisões tomadas, as alternativas descartadas, os problemas que apareceram e quanto custou resolver cada um.

Duas regras governam o que entra aqui:

1. **O documento é a entrega. O código é a evidência.** Toda decisão registrada aponta para o commit que a implementa.
2. **Nada é publicado sem medição.** Um caso sem número medido não está terminado.

---

## Casos

| # | Problema | Decisão | Área | Status |
|---|---|---|---|---|
| [001](cases/001-balance-is-not-a-column.md) | Transferências concorrentes na mesma conta perdem dinheiro em silêncio sob carga | Ledger de partida dobrada, saldo derivado de lançamentos imutáveis | Dados, Concorrência | Rascunho |

<!-- Uma linha por caso, mais novo em cima. Mantenha o "Problema" em UMA frase. -->

[Todos os casos](cases/index.md){ .md-button } [Log de decisões](decisions/index.md){ .md-button } [Arquitetura](architecture/index.md){ .md-button }

---

## Como ler este site

| Seção | O que tem nela |
|---|---|
| **[Casos](cases/index.md)** | Formato longo. Um problema de engenharia por caso: contexto, restrições, opções, decisão, resultado medido e o que faríamos diferente. |
| **[Decisões](decisions/index.md)** | Formato curto. Cada decisão de arquitetura como um ADR, em um log cronológico, incluindo as que foram revertidas. |
| **[Arquitetura](architecture/index.md)** | O sistema em si: diagrama de contexto, bounded contexts, requisitos não funcionais. |
| **[Tags](tags.md)** | Corta tudo na transversal: concorrência, consistência, orientação a eventos, IA, observabilidade, segurança. |

!!! note "Sobre a ficção"
    O makeyourbank não existe. Os problemas documentados aqui existem: vêm de sistemas de pagamento reais ou são reproduzidos deliberadamente em laboratório para serem observados. A empresa é inventada justamente para que os problemas possam ser discutidos abertamente, com código aberto e números publicados.

---

*Código: [backend](https://github.com/danilotiago/makeyourbank_backend) · [frontend](https://github.com/danilotiago/makeyourbank_frontend) · [docs](https://github.com/danilotiago/makeyourbank_docs) · [Sobre o projeto](about.md)*
