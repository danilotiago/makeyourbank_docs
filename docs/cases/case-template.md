---
tags:
  - template
---

# Caso NNN: <título curto, escrito como uma afirmação>

!!! abstract "Em uma linha"
    <O problema e a decisão, em uma única frase. Essa linha é o resumo do caso e é o que aparece no índice da home.>

| | |
|---|---|
| **Data** | AAAA-MM-DD |
| **Área** | Dados / Concorrência / Eventos / IA / Observabilidade / Segurança |
| **ADRs relacionados** | [ADR-000X](../decisions/index.md) |
| **Código** | link para o commit ou módulo em [makeyourbank_backend](https://github.com/danilotiago/makeyourbank_backend) que comprova |

## Contexto

<A situação dentro do makeyourbank. Dois ou três parágrafos, não mais. Quem são os atores, qual o volume, o que já existe. Mantenha concreto: números, não adjetivos.>

## O problema

<O que realmente quebra. Não "podemos ter uma condição de corrida", mas "sob N requisições concorrentes, X aconteceu, e esta é a linha de log". Se o problema não foi observado, ele precisa ser reproduzido antes de esta seção ser escrita.>

## Restrições e requisitos não funcionais

<O que você não tem permissão de mudar. Esta seção é onde a senioridade aparece: qualquer um projeta sem restrição.>

| Restrição | Por que existe |
|---|---|
| ex: corretude acima de disponibilidade em movimentação de dinheiro | regulatório e confiança |
| ex: p99 abaixo de 200 ms | orçamento de timeout do chamador |

## Opções consideradas

| Opção | Como funciona | Prós | Contras | Custo |
|---|---|---|---|---|
| A | | | | |
| B | | | | |
| C (não fazer nada) | | | | |

<Sempre inclua a opção "não fazer nada". Às vezes ela vence, e registrar isso importa tanto quanto registrar uma mudança.>

## Decisão

<O que você escolheu e, mais importante, **por que as outras perderam**. Um parágrafo. Depois diga explicitamente do que está abrindo mão.>

## Como eu provei

<A seção obrigatória. Um teste de carga, um benchmark, um p99 antes e depois, uma contagem de lost updates. Inclua o comando, a saída bruta e o gráfico se houver. Sem esta seção o caso é opinião.>

```
cole aqui o comando e a saída reais
```

| Métrica | Antes | Depois |
|---|---|---|
| | | |

## Consequências

**Bom**

- 

**Ruim, e aceito**

- 

**O que quebra em seguida**

- <Toda decisão cria o próximo problema. Nomeá-lo com antecedência é o jogo inteiro.>

## O que eu faria diferente

<O que se descobriu tarde demais. Erros de percurso entram aqui: eles são a parte do documento que não dá para reconstruir depois.>

## Referências

- 
