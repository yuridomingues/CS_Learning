---
tags:
  - sistemas
  - concorrencia
---

# Concorrência

Concorrência aparece quando tarefas independentes ou parcialmente independentes progridem juntas.

## Problema clássico

Duas execuções alterando o mesmo estado podem produzir um resultado dependente da ordem.

```mermaid
sequenceDiagram
    participant A as Thread A
    participant B as Thread B
    participant M as Memória
    A->>M: lê x
    B->>M: lê x
    A->>M: grava x + 1
    B->>M: grava x + 1
```

Isso pode gerar uma condição de corrida.

## Ferramentas

* lock ou mutex: uma execução entra na região crítica por vez
* semáforo: limita quantas execuções entram
* fila: separa produtores e consumidores
* imutabilidade: reduz estado compartilhado

## Python

* `threading`: útil principalmente para I/O concorrente no CPython
* `multiprocessing`: processos separados, bom para paralelismo de CPU
* `asyncio`: concorrência cooperativa orientada a I/O

A escolha depende do tipo de trabalho.

## Deadlock

Acontece quando execuções ficam esperando recursos umas das outras sem conseguir avançar.

## Revisão

1. Concorrência é igual a paralelismo?
2. O que uma condição de corrida exige?
3. Como reduzir estado compartilhado simplifica o sistema?

## Referências

* [OSTEP: Concurrency](https://pages.cs.wisc.edu/~remzi/OSTEP/)
* [Python asyncio](https://docs.python.org/3/library/asyncio.html)
