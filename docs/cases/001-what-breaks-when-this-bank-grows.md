# Caso 001: O que quebra quando este banco crescer

!!! warning "Rascunho"
    Este caso está em andamento. As tabelas abaixo são um ponto de partida a confirmar contra o código.

!!! abstract "Em uma linha"
    <TODO: uma frase. O sistema funciona hoje, e o que exatamente deixa de funcionar quando crescer.>

## O ponto de partida

O makeyourbank está em operação: uma tela em Angular, uma API em Java, um Postgres. Cinco operações e uma instância de cada peça. Não existe documentação, diagrama nem teste automatizado.

A missão é fazer esse sistema crescer sem que nenhum centavo suma no caminho.

Antes de mexer em qualquer coisa era preciso saber o que existe hoje e o que deixa de funcionar quando o volume subir. Este caso registra as duas respostas. O desenho que saiu daí está em [arquitetura](../architecture.md), e é atualizado a cada mudança daqui em diante.

## O que aguenta hoje

<!--
Preencher com numeros reais depois de rodar o sistema:
- Quantas contas, quantas operacoes por dia, qual a latencia observada.
- O que voce mediu e como. Sem isso, "aguenta hoje" e opiniao.
-->

## O que quebra com escala

Nenhuma das escolhas abaixo é errada no volume de hoje. Todas foram razoáveis quando foram feitas e continuam razoáveis enquanto o sistema for pequeno. A tabela mostra em que ponto cada uma passa a cobrar.

| Escolha atual | Por que funciona hoje | O que quebra quando crescer |
|---|---|---|
| Saldo como coluna, lido e escrito pela aplicação | Leitura instantânea, código mínimo | Duas operações simultâneas na mesma conta se sobrescrevem, sem erro e sem log. Detalhe abaixo |
| Depósito e saque sem contraparte | Um `UPDATE`, nenhum conceito novo | Dinheiro aparece do nada no depósito e evapora no saque. Sem origem nem destino registrados, não há contra o que conferir o total do banco |
| Sem registro de movimentação, só o saldo | Esquema mínimo | Divergência descoberta depois é indepurável: não há como reconstruir o valor atual |
| Sem chave de idempotência | Menos código, menos estado | Retry de rede, que é comportamento normal de cliente, vira débito em duplicidade |
| Regra de saldo mínimo só no código da API | Existe um único serviço escrevendo no banco, então validar ali resolve | O banco de dados aceita qualquer saldo. Qualquer caminho de escrita novo, um script ou um job, passa por cima da regra sem esbarrar em nada |
| Transferência síncrona em uma transação | Atômica de graça, fácil de raciocinar | Prende conexão do banco e acopla a disponibilidade das duas contas |
| Instância única de API e banco | Sem coordenação, deploy trivial | Ponto único de falha e nenhum caminho de escala horizontal |
| Log em texto, sem correlação | Suficiente para uma instância | Incidente deixa de ser rastreável assim que houver mais de uma instância |

<!-- Confirme cada linha contra o codigo antes de publicar. Linha que voce nao verificou, tire. -->

### A corrida no saldo é o mais urgente da tabela

O saldo é lido do banco, calculado na aplicação e escrito de volta. Entre a leitura e a escrita cabe uma operação inteira, e a última escrita apaga a primeira.

| Duas operações ao mesmo tempo | O que acontece | Quem fica no prejuízo |
|---|---|---|
| Dois depósitos de 200 num saldo de 100 | As duas leem 100, as duas calculam 300, as duas gravam 300. Saldo final 300 em vez de 500 | O cliente |
| Dois saques de 100 num saldo de 100 | As duas veem saldo suficiente, as duas autorizam, a conta termina em zero. Saíram 200 | O banco |
| Duas transferências iguais de A para B | Depende do intercalamento: ou A é debitado uma vez só, ou B é creditado duas | Um dos dois lados |

O saque é o pior dos três, porque é o único que dá para provocar de propósito. Depósito e transferência erram por azar de temporização. Saque simultâneo é a forma clássica de gasto duplo, e um cliente que perceber isso repete à vontade.

**Esse defeito já existe hoje.** Com pouco tráfego, a janela entre a leitura e a escrita quase nunca é atingida e o problema fica dormente. Conforme o volume sobe, o que hoje é coincidência rara passa a acontecer todo dia.

A terceira linha da tabela é o que torna isso grave: sem registro de movimentação, ninguém consegue provar que o saldo divergiu, nem reconstruir o valor correto depois.


## O que não tem teste

<!--
A descoberta que costuma ser a mais dura de um levantamento: quantas dessas garantias
tem hoje um teste que falha quando elas sao violadas.
Numero concreto aqui. Ele e a medicao deste caso.
-->

## Os próximos passos

Os passos estão ordenados por risco ao dinheiro, e não pelo que é mais fácil ou mais incômodo de resolver.

| # | Passo | Por que agora |
|---|---|---|
| 1 | Impedir que dinheiro suma ou apareça do nada | Enquanto o sistema perde dinheiro em silêncio, fica impossível saber se uma melhoria funcionou ou se o defeito apenas mudou de lugar |
| 2 | Construir o instrumento de medição | Sem ele não dá para provar que uma correção realmente funcionou |
| 3 | Tornar a escrita segura sob concorrência | É o que a escala cobra primeiro |
| 4 | Idempotência e integridade | Retry e saque acima do saldo deixam de causar dano |
| 5 | Escala de leitura, assincronia, observabilidade | Nessa ordem, e só depois que a escrita for confiável |

**Por que não observabilidade primeiro:** instrumentar um sistema cuja corretude é desconhecida produz um painel bonito de um sistema errado.

**Por que não escalar primeiro:** escalar um sistema que perde escritas só multiplica a perda, e no volume atual a instância única ainda não é gargalo.

## O que eu faria diferente

<!-- Escreva depois de terminar, com honestidade. -->
