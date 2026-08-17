# SPEC 014 — Instalações

**Status:** draft  
**Objetivo:** controlar ordens de instalação, troca e retirada de rastreadores com evidências.

## Contexto e atores

Operador agenda; técnico executa; admin aprova exceções; customer acompanha status permitido.

## Requisitos funcionais

- `RF-014-001` Criar/agendar/atribuir ordem de instalação.
- `RF-014-002` Registrar checklist, device, SIM, vehicle, fotos/documentos e localização autorizada.
- `RF-014-003` Executar teste de comunicação e confirmar primeiro sinal.
- `RF-014-004` Concluir, cancelar ou reprovar com motivo.
- `RF-014-005` Suportar instalação, troca, remoção e reinstalação.

## Requisitos não funcionais

- `RNF-014-001` Uploads têm antivírus, tipo/tamanho allowlist e acesso assinado.
- `RNF-014-002` App/tela suporta perda temporária de conexão sem duplicar conclusão.
- `RNF-014-003` Checklist é versionado para preservar evidência.

## Regras de negócio

- `RN-014-001` Estados seguem transições `DRAFT→SCHEDULED→IN_PROGRESS→WAITING_SIGNAL→COMPLETED`, com `CANCELED/FAILED`.
- `RN-014-002` Conclusão exige itens obrigatórios e vínculo device/vehicle válido.
- `RN-014-003` Troca encerra assignment anterior e provisiona o novo.
- `RN-014-004` Técnico só acessa ordens atribuídas, salvo permissão superior.

## Modelo de dados

`Installation`, `InstallationChecklist`, `InstallationEvidence`, assignments de vehicle/device/SIM, `IntegrationJob` e `AuditLog`.

## Endpoints

CRUD `/api/v1/installations`; `POST /{id}/assign-technician|start|evidence|test-signal|complete|cancel`.

## Permissões e Traccar

`installations:read|schedule|execute|approve|cancel`. Teste consulta/provisiona via specs 006/007 e posição inicial pela 008.

## Validações e erros

Agenda, técnico, inventory e ownership válidos. Conclusão sem sinal quando obrigatório retorna `409 FIRST_SIGNAL_REQUIRED`; upload inválido `422 EVIDENCE_REJECTED`.

## Critérios de aceite e testes

- `CA-014-001` Técnico enxerga somente ordem atribuída.
- `CA-014-002` Conclusão repetida é idempotente.
- `CA-014-003` Troca mantém timeline e revoga device anterior.
- `CA-014-004` Evidência fica privada e auditada.
- Testar máquina de estados, offline/retry, uploads, assignments e primeiro sinal.

## Definition of Done

DoD comum, checklist inicial aprovado e política de retenção de evidências.

