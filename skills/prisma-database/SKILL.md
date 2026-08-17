---
name: prisma-database
description: Modelar PostgreSQL e Prisma para o SaaS DMA System. Usar ao criar entidades, relacionamentos, índices, constraints, migrations, transações, queries tenant-scoped ou revisar integridade e desempenho.
---

# Prisma Database

## Fluxo obrigatório

1. Ler `../../database/model.md`, `../../database/erd.md` e a spec afetada.
2. Inspecionar schema/migrations existentes antes de propor mudança.
3. Definir ownership, cardinalidade, nulabilidade, unicidade, retenção e ciclo de vida.
4. Modelar em Prisma e complementar com SQL de migration quando constraints/índices parciais não forem expressáveis.
5. Revisar migration gerada; nunca tratar geração automática como aprovação.
6. Testar migrate em banco vazio e upgrade com dados representativos.

## Guardrails

- Incluir `tenantId NOT NULL` e índice prefixado por tenant em entidade tenant-owned.
- Usar UUID SaaS, `timestamptz`, decimal para dinheiro e `BIGINT` para external ID Traccar.
- Impedir relações cross-tenant por validação e, quando possível, constraint composta.
- Garantir um assignment ativo por recurso com índice único parcial.
- Não usar JSON para relações principais nem cascade destrutivo para exclusão de tenant.
- Não editar banco/tabelas internas do Traccar.

## Verificação

Testar unicidade, concorrência, rollback, plano das queries críticas, isolamento e compatibilidade de deploy. Documentar backfill e impacto de lock para toda alteração não trivial.

