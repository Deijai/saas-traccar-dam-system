# Autenticação

## Credenciais e tokens

- Senhas com Argon2id e parâmetros versionados.
- Access token JWT curto, alvo inicial de 15 minutos.
- Refresh token opaco, aleatório, rotativo e armazenado somente como hash.
- Família de refresh tokens revogada quando há reutilização detectada.
- Sessões registram usuário, tenant selecionado, dispositivo, IP aproximado, timestamps e revogação.
- Cookies `HttpOnly`, `Secure` e `SameSite` são preferidos para web; app usa armazenamento seguro.

## Claims mínimas

`sub`, `sid`, `tenantId`, `membershipId`, `roles`, `permissionsVersion`, `iat`, `exp`, `iss` e `aud`. Mudança de papéis incrementa a versão e invalida autorização em cache.

## Fluxos

- Login global identifica o usuário e lista memberships ativas.
- Seleção/troca de tenant emite tokens restritos à membership escolhida.
- Reset de senha usa token de uso único, curto e armazenado como hash.
- MFA é requisito recomendado para Super Admin e administradores; deve ser obrigatório antes de produção para Super Admin.
- Sessão Traccar do cliente final é criada sem expor a credencial técnica da integração.

## Bloqueios

Tenant suspenso bloqueia novas sessões e operações, preservando acesso emergencial definido por política. Usuário desativado ou membership revogada perde refresh imediatamente; access tokens são negados por verificação de sessão/versão em Redis.

