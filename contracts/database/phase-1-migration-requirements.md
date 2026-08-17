# Requisitos de migration — Etapa 1

O schema Prisma é normativo para modelos e relações. A migration PostgreSQL deve complementar o que o Prisma não expressa adequadamente.

## Prisma 7

- Usar `provider = "prisma-client"` e output explícito.
- Configurar `DATABASE_URL` em `prisma.config.ts`, não em `schema.prisma`.
- Fixar versões do CLI, client e adapter PostgreSQL no mesmo release compatível.
- O output do contrato fica isolado em `.generated/` e ignorado pelo Git. Na implementação, mover o schema para a API e configurar o output dentro do repositório da API, impedindo imports fora de infrastructure.

## Constraints SQL obrigatórias

- `Session`: `membership_id` e `tenant_id` são ambos nulos para sessão global ou ambos preenchidos para sessão tenant; quando preenchidos, a membership deve pertencer ao mesmo tenant e user.
- `MfaFactor`: no máximo um TOTP ativo/verificado por user no MVP.
- `RefreshToken`: `replaced_by_id` referencia token da mesma família; ciclo é proibido.
- `AuditLog`: revogar `UPDATE` e `DELETE` da role da aplicação; owner administrativo separado.
- Criar trigger/policy apenas se revisada; regra de negócio continua no application service.

## Seeds versionados

Popular roles, permissions e role-permission baseline do gate P1. Seed deve ser idempotente e atualizar somente descrições/mapeamentos aprovados, sem apagar assignment existente silenciosamente.

## RLS proof of concept

Antes de PRD, testar `app.tenant_id` por transação com pooling real. Cobrir vazamento de contexto entre conexões, jobs globais, migrations e Super Admin. Registrar decisão final em ADR.

## Validação futura no repositório da API

Executar `prisma format`, `prisma validate`, migration em banco vazio, upgrade com fixture, rollback compatível, testes de constraints e explain das queries por tenant.
