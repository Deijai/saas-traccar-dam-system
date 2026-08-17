# ERD

O diagrama resume relações principais; tabelas auxiliares de sessão, outbox, pagamentos e vínculos temporais estão condensadas.

```mermaid
erDiagram
  TENANT ||--o{ MEMBERSHIP : has
  USER ||--o{ MEMBERSHIP : joins
  MEMBERSHIP }o--o{ ROLE : receives
  ROLE }o--o{ PERMISSION : grants
  TENANT ||--o{ CUSTOMER : serves
  CUSTOMER ||--o{ CUSTOMER_USER : authorizes
  USER ||--o{ CUSTOMER_USER : accesses
  CUSTOMER ||--o{ VEHICLE : owns
  TENANT ||--o{ DEVICE : controls
  VEHICLE ||--o{ VEHICLE_DEVICE_ASSIGNMENT : history
  DEVICE ||--o{ VEHICLE_DEVICE_ASSIGNMENT : history
  TENANT ||--o{ DRIVER : employs
  VEHICLE }o--o{ DRIVER : assigned
  TENANT ||--o{ SIM_CARD : controls
  DEVICE }o--o{ SIM_CARD : uses
  VEHICLE ||--o{ INSTALLATION : receives
  DEVICE ||--o{ INSTALLATION : installed
  VEHICLE ||--o{ MAINTENANCE : receives
  PLAN ||--o{ PLAN_VERSION : versions
  PLAN_VERSION ||--o{ SUBSCRIPTION : selected
  TENANT ||--o| SUBSCRIPTION : subscribes
  SUBSCRIPTION ||--o{ INVOICE : bills
  TENANT ||--|| BRANDING : presents
  TRACCAR_INTEGRATION ||--o{ TENANT : hosts
  TENANT ||--o{ TRACCAR_EXTERNAL_MAPPING : maps
  TRACCAR_INTEGRATION ||--o{ TRACCAR_EXTERNAL_MAPPING : resolves
  TENANT ||--o{ AUDIT_LOG : records
```

## Invariantes

- `Customer`, `Vehicle`, `Device`, `Driver`, `SimCard`, `Installation`, `Maintenance`, `Branding` e seus vínculos devem compartilhar o mesmo `tenantId`.
- Um device possui no máximo um veículo ativo e um SIM ativo.
- Um veículo possui no máximo um device ativo.
- Um tenant ativo possui integração Traccar saudável antes de provisionar devices.
- IDs externos são únicos por instância e tipo de entidade.

