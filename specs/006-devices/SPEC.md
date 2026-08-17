# SPEC 006 — Dispositivos

**Status:** draft  
**Objetivo:** gerir inventário, vínculo e ciclo de vida de rastreadores e chips.

## Contexto e atores

Operação e instalação controlam devices; customer somente consulta dados seguros. A spec inclui SIM/Chip como subdomínio por estar diretamente ligado ao provisionamento.

## Requisitos funcionais

- `RF-006-001` Cadastrar/importar devices por serial e `uniqueId`.
- `RF-006-002` Listar estado de inventário, sync, conectividade e último sinal.
- `RF-006-003` Vincular/desvincular/trocar device de vehicle com histórico.
- `RF-006-004` Cadastrar chips e manter assignment temporal ao device.
- `RF-006-005` Desativar, colocar em manutenção e reativar device.
- `RF-006-006` Acompanhar primeiro sinal GPS e erro de provisionamento.

## Requisitos não funcionais

- `RNF-006-001` Importação é assíncrona, idempotente e fornece erros por linha.
- `RNF-006-002` `uniqueId` é protegido contra corrida e duplicidade global na instância.
- `RNF-006-003` Dados de SIM são tratados como sensíveis e mascarados conforme papel.

## Regras de negócio

- `RN-006-001` Estados: `INVENTORY`, `ASSIGNED`, `PROVISIONING`, `WAITING_SIGNAL`, `ACTIVE`, `MAINTENANCE`, `DISABLED`, `REMOVED`.
- `RN-006-002` Plano deve permitir novo device ativo.
- `RN-006-003` Device e vehicle precisam pertencer ao mesmo tenant e estar disponíveis.
- `RN-006-004` Apenas um vehicle e um SIM ativos por device.
- `RN-006-005` Desvínculo revoga permissões Traccar correspondentes.

## Modelo de dados

`Device`, `VehicleDeviceAssignment`, `SimCard`, `DeviceSimAssignment`, `Installation`, `TraccarExternalMapping`, `IntegrationJob`.

## Endpoints

CRUD `/api/v1/devices` e `/sim-cards`; `POST /devices/imports`, `/{id}/assign`, `/unassign`, `/retry-sync`; `GET /{id}/status|assignments`.

## Permissões e Traccar

`devices:*`, `sim-cards:*`. Provisionar device, grupo e permissões via spec 007. O cliente final nunca edita `uniqueId`, protocolo ou comandos técnicos.

## Validações e erros

`uniqueId` obrigatório e allowlist de caracteres/tamanho; modelo/protocolo compatíveis; limite excedido `409 PLAN_DEVICE_LIMIT`; duplicidade `409 DEVICE_UNIQUE_ID_EXISTS`; sync falho `422 TRACCAR_PROVISIONING_FAILED`.

## Critérios de aceite e testes

- `CA-006-001` Device só fica `WAITING_SIGNAL` após sync completo.
- `CA-006-002` Primeiro sinal correto ativa o device sem ativar outro tenant.
- `CA-006-003` Troca encerra assignment anterior e preserva histórico.
- `CA-006-004` Importação repetida não duplica devices.
- Testar máquina de estados, concorrência, limite, importação e reconciliação.

## Definition of Done

DoD comum, catálogo inicial de modelos/protocolos e runbook de troca disponíveis.

