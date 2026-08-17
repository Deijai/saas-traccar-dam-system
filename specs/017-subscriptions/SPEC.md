# SPEC 017 — Assinaturas

**Status:** draft  
**Objetivo:** gerir no SaaS o contrato recorrente do tenant sincronizado com o Stripe Billing, incluindo mudanças de plano e estados de acesso.

## Contexto e atores

Super Admin gerencia exceções; admin do tenant contrata ou solicita mudança conforme canal; billing atualiza estados.

## Requisitos funcionais

- `RF-017-001` Criar o Customer e a Subscription correspondentes no Stripe e consultar período/entitlements no SaaS.
- `RF-017-002` Solicitar upgrade, downgrade, cancelamento e reativação.
- `RF-017-003` Aplicar mudança imediata ou no próximo ciclo conforme política.
- `RF-017-004` Medir uso e bloquear criação acima do limite.
- `RF-017-005` Registrar timeline de estados e motivos.

## Requisitos não funcionais

- `RNF-017-001` Webhooks e comandos são idempotentes.
- `RNF-017-002` Mudança de entitlement propaga em prazo mensurável.
- `RNF-017-003` Estado local converge com Stripe por webhooks e reconciliação periódica.

## Regras de negócio

- `RN-017-001` Apenas uma assinatura aberta por tenant.
- `RN-017-002` Estados: `TRIALING`, `ACTIVE`, `PAST_DUE`, `SUSPENDED`, `CANCELED`.
- `RN-017-003` Downgrade abaixo do uso exige redução prévia ou política de grandfathering.
- `RN-017-004` Cancelar preserva dados até fim de acesso/retenção.
- `RN-017-005` Suspensão não destrói provisionamento Traccar.

## Modelo de dados

`Subscription`, `SubscriptionChange`, `TenantUsage`, `PlanVersion`, `TenantStatusHistory`, `OutboxEvent` e mappings para Stripe Customer, Product, Price e Subscription. IDs Stripe são externos e não substituem UUIDs SaaS.

## Endpoints

`GET /api/v1/subscription`; `POST /subscription/checkout-session|portal-session|change-plan|cancel|reactivate`; admin `/api/v1/admin/subscriptions/{id}/override`; `GET /usage`. A disponibilidade de Checkout e Customer Portal permanece sujeita à decisão de experiência de cobrança.

## Permissões e Traccar

`subscription:read|manage`, `platform:subscriptions:override`. Enforcement acontece no SaaS; suspensão ajusta acesso/sessões conforme política, não apaga Traccar.

## Validações e erros

Plano elegível, uso compatível, idempotency key e estado válido. Erros: `409 SUBSCRIPTION_STATE_CONFLICT`, `422 DOWNGRADE_USAGE_EXCEEDED`, `402 PAYMENT_REQUIRED` quando aplicável.

## Critérios de aceite e testes

- `CA-017-001` Duas requisições concorrentes não criam duas assinaturas.
- `CA-017-002` Upgrade atualiza entitlements uma vez.
- `CA-017-003` Downgrade inválido mostra recursos excedentes.
- `CA-017-004` Cancelamento e reativação preservam histórico.
- Testar máquina de estados, concorrência, uso, webhooks Stripe fora de ordem/duplicados e reconciliação.

## Definition of Done

DoD comum; políticas de trial, pró-rata, downgrade e carência decididas antes de `ready`.
