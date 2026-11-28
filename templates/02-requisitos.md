# 02 | FilaFácil - Requisitos

## RF

| **ID** | **Descrição** | **Ator** | **Aceitação** |
| ------ | ---------------------------------------- | ----------- | ------------------------------------------------------------------------- |
| RF01 | Acessar o sistema de acordo com o perfil | Ambos | Selecionar perfil de demonstração abre painel correspondente |
| RF02 | Cadastrar paciente | Administrador/Recepcionista | Dados obrigatórios válidos permitem cadastrar o paciente com sucesso |
| RF03 | Agendar, cancelar e consultar consultas | Paciente | Paciente consegue visualizar horários disponíveis, realizar agendamento e cancelar suas próprias consultas |
| RF04 | Gerenciar fila de atendimento | Administrador/Recepcionista | Funcionário consegue visualizar pacientes na fila e atualizar a situação do atendimento |

## RNF

| **ID** | **Descrição** | **Verificação** |
| ------ | ----------------------------------------------------------------- | ------------------------------------------------------ |
| RNF01 | Interface responsiva, com conteúdo utilizável a 360 px de largura | Verificar prévia mobile, sem rolagem horizontal |
| RNF02 | Em produção, proteger comunicação cliente/API por HTTPS | Futuro: testar configuração TLS no ambiente implantado |

## RN

| **ID** | **Regra** | **Violação esperada** |
| ------ | ------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------- |
| RN01 | Apenas administrador/recepcionista pode gerenciar a fila; paciente só consulta seus próprios agendamentos | Ocultar ou bloquear funções administrativas para pacientes e impedir acesso aos agendamentos de outros |
| RN02 | Os dados obrigatórios do paciente devem ser preenchidos para cadastro; todo agendamento válido deve possuir data, horário e paciente associado | Impedir envio inválido com mensagem de erro e confirmar o agendamento somente após validação |


Próximo: [03 - Casos de uso](03-casos-de-uso.md).
