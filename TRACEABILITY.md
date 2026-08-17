# Matriz de rastreabilidade

Esta matriz demonstra onde cada área solicitada é especificada. Ela não substitui os IDs internos das specs.

| Área | Documento principal | Specs |
|---|---|---|
| Visão B2B2C e público-alvo | `product/vision.md`, `product/personas.md` | 002, 004 |
| Assinatura/modelo de negócio | `product/business-model.md` | 016–018 |
| Stripe Billing | `architecture/stripe.md` | 016–018 |
| Arquitetura e diagramas | `architecture/overview.md`, `infrastructure.md`, `database/erd.md`, `flows/*` | transversal |
| NestJS/REST/OpenAPI | `architecture/api.md` | todas com API |
| Prisma/PostgreSQL/modelo/índices | `database/model.md`, `database/erd.md` | 001–021 |
| Redis/WebSocket/realtime | `architecture/traccar.md`, `flows/tracking.md` | 007, 008 |
| Multi-tenancy/cross-tenant | `architecture/multi-tenancy.md` | 002, 003 e transversal |
| Auth/JWT/refresh/MFA | `architecture/authentication.md` | 001 |
| RBAC/atores/permissões | `product/personas.md` | 003 |
| Traccar compartilhado/REST/sync | `architecture/traccar.md` | 006–012 |
| Customer/vehicle/device/SIM/driver | `database/model.md` | 004–006, 013 |
| Instalação/manutenção | `flows/device-provisioning.md` | 014, 015 |
| Tracking/histórico/eventos/cercas | `flows/tracking.md` | 008–011 |
| Comandos e bloqueio/desbloqueio | `architecture/security.md` | 012 |
| White label web/domínio/e-mail | `architecture/white-label.md` | 019 |
| Traccar Web personalizado | `architecture/white-label.md`, `frontend-web.md` | 019 |
| Traccar Manager/Android/iOS | `architecture/mobile.md` | 019 |
| Futuro React Native/Expo | `architecture/mobile.md` | roadmap da 019 |
| Painel Super Admin | specs por domínio com rotas `/admin` | 002, 007, 016–018, 021 |
| Painel do tenant | `architecture/frontend-web.md` | 003–020 |
| Cliente final | `product/personas.md` | 001, 003–005, 008–012, 020 |
| Relatórios | specs e retenção | 020 |
| Docker/SSL/backup/ambientes | `architecture/infrastructure.md` | transversal |
| Segurança/LGPD/auditoria | `architecture/security.md` | 001, 003, 012, 021 |
| Decisões ainda abertas | `product/open-decisions.md` | conforme matriz de impacto |
| Processo SDD/DoR/DoD | `README.md`, `specs/README.md` | todas |
| Skills para agentes | `skills/*/SKILL.md` | todas |
| Clean Architecture e troca de providers | `architecture/clean-architecture.md`, `architecture/decisions/*` | transversal |
| MVP e ordem de entrega | `product/mvp.md`, `roadmap/implementation-plan.md` | todas |
| Prontidão da Etapa 1 | `roadmap/phase-1-readiness.md` | 001, 002, 003, 021 |
| Contratos executáveis da Etapa 1 | `contracts/openapi/phase-1.openapi.json`, `contracts/database/phase-1.schema.prisma` | 001, núcleo 002/003, 021 |

## Gates de rastreabilidade

Antes de implementar, confirmar:

1. A spec está `ready` e seus IDs aparecem no plano/testes.
2. Nenhuma decisão aberta impacta o contrato do slice.
3. Modelo, endpoint, permission, integração e auditoria estão definidos.
4. Há critérios negativos de cross-tenant e falha de dependência.
5. A skill adequada foi usada e suas verificações foram executadas.
