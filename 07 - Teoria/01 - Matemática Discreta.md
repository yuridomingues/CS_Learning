---
tags:
  - teoria
  - matematica-discreta
---

# Matemática Discreta

Matemática discreta fornece a linguagem usada para provar e analisar algoritmos.

## Núcleo

* lógica proposicional
* conjuntos
* funções e relações
* combinatória
* probabilidade discreta
* grafos
* indução e provas

## Exemplo de implicação

```text
se A então B
A
logo B
```

## Grafos

```mermaid
flowchart LR
    A((A)) --- B((B))
    A --- C((C))
    B --- D((D))
    C --- D
```

Um grafo é um conjunto de vértices e arestas. Redes, dependências e rotas podem ser modeladas assim.

## Indução

Estrutura típica:

1. provar caso base
2. assumir verdadeiro para `n`
3. provar para `n + 1`

## Revisão

1. Qual é a diferença entre relação e função?
2. Como grafos aparecem em software?
3. O que uma prova adiciona que um conjunto de testes não adiciona?

## Referências

* [MIT Mathematics for Computer Science](https://courses.csail.mit.edu/6.042/spring18/mcs.pdf)
* [MIT OpenCourseWare 6.042J](https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-spring-2015/)
