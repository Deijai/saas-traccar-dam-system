# Gate de prontidão — Etapa 1

## Escopo

Preparar as specs 001 (autenticação), 002 (tenants), 003 (RBAC) e 021 (auditoria) para implementação. Este gate não autoriza código até as decisões propostas serem aceitas e refletidas nas specs.

## Decisões propostas

| ID | Decisão recomendada | Motivo | Estado |
|---|---|---|---|
| P1-D01 | `User` global com `Membership` por tenant | Permite mesma pessoa operar mais de uma empresa sem duplicar identidade | proposta |
| P1-D02 | Cada access token representa exatamente uma membership/tenant | Reduz risco cross-tenant e simplifica autorização | proposta |
| P1-D03 | Access token de 15 min e refresh de 30 dias, rotativo por uso | Janela curta com experiência adequada; prazos configuráveis | proposta |
| P1-D04 | Web usa cookies HttpOnly/Secure/SameSite; mobile usa secure storage | Evita token longo acessível ao JavaScript comum | proposta |
| P1-D05 | MFA TOTP obrigatório para Super Admin no MVP; passkeys/WebAuthn posterior | Controle forte viável para a primeira versão | proposta |
| P1-D06 | Roles fixas no MVP; roles customizadas depois do piloto | Reduz complexidade mantendo permissions granulares internamente | proposta |
| P1-D07 | Roles iniciais: `TENANT_ADMIN`, `OPERATOR`, `FINANCE`, `INSTALLER`, `CUSTOMER_ADMIN`, `CUSTOMER_VIEWER` | Cobre as personas já documentadas | proposta |
| P1-D08 | Suspensão bloqueia operadores/clientes e novas mutações; admin do tenant acessa somente billing/suporte; ingestão GPS continua | Permite recuperação financeira sem perder telemetria | proposta |
| P1-D09 | Super Admin sempre usa rota/contexto global explícito e justificativa para leitura sensível | Evita bypass silencioso de tenant | proposta |
| P1-D10 | Auditoria crítica é append-only e transacional/outbox; falha impede mutação crítica | Evita ação relevante sem trilha | proposta |
| P1-D11 | Retenção de AuditLog configurável; valor de PRD depende de Jurídico/LGPD | Não inventar prazo legal | proposta com bloqueio PRD |
| P1-D12 | RLS será proof of concept antes de PRD; Etapa 1 exige filtros estruturais e testes cross-tenant | Compatibilizar defesa em profundidade com Prisma/pooling | proposta |

## Permission baseline

| Área | TENANT_ADMIN | OPERATOR | FINANCE | INSTALLER | CUSTOMER_ADMIN | CUSTOMER_VIEWER |
|---|---:|---:|---:|---:|---:|---:|
| Perfil/branding do tenant | gerenciar | ler | ler | — | — | — |
| Usuários e roles | gerenciar | — | — | — | gerenciar users do customer | — |
| Customers/vehicles/devices | gerenciar | gerenciar | ler limitado | ordens atribuídas | ler próprios | ler autorizados |
| Rastreamento ao vivo/histórico | sim | sim | — | limitado | próprios | autorizados |
| Comandos comuns | por permission | por permission | — | teste permitido | por permission | por permission |
| Comandos críticos | permission dedicada | permission dedicada | — | — | permission dedicada | — |
| Billing do tenant | ler/gerenciar | — | ler/gerenciar | — | — | — |
| Auditoria | ler | conforme permission | billing apenas | próprias ações | — | — |

A tabela é baseline; a spec de cada domínio define permission e ownership exatos. Nenhuma role concede comando crítico implicitamente.

## Contratos que precisam existir antes do código

- DTOs e Problem Details de login, refresh, logout, `me`, seleção de tenant e MFA.
- Claims/token versioning e matriz de revogação.
- Máquina de estados de User, Membership e Tenant.
- Catálogo versionado de permissions e política de grants.
- Catálogo de eventos de auditoria e política de redaction.
- Schema Prisma com constraints/índices e estratégia de migration.
- Test matrix requisito × role × tenant × ownership × estado.

## Gates de saída

- P1-D01 a P1-D10 e P1-D12 aprovadas ou substituídas por decisão explícita.
- P1-D11 pode permanecer aberta para DEV, mas bloqueia PRD.
- Specs 001, 002, 003 e 021 atualizadas com decisões aprovadas.
- Nenhuma contradição entre arquitetura, modelo, endpoints e testes.
- Threat model de identidade/tenancy revisado.

