# SPEC 015 — Manutenção

**Status:** draft  
**Objetivo:** planejar e registrar manutenção de veículo, device e instalação.

## Contexto e atores

Operadores abrem ordens; técnicos executam; admins consultam custo/SLA; customers acompanham escopo autorizado.

## Requisitos funcionais

- `RF-015-001` Criar, priorizar, agendar, atribuir e acompanhar manutenção.
- `RF-015-002` Relacionar vehicle, device, instalação anterior, sintomas, diagnóstico e solução.
- `RF-015-003` Registrar peças, custos, evidências e indisponibilidade.
- `RF-015-004` Trocar device/SIM usando workflows de assignment.
- `RF-015-005` Criar manutenção preventiva por data, odômetro ou regra suportada.

## Requisitos não funcionais

- `RNF-015-001` Estado e custos são auditáveis; valores usam decimal/moeda.
- `RNF-015-002` Alertas preventivos são idempotentes.
- `RNF-015-003` Upload segue controles da spec 014.

## Regras de negócio

- `RN-015-001` Estados: `OPEN`, `SCHEDULED`, `IN_PROGRESS`, `WAITING_PART`, `COMPLETED`, `CANCELED`.
- `RN-015-002` Conclusão exige diagnóstico/solução e itens obrigatórios.
- `RN-015-003` Device em manutenção pode suspender comandos e gerar estado visual.
- `RN-015-004` Troca não reatribui histórico de posição antigo ao novo device fora do intervalo.

## Modelo de dados

`Maintenance`, `MaintenanceItem`, `MaintenanceEvidence`, `Vehicle`, `Device`, assignments e `AuditLog`; índices por tenant/status/schedule/asset.

## Endpoints

CRUD `/api/v1/maintenances`; `POST /{id}/assign|start|items|complete|cancel`; `GET /assets/{type}/{id}/maintenance-history`.

## Permissões e Traccar

`maintenance:read|create|execute|costs:read|complete`. Mudança de device aciona specs 006/007; modo manutenção pode atualizar status SaaS sem alterar telemetria histórica.

## Validações e erros

Asset deve pertencer ao tenant; custo/moeda válidos; transição inválida `409 INVALID_MAINTENANCE_STATE`; fechamento incompleto `422 MAINTENANCE_DATA_REQUIRED`.

## Critérios de aceite e testes

- `CA-015-001` Histórico reúne manutenções do asset correto.
- `CA-015-002` Papel sem custo não recebe valores nem em exportação.
- `CA-015-003` Troca de device preserva intervalos e dispara sync.
- `CA-015-004` Regra preventiva não duplica ordem.
- Testar estados, PII/custos, scheduling, troca e concorrência.

## Definition of Done

DoD comum e regras preventivas iniciais definidas.

