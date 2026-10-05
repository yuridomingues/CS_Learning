---
tags:
  - engenharia-de-software
  - design
---

# Design de Software

Design é controlar dependências para que o sistema continue compreensível enquanto muda.

## Sinais úteis

* alta coesão: coisas que mudam juntas ficam juntas
* baixo acoplamento: módulos sabem o mínimo necessário uns dos outros
* interfaces pequenas: menos formas de usar errado
* invariantes explícitas: regras importantes não ficam implícitas

```mermaid
flowchart LR
    A[Entrada] --> B[Domínio]
    B --> C[Porta]
    C --> D[Infraestrutura]
```

A direção das dependências deve refletir o que é estável e importante no domínio.

## Padrões

Padrões são nomes para soluções recorrentes. Não são objetivos. Se um `if` simples resolve melhor, use o `if`.

## SOLID

Vale como vocabulário para discutir responsabilidades e dependências, não como checklist mecânico.

## Revisão

1. O que alta coesão melhora?
2. Por que acoplamento alto torna mudanças caras?
3. Quando um padrão de projeto vira excesso de abstração?

## Referências

* [Software Architecture in Practice, SEI](https://www.sei.cmu.edu/library/software-architecture-in-practice-third-edition/)
* [Refactoring, Martin Fowler](https://refactoring.com/)
