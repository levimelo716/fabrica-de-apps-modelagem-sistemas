# 03 | FilaFácil - Casos de uso

Representação didática de casos de uso UML por Mermaid (atores, associações e limite do sistema).

```mermaid
flowchart LR
    P[Paciente]
    A[Administrador / Recepcionista]

    subgraph Sistema["FilaFácil"]
        UC01((Acessar sistema))
        UC02((Cadastrar paciente))
        UC03((Agendar e consultar consultas))
        UC04((Gerenciar fila de atendimento))
    end

    P --> UC01
    A --> UC01
    A --> UC02
    P --> UC03
    A --> UC03
    A --> UC04
```

| **Caso** | **Atores** | **RF** | **Resultado** |
| -------- | -------------------- | ------ | -------------------------------- |
| UC01 | Paciente, Administrador/Recepcionista | RF01 | Painel correto para o perfil |
| UC02 | Administrador/Recepcionista | RF02 | Paciente cadastrado com sucesso |
| UC03 | Paciente | RF03 | Consulta agendada, cancelada ou consultada |
| UC04 | Administrador/Recepcionista | RF04 | Fila de atendimento atualizada |

## UC03 - Agendar consulta

**Pré-condição:** perfil de paciente selecionado e paciente cadastrado no sistema.

**Fluxo principal:** acessar a área de agendamentos, consultar horários disponíveis, selecionar data e horário, confirmar agendamento e exibir os detalhes da consulta.

**Fluxo alternativo:** data ou horário indisponível ou informação obrigatória ausente; apresentar mensagem de erro sem concluir o agendamento (RN02).

**Pós-condição:** consulta registrada na lista de agendamentos do paciente e disponível para gerenciamento pela recepção durante a sessão.

Próximo: [04 - Classes](04-classes.md).
