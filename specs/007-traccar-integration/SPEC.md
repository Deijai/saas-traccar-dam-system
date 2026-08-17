# SPEC 007 — Integração Traccar

**Status:** draft  
**Objetivo:** integrar o SaaS ao Traccar compartilhado com segurança e recuperação.

## Contexto e atores

Super Admin cadastra instâncias; workers usam identidade técnica; operadores acompanham sync sem ver segredos.

## Requisitos funcionais

- `RF-007-001` Cadastrar/testar/rotacionar credenciais de instância Traccar.
- `RF-007-002` Provisionar users, groups, devices, permissions, geofences e notifications.
- `RF-007-003` Consultar positions, events e reports conforme autorização.
- `RF-007-004` Consumir WebSocket e distribuir mensagens normalizadas.
- `RF-007-005` Persistir external IDs e status de sync.
- `RF-007-006` Executar retries, dead-letter e reconciliação manual/automática.

## Requisitos não funcionais

- `RNF-007-001` Credencial técnica cifrada, nunca enviada ao cliente.
- `RNF-007-002` Chamadas têm timeout, circuit breaker, retry com jitter e métricas.
- `RNF-007-003` Operações são idempotentes por estado desejado e mapeamento.
- `RNF-007-004` Uma falha de tenant não bloqueia filas dos demais.

## Regras de negócio

- `RN-007-001` Nunca escrever diretamente no banco Traccar.
- `RN-007-002` Cada tenant possui grupo raiz e usuário gestor exclusivos.
- `RN-007-003` `dmaTenantId` auxilia reconciliação, não autorização.
- `RN-007-004` SaaS valida ownership antes de chamar Traccar.
- `RN-007-005` Exclusão externa exige verificar grants e retenção.

## Modelo de dados

`TraccarIntegration`, `TraccarExternalMapping`, `OutboxEvent`, `IntegrationJob`, `ReconciliationRun`. Índices e unicidades descritos no modelo geral.

## Endpoints

Admin: `/api/v1/admin/traccar-integrations`, `/{id}/health`, `/rotate-credentials`, `/reconcile`. Tenant: `/api/v1/integrations/status`, `/sync-jobs/{id}`, `/resources/{type}/{id}/retry`.

## Permissões

`platform:traccar:*`, `integration:status:read`, `integration:sync:retry`. A API do Traccar é encapsulada por adapters tipados e os DTOs externos não vazam diretamente ao domínio.

## Fluxos, validações e erros

URL deve usar HTTPS fora de DEV e não apontar a rede proibida (proteção SSRF). Health check valida versão/capacidades. Erros são classificados `TRANSIENT`, `AUTH`, `VALIDATION`, `CONFLICT`, `NOT_FOUND`; payload externo é sanitizado.

## Critérios de aceite e testes

- `CA-007-001` Repetir job não duplica recurso externo.
- `CA-007-002` Device de tenant A nunca é concedido a user de B.
- `CA-007-003` Credencial rotaciona sem aparecer em logs/API.
- `CA-007-004` Reconciliação detecta ausentes, órfãos e divergências.
- `CA-007-005` WebSocket reconecta e recupera snapshot sem vazamento.
- Contract tests contra versão suportada do Traccar; testes de falha, SSRF, timeout, concorrência e cross-tenant.

## Definition of Done

DoD comum, matriz de compatibilidade da versão Traccar, dashboards e runbooks de sync/reconciliação.

