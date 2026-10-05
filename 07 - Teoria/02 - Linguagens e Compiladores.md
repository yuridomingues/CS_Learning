---
tags:
  - teoria
  - compiladores
  - linguagens
---

# Linguagens e Compiladores

Aprender uma linguagem ensina sintaxe e ecossistema. Estudar linguagens ensina os mecanismos que se repetem entre linguagens.

```mermaid
flowchart LR
    S[Código fonte] --> L[Lexer]
    L --> P[Parser]
    P --> A[AST]
    A --> I[Interpretar]
    A --> C[Compilar]
```

## Lexer

Transforma caracteres em tokens.

```text
x = 10 + 2
IDENT  EQUAL  NUMBER  PLUS  NUMBER
```

## Parser

Transforma tokens em uma estrutura que representa a gramática.

## AST

Árvore sintática abstrata representa a estrutura do programa sem detalhes desnecessários da escrita.

## Runtime

Cuida de detalhes necessários durante a execução, como objetos, memória e chamadas de função.

## Python

```python
import ast

arvore = ast.parse('x = 10 + 2')
print(ast.dump(arvore, indent=2))
```

## Referências

* [Crafting Interpreters](https://craftinginterpreters.com/)
* [Python ast](https://docs.python.org/3/library/ast.html)
