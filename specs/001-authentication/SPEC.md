# SPEC 001 — Autenticação

**Status:** draft  
**Objetivo:** autenticar identidades de forma segura e emitir sessões limitadas a um tenant.

## Contexto e atores

Super Admin, administrador, operador, cliente final e sistema. Um mesmo `User` pode integrar mais de um tenant, mas cada access token seleciona exatamente um contexto.

## Requisitos funcionais

- `RF-001-001` Cadastrar/invitar usuário e verificar e-mail.
- `RF-001-002` Autenticar por e-mail e senha e listar memberships ativas quando houver mais de uma.
- `RF-001-003` Emitir access token e refresh token rotativo; renovar, encerrar sessão atual ou todas as sessões.
- `RF-001-004` Recuperar e redefinir senha com token de uso único.
- `RF-001-005` Trocar o tenant ativo após revalidar membership.
- `RF-001-006` Registrar sessões e permitir ao usuário revogá-las.
- `RF-001-007` Exigir MFA para Super Admin; suportar MFA para demais papéis.

## Requisitos não funcionais

- `RNF-001-001` Senhas usam Argon2id; tokens e códigos persistidos somente como hash.
- `RNF-001-002` Access token alvo de 15 min; refresh configurável e revogável.
- `RNF-001-003` Login, reset e MFA têm rate limit e respostas resistentes à enumeração.
- `RNF-001-004` Cookies web são HttpOnly/Secure/SameSite; mobile usa secure storage.

## Regras de negócio e validações

- `RN-001-001` E-mail é normalizado e globalmente único.
- `RN-001-002` Tenant/membership suspenso não gera nova sessão.
- `RN-001-003` Reuso de refresh revoga toda sua família.
- `RN-001-004` Mudança de senha, MFA ou papel revoga/torna inválidas sessões conforme política.
- Senha deve seguir política configurável e bloqueio deve ser progressivo, sem DoS permanente por usuário.

## Modelo de dados

`User`, `Membership`, `Session`, `RefreshToken`, `PasswordResetToken`, `EmailVerificationToken`, `MfaFactor` e `AuditLog` conforme modelo geral.

## Endpoints

`POST /api/v1/auth/login`, `/refresh`, `/logout`, `/logout-all`, `/forgot-password`, `/reset-password`, `/verify-email`, `/select-tenant`, `/mfa/challenge`; `GET /api/v1/auth/me` e `/sessions`; `DELETE /api/v1/auth/sessions/{id}`.

## Permissões e integração Traccar

Endpoints de credencial não dependem de RBAC, mas de sessão/posse. Após autenticação SaaS, o acesso Traccar é bootstrapado com usuário externo restrito; credencial administrativa jamais sai da API.

## Fluxos e erros

Credencial inválida retorna `401 AUTH_INVALID_CREDENTIALS`; membership suspensa `403 MEMBERSHIP_INACTIVE`; refresh reutilizado `401 TOKEN_REUSE_DETECTED`; limite `429 RATE_LIMITED`. Respostas de recuperação são idênticas exista ou não o e-mail.

## Critérios de aceite e testes

- `CA-001-001` Login válido emite tokens e `me` retorna somente o tenant selecionado.
- `CA-001-002` Token de tenant A não acessa recursos do tenant B.
- `CA-001-003` Refresh usado duas vezes revoga a família.
- `CA-001-004` Reset expira, é de uso único e revoga sessões anteriores.
- Testes unitários de token/hash; integração de rotação/transações; E2E de login/MFA/reset; testes de brute force, CSRF e enumeração.

## Definition of Done

Atender a DoD comum; threat model de auth aprovado e chaves JWT rotacionáveis sem indisponibilidade.

