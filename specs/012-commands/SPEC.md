# SPEC 012 — Comandos

**Status:** draft  
**Objetivo:** enviar comandos permitidos a rastreadores com segurança, idempotência e rastreabilidade.

## Contexto e atores

Operadores e clientes autorizados enviam comandos. Bloqueio/desbloqueio e equivalentes são críticos e sujeitos a controles extras.

## Requisitos funcionais

- `RF-012-001` Listar comandos suportados por modelo/protocolo/device.
- `RF-012-002` Solicitar comando com parâmetros validados e idempotency key.
- `RF-012-003` Confirmar comando crítico, motivo e MFA recente/aprovação conforme política.
- `RF-012-004` Acompanhar estados `REQUESTED`, `APPROVED`, `SENT`, `DELIVERED`, `ACKNOWLEDGED`, `FAILED`, `EXPIRED`, `CANCELED`.
- `RF-012-005` Auditar decisão, envio e resultado.

## Requisitos não funcionais

- `RNF-012-001` Credenciais e parâmetros secretos nunca aparecem em logs.
- `RNF-012-002` Retry automático ocorre apenas quando semântica do comando é segura.
- `RNF-012-003` Rate limit por user, tenant, device e tipo.
- `RNF-012-004` UI torna alvo, consequência e estado inequívocos.

## Regras de negócio

- `RN-012-001` Device, vehicle, user e comando devem compartilhar tenant/grant.
- `RN-012-002` Comando crítico exige permissão dedicada e confirmação explícita; política pode exigir dupla aprovação.
- `RN-012-003` Inadimplência/suspensão segue política emergencial documentada.
- `RN-012-004` Não declarar sucesso até receber estado correspondente do Traccar/device.
- `RN-012-005` Catálogo allowlist substitui comandos arbitrários por padrão.

## Modelo de dados

`CommandDefinition`, `DeviceCapability`, `CommandRequest`, `CommandApproval`, `AuditLog`, external command ID e idempotency key única por tenant.

## Endpoints

`GET /api/v1/devices/{id}/commands`; `POST /api/v1/commands`; `POST /commands/{id}/confirm|approve|cancel`; `GET /commands/{id}`.

## Permissões e Traccar

`commands:read|send` e por tipo `commands:critical:block|unblock`. Adapter converte comando canônico para Traccar e acompanha resposta/evento.

## Validações e erros

Device desativado/offline conforme política `409 DEVICE_NOT_COMMANDABLE`; capacidade ausente `422 COMMAND_UNSUPPORTED`; confirmação expirada `410 COMMAND_CONFIRMATION_EXPIRED`; duplicata retorna solicitação original.

## Critérios de aceite e testes

- `CA-012-001` Repetição com mesma chave não envia duas vezes.
- `CA-012-002` Usuário sem grant/permissão nunca dispara comando.
- `CA-012-003` Comando crítico só envia após todos os controles configurados.
- `CA-012-004` Falha/timeout não é mostrado como sucesso.
- Testar matriz de autorização, concorrência, confirmação, adapter e falhas ambíguas.

## Definition of Done

DoD comum, threat model específico, catálogo aprovado por dispositivo e runbook de incidente.

