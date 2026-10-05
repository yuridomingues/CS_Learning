---
tags:
  - sistemas
  - arquitetura
---

# Arquitetura de Computadores

A arquitetura explica o que existe abaixo das abstrações da linguagem.

```mermaid
flowchart TB
    CPU[CPU] <--> REG[Registradores]
    CPU <--> CACHE[Cache]
    CACHE <--> RAM[RAM]
    RAM <--> DISK[SSD ou disco]
    CPU <--> IO[Entrada e saída]
```

## CPU

Executa instruções. Registradores guardam pequenas quantidades de dados muito perto da unidade de execução.

## Hierarquia de memória

Quanto mais perto da CPU, menor e mais rápida costuma ser a memória.

```text
registradores > cache > RAM > armazenamento
```

## Localidade

Programas rápidos tendem a reutilizar dados próximos no tempo e no espaço. Por isso o padrão de acesso à memória importa.

## Instruções

O fluxo simplificado é:

1. buscar instrução
2. decodificar
3. executar
4. atualizar estado

## Para conectar

* [[01 - Fundamentos/01 - Como um computador executa um programa]]
* [[03 - Sistemas/02 - Sistemas Operacionais]]

## Revisão

1. Por que cache existe?
2. Qual é a diferença entre registrador, RAM e SSD?
3. O que localidade tem a ver com desempenho?

## Referências

* [Nand2Tetris](https://www.nand2tetris.org/)
* [CS:APP](https://csapp.cs.cmu.edu/)
* [Berkeley CS61C](https://cs61c.org/)
