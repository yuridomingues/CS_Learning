---
tags:
  - dados
  - cache
---

# Cache e Persistência

Cache troca espaço e complexidade por menor latência e menor trabalho repetido.

```mermaid
flowchart LR
    A[Aplicação] --> B{Cache tem?}
    B -->|sim| C[retorna]
    B -->|não| D[Banco ou serviço]
    D --> E[atualiza cache]
    E --> C
```

## Perguntas antes de usar cache

* qual dado estou evitando recalcular ou buscar?
* quanto tempo ele pode ficar desatualizado?
* como invalidar?
* o que acontece se o cache cair?

## Estratégias conhecidas

* cache aside
* TTL
* LRU como política de remoção

## Regra prática

Cache é cópia. Se existem duas cópias, existe uma pergunta de consistência.

## Referências

* [Redis docs: caching](https://redis.io/docs/latest/develop/clients/client-side-caching/)
* [Designing Data-Intensive Applications](https://dataintensive.net/)
