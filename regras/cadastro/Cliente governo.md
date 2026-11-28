---
id: RN-021
titulo: Cliente governo
dominio: cadastro
status: rascunho
dono: "@time-cadastro"
tags: [setor-publico]
code: [src/customers/segment.ts]
---

# Cliente governo

## Regra
Clientes com CNPJ de órgão público são marcados com o segmento **GOV** no cadastro.

## Consequências
- Seguem a tabela da licitação em vez do [[Desconto progressivo]].
- Exigem empenho antes do faturamento.
