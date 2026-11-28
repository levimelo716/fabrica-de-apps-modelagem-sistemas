# 09 | FilaFácil - Validação e entrega

## Cenários de teste

| **ID** | **Requisito / regra** | **Ação e dados** | **Esperado** | **Observado / situação** |
| ------ | --------------------- | -------------------- | ------------------ | ------------------------ |
| CT01 | RF01 | Selecionar o perfil Paciente e depois Administrador/Recepcionista | Abrir o painel correspondente a cada perfil | Funcionando |
| CT02 | RF02 | Cadastrar paciente com nome e telefone válidos | Paciente cadastrado com sucesso | Funcionando |
| CT03 | RF03 | Consultar horários disponíveis e realizar um agendamento | Consulta registrada e exibida no painel do paciente | Funcionando |
| CT04 | RF04 | Acessar o painel administrativo e atualizar a situação de um atendimento | Fila atualizada com a nova situação | Funcionando |
| CT05 | RNF01 | Abrir o protótipo em uma tela com largura de 360 px | Interface adaptada, sem rolagem horizontal | Funcionando |
| CT06 | RN01 | Tentar acessar agendamentos de outro paciente ou alterar a fila pelo perfil de paciente | Acesso bloqueado ou função indisponível | Funcionando |
| CT07 | RN02 | Tentar cadastrar paciente ou realizar agendamento com campos obrigatórios vazios | Exibir mensagem de erro e impedir o envio | Funcionando |

O RNF02 (HTTPS da API) permanece como verificação futura, pois o protótipo não utiliza servidor real.

## PDCA

- **Plan:** Planejamos desenvolver um sistema para facilitar o agendamento de consultas, organizar a fila de atendimento e melhorar o controle dos pacientes da Clínica Vida Bem.
- **Do:** Desenvolvemos o protótipo interativo FilaFácil no Canva Code, com telas de acesso, cadastro de pacientes, agendamento de consultas e gerenciamento da fila.
- **Check:** Todos os testes foram realizados e os requisitos foram atendidos. O protótipo apresentou funcionamento adequado nas funcionalidades propostas.
- **Act:** As funcionalidades foram validadas e não foram identificadas inconsistências pendentes. O projeto está pronto para apresentação e entrega.

## Entrega final

- **Nome do projeto:** FilaFácil – Sistema de Agendamento e Gerenciamento de Filas.
- **Identificador da equipe:** Equipe 01.
- **Link do fork:** Não informado.
- **Link do protótipo:** https://senaiba.my.canva.site/prot-tipo-web-filaf-cil
- **Evidências (prints ou links):** Protótipo disponível no Canva. Capturas de tela podem ser adicionadas ao fork.
- **Limitações identificadas:** Dados armazenados em memória durante a sessão, sem persistência após recarregar a página. Não possui autenticação real, integração externa ou banco de dados.
- **O que ainda seria necessário para produção:** Implementar autenticação real, autorização no servidor, banco de dados PostgreSQL, API em Python/Flask, comunicação HTTPS e armazenamento seguro dos dados.

- [x] Documentos 01 a 08 preenchidos e coerentes.
- [x] Prompt efetivamente usado registrado.
- [x] Matriz atualizada após todos os testes.
- [x] Link do protótipo informado.
- [x] Somente dados fictícios, sem credenciais ou dados pessoais.
