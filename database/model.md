# Modelo de dados

## Convenções

- PostgreSQL, Prisma e UUID v7/UUID nativo para IDs SaaS.
- Tabelas e colunas físicas em `snake_case`; modelos Prisma em singular PascalCase.
- Datas em `timestamptz` UTC; dinheiro em `numeric(19,4)` mais código ISO de moeda.
- Entidades mutáveis possuem `created_at`, `updated_at` e, quando necessário, `deleted_at`.
- Toda entidade tenant-owned possui `tenant_id NOT NULL` e índice iniciando por `tenant_id`.
- Soft delete não libera automaticamente identificadores externos ou únicos críticos.
- Segredos são cifrados; tokens são armazenados como hash.

## Núcleo e identidade

### Tenant

`id`, `legal_name`, `trade_name`, `document`, `slug`, `status`, `timezone`, `locale`, `traccar_integration_id`, timestamps. Índices: `UNIQUE(slug)`, `UNIQUE(document)` quando aplicável, `(status)`.

### User

Identidade global: `id`, `email_normalized`, `password_hash`, `name`, `phone`, `status`, `mfa_enabled`, `last_login_at`, timestamps. Índices: `UNIQUE(email_normalized)`, `(status)`.

### Membership, Role e Permission

`Membership(id, tenant_id, user_id, status, permissions_version)` com `UNIQUE(tenant_id,user_id)`. `Role` pode ser global de sistema ou customizado por tenant. `MembershipRole` e `RolePermission` são tabelas N:N com unicidade composta. Super Admin usa vínculo global separado, nunca uma membership tenant comum.

### Session e RefreshToken

Sessões registram contexto e revogação. Refresh tokens possuem `token_hash`, `family_id`, `expires_at`, `rotated_at`, `revoked_at` e índice por hash/família.

## Operação do tenant

### Customer

`id`, `tenant_id`, `type`, `name`, `document`, `email`, `phone`, `status`, endereço e timestamps. Índices: `(tenant_id,status)`, `UNIQUE(tenant_id,document)` quando preenchido. Acesso de usuário ao customer é N:N por `CustomerUser`.

### Vehicle

`id`, `tenant_id`, `customer_id`, `name`, `plate`, `vin`, `type`, `make`, `model`, `year`, `color`, `status`, timestamps. Índices: `(tenant_id,customer_id,status)`, `UNIQUE(tenant_id,plate)` quando preenchida.

### Device

`id`, `tenant_id`, `serial_number`, `unique_id`, `model`, `protocol`, `status`, `sync_status`, `last_seen_at`, timestamps. `unique_id` é único por instância Traccar, além de índice `(tenant_id,status)`.

### VehicleDeviceAssignment

Histórico temporal: `id`, `tenant_id`, `vehicle_id`, `device_id`, `started_at`, `ended_at`, `reason`. Apenas um vínculo ativo por veículo e por dispositivo, garantido por índices únicos parciais no SQL de migration.

### Driver e VehicleDriverAssignment

Motorista contém identidade operacional e validade de habilitação; vínculo temporal permite histórico e apenas um motorista principal ativo conforme regra do tenant.

### SimCard

`id`, `tenant_id`, `iccid`, `phone_number`, `carrier`, `apn`, `status`, `data_plan`, `expires_at`. `UNIQUE(tenant_id,iccid)` e vínculo temporal `DeviceSimAssignment` para trocas.

### Installation

`id`, `tenant_id`, `vehicle_id`, `device_id`, `technician_user_id`, `type`, `status`, agendamento, conclusão, local, checklist JSON validado, observações e evidências.

### Maintenance

`id`, `tenant_id`, `vehicle_id`, `device_id?`, `type`, `status`, prioridade, agenda, conclusão, custo, descrição e responsável. Índices por tenant/status/data.

## Comercial

### Plan e PlanVersion

Plano é identidade comercial; versão preserva preço, periodicidade, recursos e limites em JSON schema validado. `PlanVersion` é imutável depois de publicado.

### Subscription

`id`, `tenant_id`, `plan_version_id`, `status`, período, trial, cancelamento e IDs do provedor. Apenas uma assinatura não encerrada por tenant.

### Invoice e Payment

Fatura contém competência, vencimento, subtotal, descontos, impostos, total, moeda, status e external ID. Pagamentos são eventos próprios para suportar tentativas, estornos e conciliação. Webhooks são deduplicados por `(provider,event_id)`.

## White label e integração

### Branding e TenantDomain

Uma configuração ativa por tenant com assets e tokens de tema. Domínios possuem host normalizado globalmente único, status de verificação e dados de TLS.

### TraccarIntegration

Instância global: `id`, `name`, `base_url`, `websocket_url`, `encrypted_credentials`, `status`, `capacity`, timestamps. Segredos nunca aparecem em DTOs.

### TraccarExternalMapping

`id`, `tenant_id`, `integration_id`, `entity_type`, `entity_id`, `external_id BIGINT`, `sync_status`, `desired_hash`, `synced_hash`, `last_synced_at`, `last_error_code`. Unicidades: `(integration_id,entity_type,external_id)` e `(integration_id,entity_type,entity_id)`.

### OutboxEvent e IntegrationJob

Outbox é gravado na transação do domínio. Job registra tentativa, próximo retry, erro sanitizado, correlation ID e dead-letter.

## Governança

### AuditLog

Append-only: `id`, `tenant_id?`, `actor_user_id?`, `actor_type`, `action`, `resource_type`, `resource_id`, `result`, `reason`, `before`, `after`, `ip_hash`, `user_agent`, `correlation_id`, `created_at`. Particionar por tempo quando volume exigir.

### NotificationPreference e CommandRequest

Preferências governam canais e regras; comandos persistem intenção, autorização, payload sanitizado, idempotency key, external ID, estados e confirmação.

## Regras de modelagem

- Não usar JSON como substituto de relações principais; limitar a configurações versionadas e payloads variáveis.
- Não usar IDs Traccar como IDs públicos do SaaS.
- Consultas de listagem usam paginação por cursor quando dados crescem; offset é permitido somente em cadastros pequenos.
- Exclusão de tenant é workflow assíncrono com retenção, não `DELETE CASCADE` imediato.

