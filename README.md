# Hands-on: Revisão de Schema Relacional

## Cenário

Uma pequena biblioteca criou um banco de dados para controlar livros, autores, usuários e empréstimos.

O sistema funciona, mas o schema ainda precisa ser revisado antes de entrar em produção.

A tarefa dos grupos é analisar o modelo atual e propor melhorias relacionadas à modelagem relacional, normalização, restrições e índices.

---

## Schema atual

```sql
CREATE TABLE livros (
    id_livro INT PRIMARY KEY,
    titulo VARCHAR(150) NOT NULL,
    autor_nome VARCHAR(100) NOT NULL,
    autor_email VARCHAR(100),
    categoria VARCHAR(100),
    ano_publicacao INT,
    isbn VARCHAR(20),
    quantidade_disponivel INT
);

CREATE TABLE usuarios (
    id_usuario INT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL,
    telefone VARCHAR(20)
);

CREATE TABLE emprestimos (
    id_emprestimo INT PRIMARY KEY,
    id_livro INT NOT NULL,
    id_usuario INT NOT NULL,
    data_emprestimo DATE NOT NULL,
    data_prevista_devolucao DATE NOT NULL,
    data_devolucao DATE,
    status VARCHAR(50) NOT NULL,
    nome_usuario VARCHAR(100),
    titulo_livro VARCHAR(150),
    FOREIGN KEY (id_livro) REFERENCES livros(id_livro),
    FOREIGN KEY (id_usuario) REFERENCES usuarios(id_usuario)
);
