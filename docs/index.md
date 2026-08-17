---
hide:
  - navigation
---

# makeyourbank

**Um banco de varejo fictício, documentado como se fosse real.**

O makeyourbank hoje é pequeno: uma tela, um serviço, um banco de dados. Clientes abrem conta, depositam, transferem entre si, sacam e consultam o saldo. Para o volume atual o sistema dá conta.

Este site registra o trabalho de fazer esse sistema crescer e o que cada aumento de exigência custou. Ficam aqui as decisões tomadas, as alternativas que foram descartadas e o que quebrou no caminho.

Duas regras governam o que entra aqui:

1. **O documento é a entrega. O código é a evidência.**
2. **Nada é publicado sem medição.**

---

## Casos

| # | Caso | O que registra |
|---|---|---|
| [001](cases/001-what-breaks-when-this-bank-grows.md) | O que quebra quando este banco crescer | A arquitetura atual, o que ela aguenta e o que passa a ser problema com escala |

---

!!! note "Sobre a ficção"
    O makeyourbank não existe. Os problemas documentados aqui existem: vêm de sistemas de pagamento reais ou são reproduzidos deliberadamente para serem observados. A empresa é inventada justamente para que os problemas possam ser discutidos abertamente, com código aberto e números publicados.

*[Arquitetura](architecture.md) · [Sobre o projeto](about.md) · Código: [backend](https://github.com/danilotiago/makeyourbank_backend) · [frontend](https://github.com/danilotiago/makeyourbank_frontend)*
