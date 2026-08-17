# SPEC 009 — Histórico de posições

**Status:** draft  
**Objetivo:** consultar e reproduzir trajetos históricos com autorização e limites de retenção.

## Contexto e atores

Operadores e clientes finais consultam histórico dos vehicles permitidos; Traccar é a fonte de posições.

## Requisitos funcionais

- `RF-009-001` Consultar posições por vehicle/device e intervalo.
- `RF-009-002` Exibir rota, paradas, distância, velocidade e replay temporal.
- `RF-009-003` Exportar formatos aprovados de forma assíncrona.
- `RF-009-004` Aplicar timezone do usuário apenas na apresentação.

## Requisitos não funcionais

- `RNF-009-001` Intervalo, pontos e frequência são limitados por plano e proteção de carga.
- `RNF-009-002` Consultas longas são canceláveis e não bloqueiam realtime.
- `RNF-009-003` Exportações usam URLs curtas e autorizadas.

## Regras de negócio

- `RN-009-001` Intervalo não pode exceder retenção contratada nem futuro relevante.
- `RN-009-002` Autorização é validada na solicitação e novamente no download.
- `RN-009-003` Segmentos sem dados são indicados, não interpolados como fatos.
- `RN-009-004` Troca de device no período deve compor o histórico do vehicle pelos assignments.

## Modelo de dados

`VehicleDeviceAssignment`, `TraccarExternalMapping`, `ReportJob`, `ExportArtifact`; posições permanecem no Traccar.

## Endpoints

`GET /api/v1/vehicles/{id}/positions?from&to&cursor`, `/route-summary`; `POST /position-exports`; `GET /exports/{jobId}`.

## Permissões e Traccar

`tracking:history:read|export` mais grant. Consultar positions/reports da instância correta, particionando por assignments.

## Validações e erros

Datas ISO-8601 e `from < to`; período excessivo `422 HISTORY_RANGE_EXCEEDED`; sem retenção `410 HISTORY_EXPIRED`; Traccar indisponível `503` com retry seguro.

## Critérios de aceite e testes

- `CA-009-001` Histórico de vehicle trocado inclui apenas devices e intervalos correspondentes.
- `CA-009-002` Export não pode ser baixado por outro usuário/tenant.
- `CA-009-003` Timezone não altera instantes persistidos.
- `CA-009-004` Limites impedem consulta abusiva.
- Testar boundaries temporais, DST, paginação, grants, volume e expiração.

## Definition of Done

DoD comum, política de retenção decidida antes do status `ready`.

