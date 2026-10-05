---
tags:
  - sistemas-distribuidos
  - sistemas
---

# Sistemas Distribuídos

Um sistema distribuído possui componentes em máquinas diferentes coordenando trabalho pela rede.

O problema central é que falhas podem ser parciais. Uma máquina pode estar viva, outra não, e a rede pode atrasar mensagens.

```mermaid
flowchart LR
    A[Serviço A] <--> B[Serviço B]
    B <--> C[(Banco réplica 1)]
    B <--> D[(Banco réplica 2)]
    A --> Q[Fila]
    Q --> W[Worker]
```

## Conceitos

* replicação: manter cópias
* particionamento: dividir dados ou carga
* consenso: concordar sobre um estado ou decisão
* idempotência: repetir uma operação sem multiplicar seu efeito
* timeout e retry: tratar incerteza da rede

## Relógios

Máquinas não compartilham um relógio perfeito. Ordenar eventos distribuídos exige cuidado.

## Consistência

Quanto mais cópias e regiões existem, mais explícita precisa ser a regra sobre quando uma escrita é considerada visível.

## Revisão

1. O que significa falha parcial?
2. Por que retry pode duplicar efeitos?
3. Replicação resolve quais problemas e cria quais novos problemas?

## Referências

* [MIT 6.5840 Distributed Systems](https://pdos.csail.mit.edu/6.824/)
* [Distributed Systems, van Steen e Tanenbaum](https://www.distributed-systems.net/)
* [Designing Data-Intensive Applications](https://dataintensive.net/)
