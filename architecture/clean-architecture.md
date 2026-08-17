# Clean Architecture

## Objetivo

Permitir evolução do produto e troca de bibliotecas/provedores sem reescrever regras de negócio. Aplicar a arquitetura de forma pragmática dentro do modular monolith NestJS, sem criar abstrações para detalhes que não atravessam uma fronteira real.

## Regra de dependência

```mermaid
flowchart LR
  P[Presentation\nNestJS HTTP/WS] --> A[Application\nUse cases + ports]
  I[Infrastructure\nPrisma Stripe Redis Traccar] --> A
  A --> D[Domain\nEntities policies invariants]
  D --> D
```

Dependências de código apontam para dentro:

- `domain`: TypeScript puro; entidades, value objects, invariantes, domain services e eventos.
- `application`: casos de uso, commands/queries, ports de entrada/saída, unidades de trabalho e DTOs internos canônicos.
- `infrastructure`: adapters Prisma, Stripe, Traccar, Redis, e-mail, storage e filas.
- `presentation`: controllers NestJS, gateways, DTOs HTTP, guards e serializers.
- `composition`: módulos NestJS conectam tokens de ports a adapters concretos.

## Estrutura por módulo

```text
src/modules/billing/
├── domain/
│   ├── entities/
│   ├── value-objects/
│   ├── events/
│   └── services/
├── application/
│   ├── use-cases/
│   ├── ports/
│   └── dto/
├── infrastructure/
│   ├── persistence/prisma/
│   └── providers/stripe/
├── presentation/http/
└── billing.module.ts
```

## Fronteiras substituíveis

| Capacidade | Port | Adapter inicial |
|---|---|---|
| Cobrança | `BillingGateway` | `StripeBillingAdapter` |
| Persistência | repositories + `UnitOfWork` | Prisma/PostgreSQL |
| Rastreamento | `TrackingGateway` | Traccar REST/WebSocket |
| Cache/locks | `CacheStore`, `LockManager` | Redis |
| E-mail | `EmailSender` | provider a decidir |
| Arquivos | `ObjectStorage` | provider a decidir |
| Relógio/IDs | `Clock`, `IdGenerator` | sistema/UUID |

Criar port quando houver dependência externa, necessidade clara de teste ou possibilidade real de substituição. Não criar interfaces triviais para cada classe interna.

## Regras de isolamento

- Não importar `@nestjs/*`, `@prisma/client`, `stripe`, SDK Redis ou tipos Traccar no domínio.
- Não retornar objetos de provider pela API pública.
- Converter na borda: provider DTO → modelo canônico → domínio.
- Traduzir erros externos para erros canônicos e preservar causa apenas em observabilidade segura.
- Manter idempotência, retry, timeout e circuit breaker no adapter/orquestração, não na entidade.
- Manter transação no `UnitOfWork`; repository não abre transações ocultas.

## Pagamentos

Planos, entitlements, estados de assinatura, inadimplência e autorização pertencem ao domínio SaaS. Stripe implementa cobrança. Webhooks entram por adapter, são verificados/deduplicados, normalizados como `BillingEvent` e então processados por caso de uso.

Trocar Stripe exige um novo adapter, migrations de mappings e plano de migração operacional; não deve exigir alteração nas entidades e casos de uso que não dependam de capacidade exclusiva do provider.

## Testes arquiteturais

- Impedir imports proibidos com regras ESLint/dependency-cruiser ou equivalente.
- Testar domain/application sem inicializar NestJS ou banco.
- Executar contract suite contra fake e adapter real em ambiente de teste.
- Executar integração Prisma para provar constraints/transações.
- Testar composition root para garantir bindings corretos.

## Exceções

Registrar exceção como ADR com motivação, prazo e owner. Conveniência de curto prazo não justifica levar tipos do Stripe, Prisma ou Traccar para o domínio.

