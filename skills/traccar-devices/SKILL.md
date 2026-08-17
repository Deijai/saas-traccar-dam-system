---
name: traccar-devices
description: Implementar o ciclo de vida de devices, chips, assignments e provisionamento Traccar da DMA. Usar em inventário, uniqueId, vínculo a veículo, primeiro sinal, troca, remoção ou capabilities.
---

# Traccar Devices

## Fontes

Ler `../../specs/005-vehicles/SPEC.md`, `../../specs/006-devices/SPEC.md`, `../../flows/device-provisioning.md` e a spec 007.

## Fluxo obrigatório

1. Validar tenant, plano, `uniqueId`, estado de vehicle/device/SIM e disponibilidade.
2. Persistir assignment temporal e outbox transacionalmente.
3. Provisionar device no grupo raiz do tenant e aplicar grants.
4. Manter status SaaS separado de `syncStatus` e status de conectividade.
5. Resolver primeiro sinal apenas pelo mapping externo correto.
6. Em troca, encerrar intervalos antigos antes de criar novos e revogar permissions.

## Invariantes

- Um vehicle possui no máximo um device ativo.
- Um device possui no máximo um vehicle e um SIM ativos.
- `uniqueId` é único na instância Traccar, protegido contra concorrência.
- Histórico de posição pertence ao assignment vigente no timestamp.
- Retry de provisionamento não duplica objeto externo.
- Device de outro tenant nunca é vinculável, mesmo com ID conhecido.

## Verificação

Testar máquina de estados, índices parciais, concorrência, limite do plano, importação idempotente, troca, primeiro sinal incorreto e reconciliação.

