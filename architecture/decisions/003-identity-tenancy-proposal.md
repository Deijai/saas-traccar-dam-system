# ADR 003 — Identidade global e sessão tenant-scoped

**Status:** proposta  
**Data:** 2026-08-17

## Contexto

Uma pessoa pode participar de mais de uma empresa de rastreamento. Duplicar credenciais por tenant piora segurança e experiência, enquanto um token multi-tenant aumenta o risco de consultas sem filtro.

## Decisão proposta

Manter `User` global e `Membership` tenant-scoped. Autenticar a identidade global, selecionar uma membership ativa e emitir access token que represente exatamente um tenant. Trocar de tenant exige nova emissão após revalidar a membership.

Usar refresh token rotativo ligado a sessão e família. Web usa cookie seguro; mobile usa armazenamento seguro. MFA TOTP é obrigatório para Super Admin no MVP.

## Consequências

- E-mail é globalmente único.
- Membership contém roles, status e `permissionsVersion`.
- Revogar uma membership não precisa bloquear memberships de outros tenants, salvo comprometimento global da conta.
- Query/cache/job continua obrigado a carregar `TenantContext`; token tenant-scoped não substitui filtros.

