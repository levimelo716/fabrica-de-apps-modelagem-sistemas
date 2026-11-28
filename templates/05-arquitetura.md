# 05 | FilaFácil - Arquitetura proposta

Representação didática da arquitetura em camadas do sistema FilaFácil.

```mermaid
flowchart TD
    A["Paciente / Recepcionista"]
    B["Front-end<br/>HTML, CSS e JavaScript"]
    C["Back-end<br/>Python, Flask e API REST"]
    D[("Banco de dados<br/>PostgreSQL")]

    A --> B
    B --> C
    C --> D
```

| **Camada** | **Tecnologia** | **Justificativa** | **IDs** |
| ---------- | ------------------------------------- | ------------------------------------------------------------- | ---------------------------- |
| Front-end | HTML, CSS, JavaScript | Interface acessível pelo navegador em diferentes tamanhos | RF01–RF04, RNF01 |
| Back-end | Python, Flask, Gunicorn e proxy HTTPS | Gerenciar agendamentos, pacientes, fila de atendimento e regras de negócio | RF01–RF04, RN01, RN02, RNF02 |
| Banco | PostgreSQL | Estrutura relacional para armazenar usuários, pacientes, consultas e atendimentos | RF02–RF04 |

Em produção: autenticação, controle de acesso no servidor, validação dos dados, proteção da comunicação por HTTPS (TLS) e persistência segura.

Na aula: o Canva gera uma simulação de front-end com dados fictícios e estado em memória. Nenhuma dessas tecnologias de servidor será instalada.

Próximo: [06 - Fluxo de telas](06-fluxo-de-telas.md).
