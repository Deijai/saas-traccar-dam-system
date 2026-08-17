# SPEC 008 — Rastreamento ao vivo

**Status:** draft  
**Objetivo:** entregar posição e estado recentes em tempo real somente a usuários autorizados.

## Contexto e atores

Operadores monitoram frota do tenant; clientes finais monitoram vehicles concedidos. O Traccar fornece telemetria e a API/gateway filtra o fan-out.

## Requisitos funcionais

- `RF-008-001` Exibir mapa e lista com última posição, ignição, movimento, velocidade, direção, bateria e horário quando disponíveis.
- `RF-008-002` Assinar atualizações de posição/evento por WebSocket autenticado.
- `RF-008-003` Filtrar, agrupar e focar vehicles autorizados.
- `RF-008-004` Indicar online, offline, desconhecido e comunicação atrasada.
- `RF-008-005` Recarregar snapshot após reconexão.

## Requisitos não funcionais

- `RNF-008-001` Latência p95 Traccar→cliente e capacidade serão SLOs medidos antes de PRD.
- `RNF-008-002` Gateway suporta escala horizontal via Redis e backpressure.
- `RNF-008-003` Token expira/revoga também em conexão aberta.
- `RNF-008-004` Coordenadas e payloads pessoais não entram em logs comuns.

## Regras de negócio

- `RN-008-001` Entregar somente devices ativos e autorizados no instante da mensagem.
- `RN-008-002` Timestamp/position ID impede regressão visual por mensagem fora de ordem.
- `RN-008-003` Status online segue combinação configurada de Traccar e limiar de último sinal.
- `RN-008-004` Grant revogado encerra assinatura imediatamente.

## Modelo de dados

Não duplicar stream integral. Usar `Device.lastSeenAt`, cache de snapshot e mapeamentos externos; preferências de mapa podem ser persistidas por usuário.

## Endpoints

`GET /api/v1/tracking/snapshot`, `/devices/{id}/position`; `WS /api/v1/realtime` com mensagens `subscribe`, `unsubscribe`, `position`, `event`, `device-status`, `error` e heartbeat versionados.

## Permissões e Traccar

`tracking:live:read` mais grant do vehicle/device. Consumir REST/WebSocket Traccar pela spec 007.

## Validações e erros

Limitar quantidade de subscriptions; ID não autorizado é ignorado/negado sem revelar ownership; indisponibilidade retorna snapshot stale sinalizado e `503 REALTIME_UNAVAILABLE` quando não há serviço.

## Critérios de aceite e testes

- `CA-008-001` Posição aparece apenas para sessões autorizadas.
- `CA-008-002` Revogar grant interrompe mensagens sem reconectar.
- `CA-008-003` Reconexão restaura snapshot e deltas sem regressão.
- `CA-008-004` Mensagem externa desconhecida é descartada e medida.
- Testes de carga, reconnect storm, ordem, expiração de token e cross-tenant.

## Definition of Done

DoD comum, SLO/capacidade registrados e dashboards de conexão, lag e descarte.

