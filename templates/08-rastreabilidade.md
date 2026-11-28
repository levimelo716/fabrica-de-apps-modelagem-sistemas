# 08 | FilaFácil - Matriz de rastreabilidade

| **ID** | **Caso de uso / componente** | **Classe / camada** | **Tela** | **Teste** | **Resultado** |
| ------ | ---------------------------- | --------------------------- | ------------- | ---------------------- | ------------- |
| RF01 | UC01 | Usuario | T01 | CT01 | Funcionando |
| RF02 | UC02 | Usuario, Paciente | T03 | CT02 | Funcionando |
| RF03 | UC03 | Paciente, Consulta | T02, T04 | CT03 | Funcionando |
| RF04 | UC04 | Consulta, FilaAtendimento | T05 | CT04 | Funcionando |
| RNF01 | Interface responsiva | Front-end | T01–T05 | CT05 | Funcionando |
| RNF02 | HTTPS da API | Back-end / proxy | N/A | Verificação TLS futura | Futuro |
| RN01 | UC03, UC04 | Usuario, Paciente, FilaAtendimento | T02, T05 | CT03, CT06 | Funcionando |
| RN02 | UC02, UC03 | Paciente, Consulta | T03, T04 | CT02, CT07 | Funcionando |

## Revisão

- Todos os requisitos funcionais foram relacionados aos casos de uso, classes e telas correspondentes.
- O protótipo foi desenvolvido no Canva Code e está funcionando.
- As funcionalidades de cadastro, agendamento, cancelamento e gerenciamento da fila estão implementadas.
- As permissões dos perfis de paciente e administrador/recepcionista são demonstradas na interface.
- O RNF02 pertence à arquitetura de produção e não é verificável no protótipo.
- Os dados são mantidos em memória durante a sessão, sem garantia de persistência após recarregar a página.

Próximo: [09 - Validação e entrega](09-validacao-entrega.md).
