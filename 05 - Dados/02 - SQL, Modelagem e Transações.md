---
tags:
  - dados
  - sql
---

# SQL, Modelagem e Transações

## Modelar primeiro

Antes de escrever SQL, definir:

* quais entidades existem
* quais fatos pertencem a cada entidade
* quais relações existem
* quais invariantes o banco deve garantir

## Exemplo

```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    email TEXT NOT NULL UNIQUE
);

CREATE TABLE posts (
    id INTEGER PRIMARY KEY,
    user_id INTEGER NOT NULL REFERENCES users(id),
    title TEXT NOT NULL
);
```

## JOIN

```sql
SELECT users.email, posts.title
FROM users
JOIN posts ON posts.user_id = users.id;
```

## Normalização

A ideia prática é evitar duplicação que gera inconsistência e separar fatos que têm dependências diferentes.

Não tratar normalização como religião. Desnormalização pode ser uma escolha consciente quando o custo de leitura domina.

## Isolamento

Transações concorrentes podem enxergar estados diferentes conforme o nível de isolamento. O objetivo é controlar anomalias sem bloquear mais do que o necessário.

## Referências

* [PostgreSQL Tutorial](https://www.postgresql.org/docs/current/tutorial.html)
* [CMU Database Group](https://15445.courses.cs.cmu.edu/)
