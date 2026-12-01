```mermaid
erDiagram
    USUARIOS ||--o{ EMPRESTIMOS : "realiza"
    LIVROS ||--o{ EMPRESTIMOS : "vinculado a"

    USUARIOS {
        INTEGER id PK "Chave primária (autoincremento)"
        VARCHAR(150) nome "Não nulo"
        VARCHAR(50) matricula UK "Único, não nulo"
    }

    LIVROS {
        INTEGER id PK "Chave primária (autoincremento)"
        VARCHAR(200) titulo "Não nulo"
        VARCHAR(150) autor "Não nulo"
        INTEGER ano "Não nulo"
        BOOLEAN disponivel "Padrão: True"
    }

    EMPRESTIMOS {
        INTEGER id PK "Chave primária (autoincremento)"
        INTEGER usuario_id FK "Referência para usuarios.id"
        INTEGER livro_id FK "Referência para livros.id"
        VARCHAR(30) data_emprestimo "Não nulo (YYYY-MM-DD HH:MM)"
        VARCHAR(30) data_devolucao "Nulo enquanto ativo"
        BOOLEAN ativo "Padrão: True"
    }
```
