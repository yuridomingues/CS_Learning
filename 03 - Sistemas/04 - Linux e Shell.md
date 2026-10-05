---
tags:
  - sistemas
  - linux
  - shell
---

# Linux e Shell

O shell é uma interface para compor programas pequenos.

## Ideias úteis

* caminho absoluto e relativo
* stdin, stdout e stderr
* pipes
* processos
* permissões
* variáveis de ambiente

```bash
pwd
ls -la
ps aux
cat arquivo.txt | grep erro
python script.py > saida.txt
```

## Pipe

```mermaid
flowchart LR
    A[Programa A stdout] --> B[pipe]
    B --> C[Programa B stdin]
```

Um pipe permite combinar ferramentas sem criar uma aplicação nova para cada tarefa.

## Comandos que preciso saber ler

`cd`, `pwd`, `ls`, `cat`, `less`, `grep`, `find`, `ps`, `top`, `kill`, `curl`, `ssh`, `git`.

O objetivo não é decorar flags. É entender o modelo de arquivos, processos e streams.

## Referência

* [The Missing Semester of Your CS Education](https://missing.csail.mit.edu/)
