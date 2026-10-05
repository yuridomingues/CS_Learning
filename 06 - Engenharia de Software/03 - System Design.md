---
tags:
  - engenharia-de-software
  - system-design
---

# System Design

System design é raciocinar sobre requisitos, restrições e trade-offs.

## Vocabulário mínimo

* latência: tempo de uma operação
* throughput: trabalho por unidade de tempo
* disponibilidade: capacidade de responder
* escalabilidade: comportamento quando a carga cresce
* durabilidade: chance de o dado sobreviver a falhas

```mermaid
flowchart LR
    U[Cliente] --> LB[Load balancer]
    LB --> A1[App 1]
    LB --> A2[App 2]
    A1 --> C[Cache]
    A2 --> C
    A1 --> DB[(Banco)]
    A2 --> DB
    A1 --> Q[Fila]
    Q --> W[Worker]
```

## Ordem de raciocínio

1. requisitos funcionais
2. requisitos de qualidade
3. carga aproximada
4. modelo de dados
5. componentes
6. gargalos e falhas
7. observabilidade

## Trade-offs comuns

* cache reduz latência, mas complica consistência
* replicação melhora disponibilidade, mas adiciona sincronização
* filas absorvem picos, mas tornam o processamento assíncrono

## Referências

* [Designing Data-Intensive Applications](https://dataintensive.net/)
* [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
