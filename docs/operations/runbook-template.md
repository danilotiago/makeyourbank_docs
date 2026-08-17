---
tags:
  - template
---

# Runbook: <situação, não componente>

<O título é o sintoma que a pessoa está vendo, não o nome do serviço. Quem abre este documento sabe o que está acontecendo, não onde está.>

| | |
|---|---|
| **Use quando** | <o sintoma observável que dispara este procedimento> |
| **Não use quando** | <o sintoma parecido que exige outro runbook> |
| **Origem** | [Postmortem NNN](postmortem-index.md) |
| **Última revisão** | AAAA-MM-DD |

## Confirme primeiro

<Como ter certeza de que é este problema antes de agir. Passo obrigatório: metade dos incidentes piora porque alguém aplicou o procedimento errado com confiança.>

```
comando de diagnóstico
```

## Contenha

<O que fazer para parar o sangramento, mesmo sem entender a causa. Prioridade é a garantia de dinheiro: na dúvida, recusar a operação é preferível a processá-la errado.>

## Diagnostique

| Sintoma | Provável causa | Onde olhar |
|---|---|---|
| | | |

## Resolva

<Passos numerados, no imperativo, com comando copiável em cada um. Marque o ponto de não retorno.>

## Verifique

<Como saber que acabou. Não "os erros pararam", mas a checagem específica: o dinheiro fecha? a fila drenou? o p99 voltou?>

## Se nada funcionar

<A quem escalar, o que preservar antes de reiniciar qualquer coisa e quais evidências o postmortem vai precisar.>
