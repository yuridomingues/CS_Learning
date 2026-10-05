---
tags:
  - redes
  - networking
---

# Redes de Computadores

Rede é comunicação entre processos que estão em máquinas diferentes ou na mesma máquina.

## Caminho mental de uma requisição web

```mermaid
sequenceDiagram
    participant U as Navegador
    participant D as DNS
    participant S as Servidor
    U->>D: qual IP de exemplo.com?
    D-->>U: endereço IP
    U->>S: conexão TCP
    U->>S: requisição HTTP
    S-->>U: resposta HTTP
```

## Camadas úteis

| Camada | Exemplos |
|---|---|
| aplicação | HTTP, DNS |
| transporte | TCP, UDP |
| internet | IP |
| enlace | Ethernet, Wi-Fi |

## IP

Identifica interfaces em uma rede e permite roteamento de pacotes.

## TCP

Oferece um fluxo confiável e ordenado sobre IP.

## UDP

Envia datagramas sem oferecer as mesmas garantias do TCP. Tem menos overhead e outro modelo de uso.

## Porta

Ajuda o sistema operacional a entregar tráfego ao processo correto.

## Revisão

1. O que DNS resolve?
2. Qual diferença principal entre TCP e UDP?
3. IP identifica o processo ou a máquina/interface?

## Referências

* [Computer Networking: A Top-Down Approach, recursos](https://gaia.cs.umass.edu/kurose_ross/)
* [Wireshark Labs](https://gaia.cs.umass.edu/kurose_ross/wireshark.php)
