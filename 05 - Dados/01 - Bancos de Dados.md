---
tags:
  - dados
  - banco-de-dados
---

# Bancos de Dados

Banco de dados não é só onde os dados ficam. O SGBD organiza armazenamento, consultas, concorrência, integridade e recuperação.

## Relacional

Dados são representados por relações, normalmente vistas como tabelas.

```text
users(id, name)
posts(id, user_id, title)
```

## Chaves

* chave primária: identifica uma linha
* chave estrangeira: cria uma relação entre tabelas

## Índice

Estrutura auxiliar para reduzir o custo de certas buscas. Índices melhoram leituras específicas, mas usam espaço e aumentam trabalho em escritas.

```mermaid
flowchart LR
    Q[Consulta] --> P[Query planner]
    P --> I[Índice]
    P --> S[Scan]
    I --> R[Linhas]
    S --> R
```

## Transação

Agrupa operações em uma unidade lógica.

ACID é um modelo clássico:

* atomicidade
* consistência
* isolamento
* durabilidade

## Revisão

1. Por que um índice não deve ser criado em toda coluna?
2. Qual é a diferença entre chave primária e estrangeira?
3. O que uma transação protege?

## Referências

* [Berkeley CS186](https://cs186berkeley.net/)
* [Architecture of a Database System](https://dsf.berkeley.edu/papers/fntdb07-architecture.pdf)
* [PostgreSQL Documentation](https://www.postgresql.org/docs/)
