---
tags:
  - fundamentos
  - execução
---

# Como um computador executa um programa

Código fonte não é executado magicamente. Existe uma cadeia de traduções e abstrações.

```mermaid
flowchart LR
    A[Código fonte] --> B[Interpretador ou compilador]
    B --> C[Instruções]
    C --> D[CPU]
    D <--> E[Memória]
    D --> F[Entrada e saída]
    F --> G[Sistema operacional]
```

## Modelo mental

* o código descreve operações
* a linguagem transforma essas operações em algo executável
* a CPU busca, decodifica e executa instruções
* a memória guarda código e dados
* o sistema operacional controla recursos e oferece serviços ao processo

### Python

O CPython normalmente compila o código para bytecode e executa esse bytecode na máquina virtual do Python.

```python
import dis

def dobro(x):
    return x * 2

dis.dis(dobro)
```

A saída mostra instruções intermediárias. Não é o conjunto de instruções direto da CPU.

## Teste de memória

1. Qual é a diferença entre código fonte, bytecode e instrução de máquina?
2. Onde entra o sistema operacional nessa história?
3. Por que uma linguagem de alto nível pode rodar em arquiteturas diferentes?

## Referências

* [Nand2Tetris](https://www.nand2tetris.org/)
* [Computer Systems: A Programmer's Perspective](https://csapp.cs.cmu.edu/)
* [[03 - Sistemas/01 - Arquitetura de Computadores]]
