---
tags:
  - engenharia-de-software
  - testes
  - ferramentas
---

# Ferramentas, Testes e Debug

Ferramentas reduzem o tempo entre uma hipótese e a evidência.

## Git

Usar commits pequenos e legíveis. O histórico deve explicar decisões, não só armazenar versões.

## Testes

```mermaid
flowchart TB
    U[Muitos testes unitários]
    I[Alguns testes de integração]
    E[Poucos testes ponta a ponta]
    U --> I --> E
```

* unitário: testa uma unidade isolada
* integração: testa componentes trabalhando juntos
* ponta a ponta: testa um fluxo real do sistema

### Python

```python
def soma(a, b):
    return a + b


def test_soma():
    assert soma(2, 3) == 5
```

## Debug

1. reproduzir
2. reduzir o caso
3. formular hipótese
4. coletar evidência
5. corrigir causa, não sintoma
6. criar teste de regressão

## Profiling

Antes de otimizar, medir. CPU, memória, I/O e rede podem ser gargalos diferentes.

## Referências

* [The Missing Semester](https://missing.csail.mit.edu/)
* [pytest](https://docs.pytest.org/)
* [Python profiling](https://docs.python.org/3/library/profile.html)
