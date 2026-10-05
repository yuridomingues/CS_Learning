---
tags:
  - projetos
  - pratica
---

# Projetos de Fixação

Projetos pequenos servem para ligar conceitos. A regra é terminar antes de aumentar o escopo.

## 1. Visualizador de complexidade

Implementar busca linear e binária em Python. Medir entradas crescentes e comparar o formato das curvas.

Conecta: [[02 - Estruturas e Algoritmos/03 - Complexidade e Big O]].

## 2. LRU Cache

Implementar `get` e `put` com capacidade fixa.

Conecta: hash table, lista ligada, cache e invariantes.

## 3. Mini banco chave-valor

Comandos `SET`, `GET`, `DELETE`, persistência em arquivo e índice em memória.

Conecta: [[05 - Dados/01 - Bancos de Dados]].

## 4. Analisador de requisições HTTP

Ler logs e agrupar por status, rota e latência.

Conecta: [[04 - Redes/02 - HTTP, DNS e TLS]].

## 5. Grafo de dependências

Ler dependências de tarefas e detectar ciclos.

Conecta: DFS, grafos e topological sort.

## 6. Fila de tarefas local

Produtor adiciona tarefas e workers processam com retry controlado.

Conecta: concorrência, filas, idempotência e observabilidade.

## Regra de saída

Cada projeto deve ter:

* README curto
* testes para as regras principais
* uma nota explicando dois trade-offs
* uma seção “o que eu mudaria em produção”
