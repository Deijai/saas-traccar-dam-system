# SPEC 005 — Veículos

**Status:** draft  
**Objetivo:** administrar ativos rastreados, ownership e vínculos temporais.

## Contexto e atores

Operadores cadastram veículos de customers; cliente final consulta os autorizados; instaladores atualizam apenas dados operacionais permitidos.

## Requisitos funcionais

- `RF-005-001` Criar, listar, editar, arquivar e pesquisar vehicles.
- `RF-005-002` Vincular vehicle a customer do mesmo tenant.
- `RF-005-003` Consultar device, SIM, motorista, instalação e manutenção atuais/históricos.
- `RF-005-004` Transferir vehicle entre customers do mesmo tenant com auditoria e revisão de grants.

## Requisitos não funcionais

- `RNF-005-001` Listas suportam filtros por customer, status, plate e device.
- `RNF-005-002` Mudanças de ownership e assignment são transacionais.

## Regras de negócio

- `RN-005-001` Plate é única por tenant quando informada e normalizada.
- `RN-005-002` Um vehicle tem no máximo um device ativo.
- `RN-005-003` Transferência revoga grants do customer anterior antes de conceder novos.
- `RN-005-004` Arquivamento encerra acesso ao vivo, mas preserva histórico pela retenção.

## Modelo de dados

`Vehicle`, `Customer`, `VehicleDeviceAssignment`, `VehicleDriverAssignment`, `UserVehicleGrant`. Índices `(tenant_id,customer_id,status)` e `UNIQUE(tenant_id,plate)` parcial.

## Endpoints

CRUD `/api/v1/vehicles`; `POST /{id}/transfer`; `GET /{id}/assignments|timeline`; grants são geridos pela spec 003.

## Permissões e Traccar

`vehicles:read|create|update|transfer|archive`. Vehicle não exige objeto separado no Traccar; device espelha nome/categoria do vehicle e permissões acompanham grants.

## Validações e erros

Customer precisa estar ativo e no tenant. VIN/plate seguem normalização sem impor formato brasileiro universal. Conflitos retornam `409 VEHICLE_PLATE_EXISTS` ou `VEHICLE_ALREADY_ASSIGNED`.

## Critérios de aceite e testes

- `CA-005-001` Vínculo cross-tenant é impossível.
- `CA-005-002` Duas atribuições ativas concorrentes não são persistidas.
- `CA-005-003` Transferência ajusta grants e gera sync Traccar.
- `CA-005-004` Histórico mantém intervalos sem sobreposição.
- Testar índices parciais, concorrência, ownership e sync.

## Definition of Done

DoD comum e invariantes de assignment garantidas no banco e serviço.

