---
tags:
  - sistemas
  - sistemas-operacionais
---

# Sistemas Operacionais

O sistema operacional cria abstrações para compartilhar hardware com segurança e previsibilidade.

## Três ideias centrais

* virtualização: cada processo recebe uma visão organizada de CPU e memória
* concorrência: vários trabalhos avançam no mesmo intervalo de tempo
* persistência: arquivos e dispositivos mantêm dados além da execução do processo

```mermaid
flowchart TD
    APP[Programa] --> SYS[System call]
    SYS --> OS[Sistema operacional]
    OS --> CPU[CPU]
    OS --> MEM[Memória]
    OS --> FS[Sistema de arquivos]
    OS --> NET[Rede]
```

## Processo

Programa em execução com memória, estado e recursos próprios.

## Thread

Fluxo de execução dentro de um processo. Threads do mesmo processo compartilham memória.

## Memória virtual

Cada processo trabalha com um espaço de endereços virtual. O sistema operacional e o hardware traduzem isso para memória física.

## Escalonamento

O scheduler decide quando cada processo ou thread usa a CPU.

## Revisão

1. Programa e processo são a mesma coisa?
2. O que threads compartilham?
3. Por que memória virtual é útil?

## Referências

* [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)
* [MIT xv6](https://pdos.csail.mit.edu/6.1810/2025/xv6.html)
