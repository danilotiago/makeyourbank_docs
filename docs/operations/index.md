# Operação

O que acontece depois que o código está rodando.

| Tipo | Responde | Quando é escrito |
|---|---|---|
| [Postmortem](postmortem-index.md) | O que falhou, por quê, e o que muda por causa disso | Depois de um incidente |
| [Runbook](runbook-index.md) | Como responder quando acontecer de novo | Depois do primeiro postmortem sobre o assunto |

A ordem importa: runbook escrito antes do primeiro incidente é adivinhação. O postmortem descobre o que realmente precisa estar no runbook.

!!! note "Incidentes aqui são provocados"
    O makeyourbank não tem usuários, então não tem incidente espontâneo. As falhas documentadas nesta seção são induzidas em laboratório: um nó derrubado no meio de uma transferência, o banco de dados particionado, latência injetada. O objetivo é praticar a resposta, não simular drama.
