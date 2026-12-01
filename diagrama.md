```mermaid
erDiagram
    MESA ||--o{ ATENDIMENTO : "possui"
    ATENDIMENTO ||--o{ PEDIDO : "contem"
    ATENDIMENTO ||--o{ PAGAMENTO : "recebe"
    PRODUTO ||--o{ PEDIDO : "inclui"

    PRODUTO ||--o| PRODUTO_SUCO : "especializa"
    PRODUTO ||--o| PRODUTO_SANDUICHE : "especializa"
    PRODUTO ||--o| PRODUTO_SALADA : "especializa"

    MESA {
        int numero PK
        boolean ocupada
    }

    ATENDIMENTO {
        int id PK
        int mesa_numero FK
        datetime data_abertura
        datetime data_fechamento
        string status "aberto, encerrado, cancelado"
    }

    PEDIDO {
        int id PK
        int atendimento_id FK
        int produto_codigo FK
        int quantidade
        double valor_total
        datetime data_hora
    }

    PAGAMENTO {
        int id PK
        int atendimento_id FK
        double valor
        string forma_pagamento "PIX, Dinheiro, Cartao"
        datetime data_hora
    }

    PRODUTO {
        int codigo PK
        string nome
        double preco
        string tipo "suco, sanduiche, salada"
    }

    PRODUTO_SUCO {
        int produto_codigo PK, FK
        string tamanho
    }

    PRODUTO_SANDUICHE {
        int produto_codigo PK, FK
        string pao
    }

    PRODUTO_SALADA {
        int produto_codigo PK, FK
        string adicional
    }
```
