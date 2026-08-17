# SPEC 002 — Tenants

**Status:** draft  
**Objetivo:** administrar o ciclo de vida isolado das empresas de rastreamento.

## Contexto e atores

Super Admin cria, consulta, altera, suspende e reativa tenants; admin do tenant consulta e mantém dados permitidos da própria empresa.

## Requisitos funcionais

- `RF-002-001` Criar tenant com empresa, slug, admin inicial, plano e instância Traccar.
- `RF-002-002` Consultar status, consumo, integração e dados cadastrais.
- `RF-002-003` Atualizar dados não fiscais conforme permissão e manter histórico.
- `RF-002-004` Suspender, reativar, cancelar e solicitar exclusão por workflow.
- `RF-002-005` Acompanhar job de onboarding e repetir etapa falha.

## Requisitos não funcionais

- `RNF-002-001` Onboarding é idempotente e recuperável.
- `RNF-002-002` Toda ação privilegiada é auditada.
- `RNF-002-003` Slug e domínio são resolvidos sem colisão e com cache invalidável.

## Regras de negócio

- `RN-002-001` Estados: `PROVISIONING`, `ACTIVE`, `SUSPENDED`, `CANCELING`, `CANCELED`, `DELETION_PENDING`.
- `RN-002-002` Apenas `ACTIVE` aceita novas operações normais.
- `RN-002-003` Suspensão não apaga dados nem dispositivos; política define comandos/acesso emergencial.
- `RN-002-004` Exclusão respeita retenção LGPD, financeira e auditoria.

## Modelo de dados

`Tenant`, `Membership`, `Subscription`, `TenantUsage`, `TenantStatusHistory`, `TraccarExternalMapping` e `OutboxEvent`. Índices por slug/documento/status.

## Endpoints

Super Admin: `POST/GET /api/v1/admin/tenants`, `GET/PATCH /{id}`, `POST /{id}/suspend|reactivate|cancel|retry-provisioning`. Tenant: `GET/PATCH /api/v1/tenant/profile` e `GET /usage`.

## Permissões e Traccar

`platform:tenants:*` é global; `tenant:profile:read|update` é local. Onboarding cria grupo raiz e usuário gestor no Traccar e grava external IDs.

## Validações e erros

Documento, slug, locale e timezone válidos; admin não pode pertencer a tenant conflitante sem convite explícito. Colisão `409 TENANT_ALREADY_EXISTS`; integração sem capacidade `422 TRACCAR_CAPACITY_EXCEEDED`.

## Critérios de aceite e testes

- `CA-002-001` Criação repetida com mesma idempotency key produz um tenant.
- `CA-002-002` Tenant só ativa após mapeamentos mínimos Traccar.
- `CA-002-003` Suspensão bloqueia login e provisionamento no prazo definido.
- `CA-002-004` Nenhum admin de tenant lista outro tenant.
- Testar máquina de estados, compensação, concorrência, isolamento e auditoria.

## Definition of Done

DoD comum, runbook de onboarding/recuperação e métricas por estado disponíveis.

