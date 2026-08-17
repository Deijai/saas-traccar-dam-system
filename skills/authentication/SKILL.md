---
name: authentication
description: Implementar e revisar autenticação, JWT, refresh token, sessões, senha, MFA e recuperação do SaaS DMA System. Usar em login web/mobile, troca de tenant, revogação e bootstrap de sessão Traccar.
---

# Authentication

## Fontes

Ler `../../architecture/authentication.md`, `../../architecture/security.md` e `../../specs/001-authentication/SPEC.md` antes de alterar auth.

## Fluxo obrigatório

1. Mapear ameaça, ator, tenant selecionado e estado de conta/membership.
2. Usar Argon2id para senha e CSPRNG mais hash para refresh/reset/verification.
3. Emitir access JWT curto e refresh rotativo ligado a sessão/família.
4. Detectar reuso e revogar a família; invalidar após mudança sensível.
5. Aplicar rate limit por dimensões adequadas e resposta anti-enumeração.
6. Auditar eventos sem registrar credenciais, tokens ou códigos.

## Guardrails

- Preferir cookie HttpOnly/Secure/SameSite na web; secure storage no app.
- Não armazenar token de longa duração em localStorage.
- Não aceitar `tenantId` ou roles enviados pelo cliente.
- Exigir MFA para Super Admin e MFA recente conforme política de comando crítico.
- Manter chaves JWT rotacionáveis com `kid`, issuer e audience validados.
- Nunca expor credencial técnica do Traccar; bootstrapar sessão externa restrita.

## Verificação

Testar login, lock/rate limit, rotação concorrente, token expirado, reuso, logout, reset de uso único, MFA, revogação de membership, CSRF e cross-tenant.

