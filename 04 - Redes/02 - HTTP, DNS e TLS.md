---
tags:
  - redes
  - web
---

# HTTP, DNS e TLS

## DNS

Transforma nomes em informações de rede, principalmente endereços IP.

```text
api.exemplo.com -> 203.0.113.10
```

## HTTP

Protocolo de aplicação baseado em mensagens de requisição e resposta.

```http
GET /users/42 HTTP/1.1
Host: api.exemplo.com
```

Uma resposta possui status, headers e possivelmente um corpo.

## TLS

Protege a comunicação contra leitura e alteração por terceiros no caminho, além de autenticar o servidor por certificados.

```mermaid
flowchart LR
    A[DNS] --> B[IP]
    B --> C[TCP]
    C --> D[TLS]
    D --> E[HTTP]
```

HTTP sobre TLS é HTTPS.

## Revisão

1. DNS e HTTP resolvem problemas diferentes. Quais?
2. O que um status `404` significa conceitualmente?
3. O que TLS adiciona à conexão?

## Referências

* [MDN HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP)
* [Cloudflare Learning Center: DNS](https://www.cloudflare.com/learning/dns/what-is-dns/)
* [RFC 8446: TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
