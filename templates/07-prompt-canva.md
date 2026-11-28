# 07 | FilaFácil - Prompt pronto para o Canva Code

Copie o bloco de texto abaixo e cole no Canva IA, na opção Canva Code. É o prompt para a demonstração do professor, não um resultado já gerado.

```text
Crie um protótipo web interativo responsivo chamado FilaFácil, em português do Brasil. Ele simula um sistema de agendamento de consultas e gerenciamento de filas para uma clínica médica. Gere um aplicativo navegável com cinco telas lógicas, não apenas uma imagem, sem servidor real, sem login real, sem integração externa e somente com dados fictícios.

O cliente fictício é a Clínica Vida Bem. O problema é que a clínica enfrenta dificuldades para organizar os agendamentos e controlar as filas de atendimento. O objetivo é facilitar o agendamento de consultas, organizar a fila e permitir que os funcionários gerenciem os horários dos pacientes.

Atores: Paciente (realiza agendamentos, consulta horários disponíveis e acompanha seus atendimentos) e Administrador/Recepcionista (cadastra pacientes, gerencia consultas e organiza a fila).

RF01: escolher perfil de demonstração e abrir o painel correto.
RF02: administrador/recepcionista cadastra pacientes com nome, telefone e informações obrigatórias.
RF03: paciente consulta horários disponíveis, realiza agendamentos, cancela e consulta suas próprias consultas.
RF04: administrador/recepcionista visualiza a fila de atendimento e atualiza a situação dos atendimentos.

RN01: apenas administrador/recepcionista pode gerenciar a fila. Paciente só pode consultar seus próprios agendamentos.
RN02: os dados obrigatórios do paciente devem ser preenchidos para cadastro. Todo agendamento deve possuir paciente, data e horário válidos. Impedir envio inválido com mensagem de erro.
RNF01: layout adaptado a celular com largura de 360 px, sem rolagem horizontal.
RNF02: HTTPS é requisito da arquitetura futura, não uma garantia deste protótipo.

Casos de uso: UC01 Acessar por perfil, UC02 Cadastrar paciente, UC03 Agendar e consultar consultas, UC04 Gerenciar fila de atendimento.

Modelo: Usuario (id, nome, perfil), Paciente (id, nome, telefone), Consulta (id, paciente, data, horario, status), FilaAtendimento (id, consulta, status). Um paciente pode ter várias consultas; cada consulta pertence a um único paciente e pode integrar a fila de atendimento.

Arquitetura futura: front-end HTML/CSS/JS, API Flask e PostgreSQL; NÃO implementar esses serviços reais agora.

Telas:

T01 - Acesso demonstrativo: dois botões, Entrar como paciente e Entrar como administrador/recepcionista. Não peça credenciais.

T02 - Painel do paciente: listar somente os agendamentos do paciente de demonstração, botão Nova consulta, acesso aos detalhes e botão Trocar perfil.

T03 - Cadastro de paciente: formulário com nome e telefone, botões Cadastrar e Cancelar. Validar campos obrigatórios. Se válido, cadastrar paciente e confirmar. Se inválido, manter formulário e mostrar erro.

T04 - Agendamento e detalhes: consultar horários disponíveis, selecionar data e horário, confirmar consulta e visualizar paciente, data, horário e situação. Permitir cancelamento de consulta pelo paciente. Não disponibilizar edição da fila nesta tela.

T05 - Painel administrativo: listar pacientes cadastrados e consultas, visualizar a fila de atendimento, atualizar a situação de cada atendimento para Aguardando, Em atendimento ou Concluído, consultar detalhes e trocar perfil.

Dados iniciais: paciente de demonstração ID 1, Alex Demo. Outro paciente ID 2, Sam Demo. Administrador/Recepcionista ID 3, Taylor Demo.

Consulta CF-001 de Alex Demo, data 30/11/2026, horário 09:00, situação Aguardando.
Consulta CF-002 de Sam Demo, data 30/11/2026, horário 09:30, situação Em atendimento.

Alex não pode visualizar os agendamentos de Sam. Não permitir dois agendamentos para o mesmo horário. Gere identificadores únicos para novas consultas.

Mantenha o mesmo estado dos pacientes, consultas e fila em memória durante toda a prévia, inclusive quando trocar perfil. Ao cadastrar novo paciente, inclua-o na lista administrativa. Ao agendar consulta, inclua-a no painel do paciente e na fila administrativa. Ao administrador salvar uma alteração de situação, reflita nas consultas seguintes.

Não simule envio real de dados pela rede. Mostre que se trata de demonstração, sem prometer persistência após recarregar. Todos os botões essenciais devem funcionar.

Visual: azul-marinho, branco e cinza-claro, textos legíveis, bom contraste, ícones discretos, rótulos em formulários, indicadores de situação com texto e mensagens claras de sucesso e erro. Priorize os requisitos e a navegação em vez de elementos decorativos.

Não adicione pagamentos, videochamadas, integração com planos de saúde, prontuários médicos ou funções fora do escopo.
```

## Refinamento (utilizar somente se houver inconsistência)

```text
Mantenha o FilaFácil como está. Corrija a regra RN01: o paciente Alex Demo deve visualizar somente seus próprios agendamentos e não pode alterar a fila de atendimento. O administrador/recepcionista deve visualizar todos os pacientes e poder atualizar a situação dos atendimentos. Preserve os registros em memória ao alternar entre os perfis. Não altere os outros fluxos nem adicione telas.
```

Se o defeito for outro, substitua o texto pelo erro observado. Após a correção, repita os testes relacionados e os fluxos principais.
Próximo: [08 - Rastreabilidade](08-rastreabilidade.md).
