```mermaid
erDiagram
    USUARIO ||--o{ EMPRESTIMO : "realiza"
    EMPRESTIMO ||--o{ ITEM_EMPRESTIMO : "contém"
    EMPRESTIMO ||--o{ PAGAMENTO_MULTA : "gera"
    MATERIAL ||--o{ ITEM_EMPRESTIMO : "está em"

    MATERIAL ||--o| MATERIAL_LIVRO : "pode ser"
    MATERIAL ||--o| MATERIAL_REVISTA : "pode ser"
    MATERIAL ||--o| MATERIAL_TCC : "pode ser"

    USUARIO {
        int id PK
        string nome
        string matricula
        string tipo_usuario
        boolean bloqueado
    }

    EMPRESTIMO {
        int id PK
        int usuario_id FK
        string status
        datetime data_emprestimo
        datetime data_prevista_devolucao
        datetime data_devolucao
    }

    ITEM_EMPRESTIMO {
        int id PK
        int emprestimo_id FK
        int material_codigo FK
        int quantidade
        datetime data_hora
    }

    PAGAMENTO_MULTA {
        int id PK
        int emprestimo_id FK
        double valor
        string forma_pagamento
        datetime data_hora
    }

    MATERIAL {
        int codigo PK
        string titulo
        int ano_publicacao
        boolean disponivel
        string tipo
    }

    MATERIAL_LIVRO {
        int codigo PK, FK
        string isbn
        string editora
    }

    MATERIAL_REVISTA {
        int codigo PK, FK
        string issn
        string edicao
    }

    MATERIAL_TCC {
        int codigo PK, FK
        string orientador
        string curso
    }

```
