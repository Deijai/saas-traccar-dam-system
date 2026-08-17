# Fluxo — onboarding do tenant

```mermaid
sequenceDiagram
  actor SA as Super Admin
  participant API as API SaaS
  participant DB as PostgreSQL
  participant W as Worker
  participant T as Traccar
  SA->>API: cria tenant + admin + plano
  API->>DB: transação + outbox
  API-->>SA: 202 provisioning
  W->>T: cria grupo raiz e usuário gestor
  T-->>W: external IDs
  W->>DB: mapeamentos + tenant ACTIVE
  API-->>SA: status concluído
```

## Regras

1. Validar documento, slug, domínio e disponibilidade do plano.
2. Criar tenant em `PROVISIONING`, membership admin e assinatura na mesma transação lógica.
3. Selecionar instância Traccar por capacidade/região.
4. Provisionar grupo raiz e usuário gestor com retry idempotente.
5. Enviar convite somente depois de o tenant estar operacional.
6. Falha permanente mantém diagnóstico seguro e permite retry/compensação pelo Super Admin.

## Resultado

Tenant `ACTIVE`, admin apto a autenticar, branding padrão DMA, limites carregados e mapeamentos Traccar válidos.

