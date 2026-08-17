---
name: backend-architecture
description: Projetar e revisar a arquitetura modular do backend NestJS do SaaS DMA System. Usar ao criar módulos, definir limites de domínio, fluxos assíncronos, integrações, decisões arquiteturais ou decompor uma spec em componentes.
---

# Backend Architecture

## Fluxo obrigatório

1. Ler `../../README.md`, `../../architecture/overview.md`, `../../architecture/clean-architecture.md` e a spec em `../../specs/` relacionada.
2. Identificar fonte de verdade, invariantes, atores, tenant ownership e falhas esperadas.
3. Delimitar módulo de domínio, application services, ports e adapters; evitar dependência circular.
4. Manter o NestJS como modular monolith até existir justificativa medida para extração.
5. Usar transação local mais outbox para efeitos externos; não simular transação distribuída.
6. Documentar decisão relevante antes de implementar e vincular requisitos/testes por ID.

## Guardrails

- Não misturar DTO HTTP, modelo Prisma e objeto da API Traccar.
- Não importar SDKs/frameworks em `domain` ou tipos externos em ports da aplicação.
- Não escrever no banco Traccar.
- Não colocar regra de negócio em controller, job ou componente de infraestrutura.
- Exigir `TenantContext` em toda operação tenant-owned.
- Tornar jobs, consumers e integrações idempotentes e observáveis.
- Preservar compatibilidade de migration e rollback durante deploy.

## Entrega

Explicar módulos afetados, dependências, transações, eventos/outbox, contratos, riscos, observabilidade, plano de teste e rollout. Sinalizar qualquer decisão ausente que impeça critérios determinísticos.
