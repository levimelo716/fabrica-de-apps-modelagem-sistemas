# 06 | FilaFácil - Telas e navegação

| **ID** | **Tela** | **Ator** | **Ações** | **RF** |
| ------ | ---------------------- | ----------- | ------------------------------------------------------------------------------- | ---------- |
| T01 | Acesso de demonstração | Ambos | Escolher Paciente ou Administrador/Recepcionista | RF01 |
| T02 | Painel do paciente | Paciente | Consultar agendamentos, realizar nova consulta, cancelar agendamento e consultar detalhes | RF03 |
| T03 | Cadastro de paciente | Administrador/Recepcionista | Informar dados do paciente, cadastrar ou cancelar | RF02 |
| T04 | Agendamento de consulta | Paciente | Consultar horários disponíveis, selecionar data e horário, confirmar ou cancelar | RF03 |
| T05 | Painel de atendimento | Administrador/Recepcionista | Visualizar pacientes na fila, atualizar situação dos atendimentos, consultar detalhes e trocar perfil | RF04 |

```mermaid
flowchart TD
    A["T01 - Acesso de demonstração"]
    B["T02 - Painel do paciente"]
    C["T03 - Cadastro de paciente"]
    D["T04 - Agendamento de consulta"]
    E["T05 - Painel de atendimento"]

    A --> B
    A --> C
    B --> D
    C --> E
    D --> E
    E --> B
```

**Fluxo principal:** paciente acessa o sistema, consulta os horários disponíveis e realiza um agendamento. Em seguida, o administrador/recepcionista acessa o painel de atendimento, visualiza o paciente na fila e atualiza a situação do atendimento. O paciente pode retornar ao seu painel para consultar as informações atualizadas.

O estado permanece durante a sessão; recarregar pode reiniciar os dados. A atualização dos atendimentos é realizada pelo painel administrativo.

Próximo: [07 - Prompt](07-prompt-canva.md).
