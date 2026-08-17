---
tags:
  - template
---

# RFC-NNN: <título, escrito como a mudança proposta>

| | |
|---|---|
| **Status** | Rascunho / Em revisão / Aceito / Rejeitado |
| **Data** | AAAA-MM-DD |
| **PRD de origem** | [PRD-NNN](prd-index.md) |
| **Vira o ADR** | [ADR-NNNN](../decisions/index.md) quando aceito |

## Resumo

<Três frases: o que muda, por quê, e qual o maior risco. Quem ler só isto precisa conseguir decidir se continua.>

## Contexto

<Como o sistema funciona hoje na área afetada. Fatos, não intenções. Aponte para o [diagrama de contexto](../architecture/context.md) e para os [NFRs](../architecture/nfrs.md) envolvidos.>

## O que força a mudança

<O gatilho concreto: um limite atingido, um modo de falha observado, uma capacidade nova do [PRD](prd-index.md). Se não há gatilho, provavelmente não há RFC.>

## Restrições

<O que não pode mudar. Compatibilidade, orçamento de latência, garantias de dinheiro, janela de migração.>

## Opções

### Opção A: <nome>

<Como funciona. O que custa. O que quebra.>

### Opção B: <nome>

### Opção C: não fazer nada

<Sempre presente. Qual o custo de conviver com o problema por mais seis meses.>

## Proposta

<Qual opção e por quê. Diga explicitamente o que está sendo trocado.>

## Plano de migração

<Como sair do estado atual sem parar o sistema. Etapas, ordem, ponto de não retorno e como voltar atrás se der errado. Se não dá para voltar atrás, diga isso em voz alta.>

## Como isso será verificado

<Que medição vai comprovar que funcionou, e qual seria o resultado que provaria o contrário. Definir isto antes de implementar é o que impede o resultado de ser interpretado depois.>

## Perguntas em aberto

<A seção mais importante deste documento. O que ainda não se sabe no momento em que ele foi escrito. **Não apague depois.**>

- 

## Consequências previstas

<O que fica mais difícil depois desta mudança, e qual problema novo ela cria.>
