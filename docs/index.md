---
hide:
  - navigation
---

# makeyourbank

**Um sistema de pagamentos de referência, construído como laboratório.**

Passei 12 anos construindo sistemas de pagamento, crédito e fraude no Santander, Itaú, MagaluBank (PIX) e Mercado Livre. Não posso publicar nada desse trabalho.

Então reconstruí os problemas em um lugar onde posso. makeyourbank é um banco fictício onde eu reproduzo as falhas que já encontrei em produção, mais aquelas sobre as quais li e quero ver com meus próprios olhos. Para cada uma, registro as restrições, as opções que pesei, o que escolhi e quanto isso custou.

Duas regras mantêm isso honesto:

1. **O documento é a entrega. O código é só a evidência.**
2. **Todo caso termina com um número que eu mesmo medi.**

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
| **[Casos](cases/index.md)** | Formato longo. Um problema de engenharia por caso: contexto, restrições, opções, decisão, resultado medido e o que eu faria diferente. |
| **[Decisões](decisions/index.md)** | Formato curto. Cada decisão de arquitetura como um ADR, em um log cronológico, incluindo as que eu depois reverti. |
| **[Arquitetura](architecture/index.md)** | O sistema em si: diagrama de contexto, bounded contexts, requisitos não funcionais. |
| **[Tags](tags.md)** | Corta tudo na transversal: concorrência, consistência, orientação a eventos, IA, observabilidade, segurança. |

!!! note "Por que um banco fictício"
    Tudo aqui é inventado no nível da *empresa* e real no nível do *problema*. Nenhum empregador meu aparece nestas páginas, e nenhum sistema deles é descrito. As falhas são reais; o banco não é. Veja [Sobre](about.md).

---

*Danilo Tiago, Engenheiro de Software Sênior. [LinkedIn](https://www.linkedin.com/in/danilo-tiago-933254108) · [Sobre este projeto](about.md) · Código: [backend](https://github.com/danilotiago/makeyourbank_backend) · [frontend](https://github.com/danilotiago/makeyourbank_frontend)*
