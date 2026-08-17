# Roadmap técnico por entregas verticais

## Regra de execução

Cada etapa atravessa banco, backend, frontend, segurança, observabilidade e testes. Uma etapa começa apenas quando as specs indicadas estiverem `ready`. Integração externa sempre passa por port/adapter.

## Etapa 0 — Fundação SDD e decisões

**Estado:** em andamento  
**Entregas:** repositório documental, Clean Architecture, ADRs, MVP, decisões abertas, convenções API e ambientes.

Gate de saída:

- `docs/` versionado e revisado.
- Escopo MVP aprovado.
- Decisões bloqueadoras da primeira etapa resolvidas.
- Architecture tests e convenção de módulos definidas.

## Etapa 1 — Identidade e isolamento

**Specs:** 001, 002, 003, 021  
**Slice:** criar tenant local, convidar admin, autenticar, selecionar tenant, autorizar e auditar.

Entregas:

- Base NestJS modular, Prisma/PostgreSQL, Redis e Docker local.
- Auth JWT/refresh, sessão, MFA Super Admin e recuperação.
- `TenantContext`, roles iniciais, permissions e policies.
- AuditLog e testes cross-tenant obrigatórios.

Gate: tenant A não acessa nenhum recurso de B; migrations fresh/upgrade; sessão/revogação e auditoria E2E.

## Etapa 2 — Onboarding e Traccar

**Specs:** 002, 007, 016  
**Slice:** Super Admin cria tenant com plano; worker provisiona grupo/usuário gestor e ativa tenant.

Entregas:

- `TrackingGateway` e `TraccarAdapter`.
- Mappings externos, outbox, workers, retry/dead-letter e reconciliação.
- Cadastro/health/capacidade de instâncias Traccar.
- PlanVersion e enforcement básico de limites.

Gate: onboarding repetido é idempotente; segredo não vaza; falha parcial é recuperável.

## Etapa 3 — Customer, frota e dispositivo

**Specs:** 004, 005, 006, 013, 014  
**Slice:** operador cria customer/vehicle, instala device/chip e recebe primeiro sinal.

Entregas:

- Cadastros e grants do cliente final.
- Assignments temporais vehicle/device/SIM/driver.
- Provisionamento Traccar, troca/remoção e primeiro sinal.
- Instalação/checklist mínimo.

Gate: constraints concorrentes, limites do plano, grants Traccar e timeline corretos.

## Etapa 4 — Experiência de rastreamento

**Specs:** 008, 009, 010, 011, 012, 020  
**Slice:** cliente final vê mapa ao vivo, histórico/eventos e envia comando permitido.

Entregas:

- Gateway realtime, Redis fan-out, snapshot e reconnect.
- Histórico por assignments, alertas/geofences e relatórios básicos.
- Catálogo/capabilities de comandos e fluxo crítico protegido.
- Material Design alinhado ao Traccar Web.

Gate: carga/reconnect medidos, grants revogados imediatamente e comando crítico aprovado por segurança.

## Etapa 5 — Stripe e white label

**Specs:** 016, 017, 018, 019  
**Slice:** tenant escolhe plano, conclui fluxo Stripe, recebe branding e sofre enforcement correto do estado financeiro.

Entregas:

- `BillingGateway` e `StripeBillingAdapter` com contract suite.
- Products/Prices/Customers/Subscriptions/Invoices mappings.
- Webhook raw/signature, inbox durável, dedupe e reconciliação.
- Tema Material UI, assets e domínio conforme escopo aprovado.

Gate: duplicidade/ordem de webhook, reconciliação, suspensão/reativação, cache de tema e testes cross-tenant.

## Etapa 6 — Operação, mobile e hardening do piloto

**Specs:** 010, 014, 015, 020, 021 e requisitos mobile da 019  
**Slice:** tenant piloto opera suporte/manutenção e clientes usam o Traccar Manager DMA.

Entregas:

- Manutenção, relatórios/exports e alertas operacionais.
- Traccar Web/Manager DMA, push e publicação controlada.
- Observabilidade, SLO, backup/restore, pentest, LGPD e runbooks.

Gate: critérios do piloto em `product/mvp.md`, restore comprovado e go-live aprovado.

## Ordem imediata

1. Versionar o diretório documental.
2. Resolver decisões bloqueadoras da Etapa 1.
   Usar `phase-1-readiness.md` como checklist de aprovação.
3. Refinar specs 001, 002, 003 e 021 até `ready`.
4. Definir schema Prisma e OpenAPI apenas dessas specs.
5. Criar skeleton arquitetural e testes de dependência.
6. Implementar a primeira entrega vertical.
