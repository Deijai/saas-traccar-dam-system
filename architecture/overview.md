# Arquitetura geral

## Contexto

```mermaid
flowchart TB
  SA[Super Admin DMA] --> PW[Painel SaaS Next.js]
  TA[Admin/Operador do tenant] --> PW
  CF[Cliente final] --> TW[Traccar Web DMA]
  CF --> MM[Traccar Manager DMA]
  PW --> API[API SaaS NestJS]
  TW --> TS[Traccar Server]
  MM --> TS
  API --> PG[(PostgreSQL SaaS)]
  API --> RD[(Redis)]
  API -->|REST + WebSocket| TS
  TS --> TDB[(PostgreSQL Traccar)]
  GPS[Rastreadores] -->|protocolos GPS| TS
```

## Responsabilidades

| Componente | Responsabilidade |
|---|---|
| Painel SaaS | Administração DMA e operação do tenant |
| API SaaS | Auth, RBAC, tenancy, domínio, cobrança e orquestração Traccar |
| PostgreSQL SaaS | Fonte de verdade comercial e de identidade |
| Redis | Cache, rate limit, locks, filas e fan-out efêmero |
| Traccar Server | Protocolos GPS, telemetria, eventos, comandos e relatórios técnicos |
| PostgreSQL Traccar | Estado interno e telemetria do Traccar |
| Traccar Web/Manager | Experiência de rastreamento do cliente final |

## Princípios

- Modular monolith no NestJS no início; módulos de domínio separados e eventos internos explícitos.
- Clean Architecture pragmática: dependências apontam para dentro e bibliotecas externas ficam em adapters.
- Integração assíncrona confiável via outbox e workers para operações que atravessam sistemas.
- Consistência forte dentro do SaaS e consistência eventual com Traccar.
- APIs públicas versionadas em `/api/v1`; Swagger gerado dos DTOs.
- Telemetria de alto volume não é duplicada integralmente no banco SaaS.

## Fluxo de dados

Cadastros entram pelo SaaS, são validados contra plano e tenant, persistidos, e produzem uma operação de provisionamento. O worker chama a API Traccar com chave de idempotência lógica, grava IDs externos e marca o estado. Posições e eventos chegam pelo WebSocket Traccar, são filtrados pelo mapa de permissões e distribuídos aos clientes autorizados.
