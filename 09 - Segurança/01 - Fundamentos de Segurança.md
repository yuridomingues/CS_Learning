---
tags:
  - seguranca
  - secure-coding
---

# Fundamentos de Segurança

Segurança é reduzir risco, não adicionar uma ferramenta no fim do projeto.

## Tríade CIA

* confidencialidade: quem pode ler?
* integridade: quem pode alterar?
* disponibilidade: o sistema continua acessível?

## Autenticação e autorização

Autenticação responde quem é. Autorização responde o que pode fazer.

## Princípios

* menor privilégio
* validação de entrada
* segredos fora do código
* dependências atualizadas
* logs sem dados sensíveis desnecessários
* falhar de forma segura

## Criptografia aplicada

* hash: função de mão única usada para integridade e, com construção apropriada, senhas
* criptografia simétrica: mesma chave para cifrar e decifrar
* criptografia assimétrica: par de chaves com propriedades diferentes

Não inventar algoritmos criptográficos próprios.

## Fluxo mental

```mermaid
flowchart LR
    A[Ativo] --> B[Ameaça]
    B --> C[Vulnerabilidade]
    C --> D[Impacto]
    D --> E[Controle]
```

## Referências

* [OWASP Top 10](https://owasp.org/projects/top-ten/)
* [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
* [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
