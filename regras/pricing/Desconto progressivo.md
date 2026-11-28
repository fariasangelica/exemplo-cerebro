---
id: RN-012
titulo: Desconto progressivo
dominio: pricing
status: vigente
dono: "@time-comercial"
vigencia: 2026-01-01
tags: [desconto]
code:
  - src/pricing/discount.ts
---

# Desconto progressivo

## Regra
Pedidos acima de **100 unidades** recebem **5%** de desconto sobre o total. Acima de **500 unidades**, **8%**.

## Exemplos
- Pedido de 120 unidades de R$ 10,00 → total R$ 1.200,00 → desconto R$ 60,00.
- Pedido de 600 unidades → 8%.

## Exceções
- Não acumula com [[Cupom promocional]].
- Para [[Cliente governo]], vale a tabela da licitação.

## Relacionadas
- [[Política comercial 2026]]
- Acima de 15% de desconto, seguir [[Aprovação de preço especial]].
- Impacta o [[Ticket médio]].
