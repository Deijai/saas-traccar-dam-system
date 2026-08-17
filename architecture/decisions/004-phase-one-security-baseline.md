# ADR 004 — Baseline de segurança da Etapa 1

**Status:** aceita  
**Data:** 2026-08-17

## Contexto

Autenticação e isolamento precisam de defaults implementáveis antes de iniciar o código, sem depender de decisões futuras de billing ou retenção legal.

## Decisão

- Access token de 15 minutos e refresh de 30 dias, rotativo por uso e configurável.
- Cookie HttpOnly/Secure/SameSite para web; secure storage para mobile.
- MFA TOTP obrigatório para Super Admin no MVP.
- Roles fixas iniciais com permissions internas granulares.
- Tenant suspenso bloqueia operadores/clientes e mutações; admin acessa somente billing/suporte; ingestão GPS continua.
- Auditoria crítica usa transação/outbox e é append-only.
- Filtros tenant-scoped e testes cross-tenant são obrigatórios; RLS será validado antes de PRD.

## Consequências

Retenção definitiva de AuditLog continua dependendo de Jurídico/LGPD e bloqueia produção, não o desenvolvimento da Etapa 1. Alterar prazos ou métodos de MFA exige configuração/migration compatível e nova decisão quando afetar contrato.

