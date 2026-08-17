---
tags:
  - template
---

# Postmortem NNN: <o que quebrou, em uma frase>

| | |
|---|---|
| **Data do incidente** | AAAA-MM-DD |
| **Duração** | <do primeiro sintoma até a normalização> |
| **Impacto** | <o que ficou indisponível ou errado, em números> |
| **Induzido por** | <experimento de caos, teste de carga, ou observado> |

## Resumo

<Três frases. O que aconteceu, o que causou, o que mudou.>

## Linha do tempo

| Horário | O que aconteceu |
|---|---|
| | |

<Inclua o momento em que a falha começou **e** o momento em que ela foi percebida. A distância entre os dois costuma ser a descoberta mais valiosa do documento.>

## Impacto

<Quantas operações afetadas, quanto dinheiro em estado inconsistente, quanto tempo. Números, não adjetivos. Se o dinheiro fechou mesmo assim, diga: isso valida o [N1](../architecture/nfrs.md).>

## Causa

<A cadeia causal completa, não o primeiro culpado encontrado. "O timeout estava alto" é sintoma; por que estava alto é causa.>

## O que funcionou

<Seção obrigatória. Alguma defesa segurou. Saber qual evita removê-la depois por engano.>

## O que não funcionou

## Ações

| Ação | Tipo | Vira |
|---|---|---|
| | Correção / Detecção / Mitigação | ADR, RFC ou entrada de runbook |

<Ação sem dono e sem prazo não é ação, é desejo. Aqui elas viram documentos.>

## Perguntas que ficaram

- 
