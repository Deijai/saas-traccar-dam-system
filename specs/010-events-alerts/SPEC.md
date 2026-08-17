# SPEC 010 — Eventos e alertas

**Status:** draft  
**Objetivo:** receber eventos Traccar e entregar alertas configuráveis, deduplicados e auditáveis.

## Contexto e atores

Admins configuram regras/canais; operadores acompanham e reconhecem; clientes recebem somente alertas autorizados.

## Requisitos funcionais

- `RF-010-001` Listar/filtrar eventos por vehicle, tipo, severidade, período e status.
- `RF-010-002` Criar preferências/regras de alerta por tenant/customer/user/device.
- `RF-010-003` Enviar in-app, push e e-mail; SMS/WhatsApp dependem de provedor futuro.
- `RF-010-004` Reconhecer e comentar ocorrências quando configurado.
- `RF-010-005` Mostrar tentativas e falhas de entrega sem expor segredo.

## Requisitos não funcionais

- `RNF-010-001` Ingestão é idempotente por instância/external event ID.
- `RNF-010-002` Canais têm retry, dead-letter, rate limit e opt-out aplicável.
- `RNF-010-003` Tempestades são agregadas/deduplicadas por janela.

## Regras de negócio

- `RN-010-001` Evento só é associado após resolver external device para tenant.
- `RN-010-002` Severidade e canal seguem política versionada.
- `RN-010-003` Preferência não desabilita aviso legal/segurança obrigatório quando houver base apropriada.
- `RN-010-004` Grant revogado impede novas entregas.

## Modelo de dados

`EventReference`, `AlertRule`, `NotificationPreference`, `NotificationDelivery`, `EventAcknowledgement`; payload bruto é minimizado e retido por prazo definido.

## Endpoints

`GET /api/v1/events`; CRUD `/alert-rules` e `/notification-preferences`; `POST /events/{id}/acknowledge`; `GET /notification-deliveries`.

## Permissões e Traccar

`events:read|ack`, `alerts:read|manage`. Criar notifications no Traccar quando execução depender dele; manter correlação externa.

## Validações e erros

Tipos/canais em allowlist; destinatário deve pertencer ao tenant/customer. Provider falho não desfaz evento e marca entrega `FAILED/RETRYING`.

## Critérios de aceite e testes

- `CA-010-001` Evento duplicado gera uma ocorrência lógica.
- `CA-010-002` Alerta nunca chega a user sem grant vigente.
- `CA-010-003` Retry não duplica entrega além da semântica documentada.
- `CA-010-004` Tempestade respeita throttle/agregação.
- Testar dedupe, canais, preferência, revogação e falhas de provider.

## Definition of Done

DoD comum, templates versionados, métricas de entrega e política de retenção.

