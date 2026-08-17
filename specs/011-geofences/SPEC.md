# SPEC 011 — Cercas eletrônicas

**Status:** draft  
**Objetivo:** gerir geofences tenant-scoped e associá-las a vehicles/devices com eventos confiáveis.

## Contexto e atores

Admins/operadores desenham áreas; clientes finais podem consultar ou editar conforme plano/papel.

## Requisitos funcionais

- `RF-011-001` Criar, editar, listar, ativar, arquivar e visualizar geofence.
- `RF-011-002` Suportar círculo, polígono e formatos aceitos pelo Traccar.
- `RF-011-003` Associar geofence a devices/groups autorizados.
- `RF-011-004` Configurar alertas de entrada e saída.
- `RF-011-005` Sincronizar e reconciliar com Traccar.

## Requisitos não funcionais

- `RNF-011-001` Geometrias têm limites de vértices, área e payload.
- `RNF-011-002` Coordenadas usam WGS84 e validação geoespacial.
- `RNF-011-003` Atualização é idempotente e não cria cerca duplicada.

## Regras de negócio

- `RN-011-001` Nome é único por tenant entre cercas ativas, se política aprovada.
- `RN-011-002` Associação exige ownership de ambos os lados.
- `RN-011-003` Arquivar revoga associações/notifications externas sem apagar histórico de eventos.
- `RN-011-004` Limite de geofences segue plano.

## Modelo de dados

`Geofence`, `GeofenceDevice`, `AlertRule`, `TraccarExternalMapping`; geometria em PostGIS é recomendada se consultas locais forem necessárias, senão formato canônico validado.

## Endpoints

CRUD `/api/v1/geofences`; `PUT /{id}/devices`; `POST /{id}/retry-sync`; `GET /{id}/events`.

## Permissões e Traccar

`geofences:read|create|update|archive|assign`; criar geofence/permissions/notifications correspondentes no Traccar.

## Validações e erros

Polígono fechado, não autointersectante conforme biblioteca adotada; raio positivo; limites `409 PLAN_GEOFENCE_LIMIT`; geometria inválida `422 INVALID_GEOMETRY`.

## Critérios de aceite e testes

- `CA-011-001` Cerca de tenant A não é associável a device de B.
- `CA-011-002` Edição converge para um recurso Traccar.
- `CA-011-003` Entrada/saída aparece somente a usuários autorizados.
- `CA-011-004` Arquivamento preserva eventos e remove execução futura.
- Testar geometria, limites, sync, concorrência e isolamento.

## Definition of Done

DoD comum e compatibilidade geométrica validada contra Traccar.

