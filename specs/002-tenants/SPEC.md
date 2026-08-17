# SPEC 002 — Tenants

**Status:** draft
**Slice Etapa 1 (identidade/isolamento local):** ready
**Versão:** 1.0
**Dependências:** 001, 003, 016, 021 e ADR 003/004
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
- `RN-002-005` Tenant suspenso mantém ingestão GPS; operadores/clientes não autenticam e não executam mutações; `TENANT_ADMIN` acessa somente billing e suporte.
- `RN-002-006` Super Admin informa motivo ao suspender, reativar, cancelar ou acessar detalhe sensível.
- `RN-002-007` Slug é globalmente único, imutável após ativação no MVP e não funciona como mecanismo de autorização.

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

## Máquina de estados normativa

```mermaid
stateDiagram-v2
  [*] --> PROVISIONING
  PROVISIONING --> ACTIVE: provisioning.completed
  PROVISIONING --> PROVISIONING_FAILED: erro permanente
  PROVISIONING_FAILED --> PROVISIONING: retry autorizado
  ACTIVE --> SUSPENDED: suspend
  SUSPENDED --> ACTIVE: reactivate
  ACTIVE --> CANCELING: cancel
  SUSPENDED --> CANCELING: cancel
  CANCELING --> CANCELED: retenção iniciada
  CANCELED --> DELETION_PENDING: prazo/solicitação aplicável
```

Transição fora do diagrama retorna `409 TENANT_STATE_CONFLICT`. `CANCELED` não volta a `ACTIVE` no MVP.

## Eventos de domínio e auditoria

`tenant.created`, `tenant.provisioning.requested`, `tenant.provisioning.completed`, `tenant.provisioning.failed`, `tenant.updated`, `tenant.suspended`, `tenant.reactivated`, `tenant.cancel.requested` e `tenant.deletion.requested`.

## Contrato de isolamento

Toda tabela owned usa `tenantId NOT NULL`; toda query/mutação recebe `TenantContext`; cache, job e outbox incluem tenant. O E2E obrigatório repete read, update, delete, list, count, aggregate e vínculo usando IDs de outro tenant.

## Bloqueadores para a spec completa ficar ready

Specs 007 (provisionamento Traccar) e 016 (plano/limites) precisam ficar `ready`. O contrato da Etapa 1 cobre criação e isolamento local; ativação completa continua na Etapa 2.
