# SPEC 019 — White label

**Status:** draft  
**Objetivo:** aplicar marca segura do tenant em web, domínio, e-mail e, progressivamente, mobile.

## Contexto e atores

Admin do tenant personaliza dentro do plano; Super Admin modera/domínios; usuários consomem a marca resolvida pelo host.

## Requisitos funcionais

- `RF-019-001` Configurar nome, logos, favicon, cores e preferências de tema.
- `RF-019-002` Pré-visualizar e publicar versão de branding.
- `RF-019-003` Cadastrar/verificar domínio e acompanhar TLS.
- `RF-019-004` Configurar remetente/templates após verificação.
- `RF-019-005` Fornecer bootstrap público seguro para Next.js, Traccar Web e Manager.
- `RF-019-006` Manter estratégia/build manifest para futuros apps por tenant.

## Requisitos não funcionais

- `RNF-019-001` Contraste mínimo WCAG AA para combinações controláveis.
- `RNF-019-002` Assets têm validação, malware scan, tamanho e cache versionado.
- `RNF-019-003` Resolução por host não pode misturar cache entre tenants.
- `RNF-019-004` Branding inválido cai para tema DMA seguro.

## Regras de negócio

- `RN-019-001` Recursos disponíveis dependem do plano.
- `RN-019-002` Domínio globalmente único só ativa após prova de posse.
- `RN-019-003` Logo/nome não removem avisos legais obrigatórios.
- `RN-019-004` Bundle ID, nome e ícone mobile exigem build; não são runtime.

## Modelo de dados

`Branding`, `BrandingVersion`, `BrandAsset`, `TenantDomain`, `EmailSender`, `MobileBuildProfile` futuro.

## Endpoints

`GET/PATCH /api/v1/branding`, `POST /branding/preview|publish|assets`; `/domains`, `/{id}/verify`; público `GET /api/v1/public/branding` resolvido por host.

## Permissões e Traccar

`branding:read|manage`, `domains:manage`. Traccar Web consome bootstrap/branding; manter fork rebased e sem credenciais tenant no bundle.

## Validações e erros

Hex/tokens allowlisted, contraste, MIME real, SVG sanitizado, host IDNA normalizado e proteção contra takeover. Erros `409 DOMAIN_IN_USE`, `422 BRANDING_CONTRAST_INVALID`.

## Critérios de aceite e testes

- `CA-019-001` Host A nunca recebe marca/cache de B.
- `CA-019-002` Asset malicioso/inválido é rejeitado.
- `CA-019-003` Domínio só publica após verificação e TLS.
- `CA-019-004` Web e Manager aplicam fallback consistente.
- Testar cache poisoning, host spoofing, uploads, acessibilidade e plano.

## Definition of Done

DoD comum, brand tokens e pipeline de assets documentados; apps individuais permanecem roadmap explícito.

