---
tags:
  - template
---

# Caso NNN: <título curto, escrito como uma afirmação>

!!! abstract "Em uma linha"
    <O problema e a decisão, em uma única frase. Essa linha é a que vai para o LinkedIn.>

| | |
|---|---|
| **Data** | AAAA-MM-DD |
| **Área** | Dados / Concorrência / Eventos / IA / Observabilidade / Segurança |
| **ADRs relacionados** | [ADR-000X](../decisions/index.md) |
| **Código** | link para o commit ou módulo em [makeyourbank_backend](https://github.com/danilotiago/makeyourbank_backend) que comprova |

## Contexto

<A situação dentro do makeyourbank. Dois ou três parágrafos, não mais. Quem são os atores, qual o volume, o que já existe. Mantenha concreto: números, não adjetivos.>

## O problema

<O que realmente quebra. Não "podemos ter uma condição de corrida", mas "sob N requisições concorrentes, X aconteceu, e esta é a linha de log". Se você não viu quebrar, vá fazer quebrar antes de escrever esta seção.>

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

<Sempre inclua a opção "não fazer nada". Às vezes ela vence, e dizer isso é um sinal forte.>

## Decisão

<O que você escolheu e, mais importante, **por que as outras perderam**. Um parágrafo. Depois diga explicitamente do que está abrindo mão.>

## Como eu provei

<A seção obrigatória. Um teste de carga, um benchmark, um p99 antes e depois, uma contagem de lost updates. Inclua o comando, a saída bruta e o gráfico se houver. É esta seção que separa isto de um resumo do blog de outra pessoa.>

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

<Escreva com honestidade. "Errei o nível de isolamento na primeira tentativa" é a frase mais crível que você pode publicar.>

## Referências

- 
