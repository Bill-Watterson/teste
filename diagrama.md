```mermaid
erDiagram
    USUARIOS ||--o{ EMPRESTIMOS : "realiza"
    LIVROS ||--o{ EMPRESTIMOS : "vinculado a"

    USUARIOS {
        int id PK "Chave primária (autoincremento)"
        string nome "Não nulo"
        string matricula UK "Único, não nulo"
    }

    LIVROS {
        int id PK "Chave primária (autoincremento)"
        string titulo "Não nulo"
        string autor "Não nulo"
        int ano "Não nulo"
        bool disponivel "Padrão: True"
    }

    EMPRESTIMOS {
        int id PK "Chave primária (autoincremento)"
        int usuario_id FK "Referência para usuarios.id"
        int livro_id FK "Referência para livros.id"
        string data_emprestimo "Não nulo (YYYY-MM-DD HH:MM)"
        string data_devolucao "Nulo enquanto ativo"
        bool ativo "Padrão: True"
    }
```
