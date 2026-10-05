---
tags:
  - fundamentos
  - representação
---

# Bits, bytes e representação

Um computador armazena padrões de bits. O significado vem da interpretação desses bits.

## Essencial

* bit: 0 ou 1
* byte: 8 bits
* inteiro: padrão de bits interpretado como número
* texto: números mapeados para caracteres por uma codificação
* imagem: valores que representam pixels
* ponto flutuante: aproximação binária de números reais

```mermaid
flowchart LR
    A[Bits] --> B[Número]
    A --> C[Texto]
    A --> D[Imagem]
    A --> E[Instrução]
```

### Python

```python
numero = 65
print(bin(numero))        # 0b1000001
print(chr(numero))        # A
print('A'.encode('utf-8'))
```

O mesmo valor pode ter interpretações diferentes dependendo do contexto.

## Ponto importante

`0.1 + 0.2` pode não ser exatamente `0.3` em ponto flutuante. O problema não é Python. É a representação finita usada por computadores.

## Revisão

1. O que muda quando interpreto os mesmos bits como texto ou número?
2. Por que UTF-8 existe?
3. Por que ponto flutuante envolve aproximação?

## Referências

* [IEEE 754](https://standards.ieee.org/ieee/754/6210/)
* [Unicode](https://home.unicode.org/)
