# SPEC 021 — Auditoria

**Status:** draft  
**Objetivo:** manter trilha confiável e pesquisável de ações relevantes sem vazar dados sensíveis.

## Contexto e atores

Super Admin consulta plataforma conforme privilégio; admin/auditor do tenant consulta seu tenant; sistema produz registros correlacionados.

## Requisitos funcionais

- `RF-021-001` Registrar autenticação, RBAC, tenants, cadastros, billing, branding, sync e comandos.
- `RF-021-002` Pesquisar por período, ator, ação, recurso, resultado e correlation ID.
- `RF-021-003` Exibir diff sanitizado e motivo para ações críticas.
- `RF-021-004` Exportar trilha autorizada por job.
- `RF-021-005` Detectar e alertar falha do pipeline de auditoria.

## Requisitos não funcionais

- `RNF-021-001` Registro é append-only; aplicação comum não atualiza/apaga eventos.
- `RNF-021-002` Escrita crítica participa da transação ou mecanismo durável equivalente.
- `RNF-021-003` Segredos, tokens, senhas, payload completo de comando e localização desnecessária são redigidos.
- `RNF-021-004` Integridade, retenção e acesso são monitorados.

## Regras de negócio

- `RN-021-001` Evento contém tenant opcional, ator, ação, recurso, resultado, motivo, before/after seguros, IP hash, user-agent e correlation ID.
- `RN-021-002` Acesso à auditoria também é auditado.
- `RN-021-003` Super Admin deve selecionar tenant/justificativa ao acessar detalhe sensível.
- `RN-021-004` Retenção segue matriz legal e contrato; legal hold impede expurgo.

## Modelo de dados

`AuditLog` particionado por tempo quando necessário, `AuditExport`, `RetentionPolicy`, `LegalHold`. Índices `(tenant_id,created_at)`, ator, recurso e correlation ID.

## Endpoints

Tenant `GET /api/v1/audit-logs`, `POST /audit-exports`; plataforma `GET /api/v1/admin/audit-logs`; detalhe `GET /{id}`.

## Permissões e Traccar

`audit:read|export`, `platform:audit:read`. Ações Traccar iniciadas pelo SaaS registram external ID e resultado sanitizado; logs internos Traccar são observabilidade, não substituem AuditLog.

## Validações e erros

Filtros/intervalos limitados; detalhe cross-tenant `404`; export grande assíncrono; indisponibilidade do sink crítico deve falhar a mutação sensível ou usar outbox durável conforme classificação.

## Critérios de aceite e testes

- `CA-021-001` Toda ação crítica definida gera exatamente um evento lógico correlacionado.
- `CA-021-002` AuditLog não pode ser alterado pela role da aplicação.
- `CA-021-003` Segredos e campos redigidos não aparecem em log/export.
- `CA-021-004` Tenant acessa somente sua trilha; acesso global exige privilégio/justificativa.
- Testar cobertura de eventos, imutabilidade, redaction, volume, retenção e cross-tenant.

## Definition of Done

DoD comum, catálogo de eventos e matriz de retenção aprovados, alertas do pipeline ativos.

