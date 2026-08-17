# Avaliação de modelos de IA

Como se mede se uma decisão tomada por um modelo está certa, e o que acontece quando ela está errada.

Um requisito não funcional comum diz "p99 abaixo de 200 ms". O equivalente para uma feature de IA diz "no conjunto de avaliação, no máximo X% de falso positivo, com custo médio por decisão abaixo de Y". Sem esse número não existe critério para subir a feature nem para detectar que ela regrediu.

| Feature | Métrica principal | Alvo | Conjunto de avaliação |
|---|---|---|---|

!!! info "Ainda vazio"
    Nenhuma feature de IA implementada. A primeira candidata é a triagem de fraude, e a spec de avaliação é escrita **antes** do código.

## O que toda spec de avaliação precisa ter

| # | Item | Por quê |
|---|---|---|
| E1 | Conjunto de avaliação versionado e congelado | Métrica sobre dado que muda não compara nada |
| E2 | Qual erro é mais caro, e quanto | Falso positivo bloqueia cliente legítimo; falso negativo deixa fraude passar. Os dois têm preço, e ele não é o mesmo |
| E3 | Custo e latência como métrica de primeira classe | Modelo no caminho da requisição é requisito não funcional, não feature |
| E4 | Comportamento no fracasso | O que o sistema faz quando o modelo está indisponível, lento ou inseguro |
| E5 | Rastro de auditoria | Toda decisão automatizada precisa ser explicável depois. Em domínio regulado isso não é opcional |

## O limite

<Onde o modelo não decide sozinho. Definir por escrito qual faixa vai para revisão humana é uma decisão de arquitetura, e ela pertence a um [ADR](../decisions/index.md).>
