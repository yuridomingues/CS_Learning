---
tags:
  - dsa
  - estruturas-de-dados
---

# Estruturas de Dados

Estrutura de dados é uma forma de organizar informação para tornar certas operações baratas.

| Estrutura | Boa para | Python |
|---|---|---|
| array dinâmico | acesso por índice | `list` |
| pilha | último a entrar, primeiro a sair | `list` |
| fila | primeiro a entrar, primeiro a sair | `collections.deque` |
| hash table | busca por chave | `dict` |
| conjunto | presença e unicidade | `set` |
| heap | menor ou maior prioridade | `heapq` |
| árvore | hierarquia e busca | implementação própria |
| grafo | relações | `dict[list]` |

## Ideia central

Não existe estrutura melhor em tudo. A pergunta é: qual operação importa mais?

```mermaid
flowchart TD
    A[Que operação domina?]
    A -->|índice| B[Array]
    A -->|chave| C[Hash table]
    A -->|ordem FIFO| D[Fila]
    A -->|prioridade| E[Heap]
    A -->|hierarquia| F[Árvore]
    A -->|relações| G[Grafo]
```

### Exemplo: pilha

```python
pilha = []
pilha.append('A')
pilha.append('B')
print(pilha.pop())  # B
```

### Exemplo: fila

```python
from collections import deque

fila = deque(['A', 'B'])
fila.append('C')
print(fila.popleft())  # A
```

## Revisão

1. Por que `dict` costuma ser melhor que uma lista para buscar por chave?
2. Quando um heap é mais adequado que ordenar a lista inteira?
3. Qual estrutura representa melhor uma rede social?

## Referências

* [roadmap.sh Data Structures and Algorithms](https://roadmap.sh/datastructures-and-algorithms)
* [Princeton Algorithms](https://algs4.cs.princeton.edu/)
