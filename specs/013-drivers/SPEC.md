# SPEC 013 — Motoristas

**Status:** draft  
**Objetivo:** gerir motoristas e seus vínculos temporais com veículos.

## Contexto e atores

Operadores mantêm motoristas; clientes consultam conforme contrato; motorista não recebe login automaticamente.

## Requisitos funcionais

- `RF-013-001` Criar, listar, editar, arquivar e pesquisar drivers.
- `RF-013-002` Registrar habilitação, contatos e vencimentos permitidos.
- `RF-013-003` Associar/desassociar vehicle com período e tipo de vínculo.
- `RF-013-004` Alertar vencimento de habilitação/documento.
- `RF-013-005` Consultar histórico de veículos do motorista.

## Requisitos não funcionais

- `RNF-013-001` Documentos e contatos são PII com masking e acesso mínimo.
- `RNF-013-002` Vínculos concorrentes respeitam invariantes definidas pelo tenant.

## Regras de negócio

- `RN-013-001` Documento é único por tenant quando informado.
- `RN-013-002` Driver arquivado não recebe novo assignment.
- `RN-013-003` Um vehicle tem no máximo um motorista principal ativo; motoristas secundários dependem de política.
- `RN-013-004` Expiração gera alerta, não bloqueio automático, salvo política explícita.

## Modelo de dados

`Driver`, `DriverDocument`, `VehicleDriverAssignment`, `Vehicle`, `AlertRule`; índices tenant/status/documento/validade.

## Endpoints

CRUD `/api/v1/drivers`; `POST /{id}/vehicle-assignments`; `PATCH /assignments/{id}/end`; `GET /{id}/timeline`.

## Permissões e Traccar

`drivers:read|create|update|archive|assign`. Se drivers forem espelhados no Traccar, usar mapping e sync pela spec 007; não é requisito obrigatório do primeiro slice.

## Validações e erros

Datas coerentes, vehicle no mesmo tenant e intervalos válidos. Duplicidade `409 DRIVER_DOCUMENT_EXISTS`; conflito `409 DRIVER_ASSIGNMENT_CONFLICT`.

## Critérios de aceite e testes

- `CA-013-001` PII não aparece a papel sem permissão.
- `CA-013-002` Assignment cross-tenant ou sobreposto inválido é rejeitado.
- `CA-013-003` Histórico permanece após arquivamento.
- `CA-013-004` Vencimento gera alerta uma vez conforme janela.
- Testar PII, temporalidade, concorrência e alertas.

## Definition of Done

DoD comum e política de documentos/retenção validada.

