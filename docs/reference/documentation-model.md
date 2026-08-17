# Modelo de documentação

Este projeto trata documentação como parte do sistema, não como resumo dele. Cada tipo de documento responde uma pergunta diferente e é escrito em um momento diferente. Esta página descreve o modelo inteiro.

## O ciclo

```mermaid
flowchart LR
    prd["PRD<br/><i>por quê e para quem</i>"]
    rfc["RFC<br/><i>como, com opções</i>"]
    adr["ADR<br/><i>o que foi decidido</i>"]
    code["Código"]
    case["Caso<br/><i>o que aconteceu, medido</i>"]
    pm["Postmortem<br/><i>quando falhou</i>"]
    rb["Runbook<br/><i>como responder</i>"]

    prd --> rfc --> adr --> code --> case
    code --> pm --> rb
    pm -.-> adr
```

## Os documentos

| Documento | Tempo verbal | Responde | Muda depois? |
|---|---|---|---|
| [PRD](../proposals/prd-index.md) | Futuro | Por que fazer, para quem, como se mede sucesso | Sim, até ser aprovado |
| [RFC](../proposals/rfc-index.md) | Futuro | Como fazer, quais opções, o que não se sabe | Não depois de aceito. As perguntas em aberto permanecem |
| [ADR](../decisions/index.md) | Presente | O que foi escolhido e por que as outras perderam | Nunca. É substituído por outro ADR |
| [Caso](../cases/index.md) | Passado | O que aconteceu de verdade e quanto custou | Não. Erros de percurso ficam registrados |
| [Postmortem](../operations/postmortem-index.md) | Passado | O que falhou, por quê, o que muda | Não |
| [Runbook](../operations/runbook-index.md) | Imperativo | O que fazer quando acontecer de novo | Sim, sempre. É o único documento vivo da lista |

## Sempre vivos

Estes não pertencem a um momento: descrevem o estado atual e são atualizados quando o estado muda.

| Documento | O que descreve |
|---|---|
| [Contexto do sistema](../architecture/context.md) | Fronteiras e atores, em C4 |
| [Requisitos não funcionais](../architecture/nfrs.md) | As garantias que valem para tudo |
| [Plano de capacidade](../architecture/capacity.md) | Volume alvo e o que satura primeiro |
| [Contratos de dados](../architecture/data-contracts.md) | Eventos publicados e suas garantias |
| [Modelo de ameaças](../architecture/threat-model.md) | Vetores de ataque e defesas |
| [Avaliação de IA](../architecture/evals.md) | Como se mede uma decisão automatizada |
| [Glossário](glossary.md) | O vocabulário do domínio |

## Quando usar o quê

| Situação | Documentos |
|---|---|
| Decisão pequena e localizada | ADR |
| Mudança grande, com alternativas reais | RFC → ADR → Caso |
| Capacidade nova do banco | PRD → RFC → ADR → Caso |
| Algo quebrou | Postmortem → (ADR ou Runbook) |
| Investigação que gerou aprendizado, sem decidir nada | Caso |

Regra prática: **na dúvida, escreva o ADR.** Ele é o menor documento útil da lista, e um ADR curto vale mais que um RFC que nunca foi escrito.

## As três regras que valem para todos

1. **Restrição antes de solução.** Um documento que descreve o que foi feito sem dizer o que não podia ser mudado não deixou nada registrado. Qualquer um projeta sem restrição.
2. **Alternativa descartada é conteúdo.** Por que uma opção perdeu costuma ser mais útil que por que a outra ganhou.
3. **Documento sem medição é opinião.** Todo caso termina com um número produzido dentro do projeto.
