---
tags:
  - dsa
  - complexidade
---

# Complexidade e Big O

Complexidade descreve como o custo cresce quando a entrada cresce.

## Ordem de crescimento

| Complexidade | Intuição |
|---|---|
| `O(1)` | custo aproximadamente constante |
| `O(log n)` | reduz o problema por uma fração |
| `O(n)` | percorre a entrada |
| `O(n log n)` | dividir e processar |
| `O(n²)` | combina muitos pares |
| `O(2^n)` | explora combinações exponenciais |

```mermaid
flowchart LR
    A[O(1)] --> B[O(log n)] --> C[O(n)] --> D[O(n log n)] --> E[O(n²)] --> F[O(2^n)]
```

### Exemplos

```python
# O(1)
primeiro = dados[0]

# O(n)
for item in dados:
    print(item)

# O(n²)
for a in dados:
    for b in dados:
        comparar(a, b)
```

Big O não mede segundos. Mede crescimento. Constantes, hardware, cache e implementação ainda importam no mundo real.

## Três símbolos

* `O`: limite superior assintótico
* `Ω`: limite inferior assintótico
* `Θ`: crescimento assintótico apertado

## Revisão

1. Por que `O(n log n)` costuma escalar melhor que `O(n²)`?
2. Big O diz exatamente quanto tempo um programa leva?
3. O que muda entre `O`, `Ω` e `Θ`?

## Referências

* [MIT Mathematics for Computer Science](https://courses.csail.mit.edu/6.042/spring18/mcs.pdf)
* [roadmap.sh DSA](https://roadmap.sh/datastructures-and-algorithms)
