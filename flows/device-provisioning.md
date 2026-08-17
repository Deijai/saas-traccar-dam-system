# Fluxo — provisionamento do dispositivo

```mermaid
stateDiagram-v2
  [*] --> INVENTORY
  INVENTORY --> ASSIGNED: vincular a veículo
  ASSIGNED --> PROVISIONING: solicitar
  PROVISIONING --> WAITING_SIGNAL: Traccar criado e permissões aplicadas
  PROVISIONING --> SYNC_ERROR: falha permanente
  SYNC_ERROR --> PROVISIONING: retry
  WAITING_SIGNAL --> ACTIVE: primeira posição válida
  ACTIVE --> MAINTENANCE
  MAINTENANCE --> ACTIVE
  ACTIVE --> REMOVED: desvincular
```

## Passos

1. Validar `uniqueId`, tenant, veículo, disponibilidade do device e limite do plano.
2. Criar assignment temporal e outbox em uma transação.
3. Criar device Traccar, associar ao grupo raiz e conceder permissões a usuários autorizados.
4. Aguardar posição/evento correspondente ao external ID.
5. Ao primeiro sinal, atualizar `lastSeenAt`, status e dados técnicos disponíveis.

Troca de device encerra o assignment anterior, revoga permissões antigas e cria novo provisionamento sem perder histórico do veículo.

