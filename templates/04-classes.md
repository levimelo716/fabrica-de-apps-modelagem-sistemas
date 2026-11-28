# 04 | FilaFácil - Classes

Representação didática das classes UML, com seus atributos, responsabilidades e relacionamentos.

```mermaid
classDiagram
    class Usuario {
        +int id
        +string nome
        +string perfil
        +string telefone
    }

    class Paciente {
        +cadastrar()
        +consultarAgendamentos()
        +cancelarConsulta()
    }

    class Consulta {
        +int id
        +string data
        +string horario
        +string status
        +agendar()
        +cancelar()
    }

    class FilaAtendimento {
        +int id
        +string status
        +adicionarPaciente()
        +atualizarStatus()
        +consultarFila()
    }

    Usuario <|-- Paciente
    Paciente "1" --> "0..*" Consulta : realiza
    Consulta "0..1" --> "1" FilaAtendimento : integra
```

| **Classe** | **Responsabilidade** | **RF** |
| ---------- | --------------------------------------------- | ---------------------- |
| Usuario | Identificar o usuário e seu perfil de acesso | RF01, RF02, RF03, RF04 |
| Paciente | Registrar e consultar informações dos pacientes | RF02, RF03 |
| Consulta | Registrar agendamentos, cancelamentos, horários e status | RF03 |
| FilaAtendimento | Organizar pacientes e atualizar situações dos atendimentos | RF04 |

Um usuário pode possuir o perfil de paciente ou administrador/recepcionista. Um paciente pode realizar zero ou mais consultas, e cada consulta pertence a um único paciente. Uma consulta pode integrar a fila de atendimento, que permite organizar os pacientes e acompanhar a situação dos atendimentos.

O perfil de administrador/recepcionista é utilizado para gerenciar a fila. Não modelamos prontuários médicos, pagamentos ou integração com sistemas externos neste escopo.

Próximo: [05 - Arquitetura](05-arquitetura.md).
