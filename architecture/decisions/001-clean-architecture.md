# ADR 001 — Clean Architecture no modular monolith

**Status:** aceita  
**Data:** 2026-08-17

## Contexto

O SaaS depende de frameworks e serviços substituíveis, especialmente Stripe, Traccar, Prisma e Redis. Acoplamento direto tornaria upgrades e migrações caros.

## Decisão

Usar Clean Architecture por módulo, com domínio TypeScript puro, casos de uso e ports na aplicação, adapters na infraestrutura e NestJS como composition/presentation framework. Aplicar teste arquitetural de imports.

## Consequências

Benefícios: regras testáveis, providers substituíveis e limites claros. Custos: mappings explícitos, mais disciplina e alguns tipos intermediários. Evitar abstrações sem fronteira concreta.

