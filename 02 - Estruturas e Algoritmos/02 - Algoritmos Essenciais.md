---
tags:
  - dsa
  - algoritmos
---

# Algoritmos Essenciais

Algoritmo é um procedimento finito para transformar entrada em saída.

## O conjunto que vale dominar

* busca linear e binária
* ordenação por merge e quicksort como modelos
* BFS e DFS
* recursão
* greedy
* backtracking
* programação dinâmica
* caminhos mínimos como problema de grafos

```mermaid
flowchart TD
    P[Problema] --> A{Tem estrutura?}
    A -->|sequência ordenada| B[Busca binária]
    A -->|grafo| C[BFS ou DFS]
    A -->|subproblemas repetidos| D[Programação dinâmica]
    A -->|tentativas com volta| E[Backtracking]
    A -->|escolha local comprovável| F[Greedy]
```

### Busca binária

```python
def busca_binaria(valores, alvo):
    esquerda, direita = 0, len(valores) - 1

    while esquerda <= direita:
        meio = (esquerda + direita) // 2
        if valores[meio] == alvo:
            return meio
        if valores[meio] < alvo:
            esquerda = meio + 1
        else:
            direita = meio - 1

    return -1
```

O requisito importante é a coleção estar ordenada.

## Revisão

1. BFS e DFS visitam os mesmos nós, mas em ordens diferentes. Por que isso importa?
2. Quando programação dinâmica evita trabalho repetido?
3. Por que busca binária não funciona da mesma forma em dados desordenados?

## Referências

* [Princeton Algorithms](https://algs4.cs.princeton.edu/)
* [The Algorithm Design Manual](https://www.algorist.com/)
