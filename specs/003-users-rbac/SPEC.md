# SPEC 003 — Usuários e RBAC

**Status:** draft
**Slice Etapa 1 (memberships e roles fixas):** ready
**Versão:** 1.0
**Dependências:** 001, 002, 021 e ADR 003/004
**Objetivo:** gerenciar membros, papéis e permissões com menor privilégio.

## Contexto e atores

Super Admin possui permissões globais. Admin do tenant gerencia membros locais. Operadores e clientes finais recebem somente capacidades necessárias.

## Requisitos funcionais

- `RF-003-001` Convidar, listar, editar, desativar e reativar membros.
- `RF-003-002` Atribuir papéis predefinidos do catálogo versionado.
- `RF-003-003` Consultar permissões efetivas; papéis customizados ficam fora do MVP.
- `RF-003-004` Restringir clientes finais a customers/veículos explícitos.
- `RF-003-005` Exibir matriz efetiva de permissões e origem de cada concessão.

## Requisitos não funcionais

- `RNF-003-001` Autorização é deny-by-default e centralizada em guards/policies.
- `RNF-003-002` Alteração incrementa `permissionsVersion` e invalida cache/sessão em segundos.
- `RNF-003-003` Testes cobrem matriz papel × ação × ownership × tenant.

## Regras de negócio

- `RN-003-001` Papéis fixos do MVP: `TENANT_ADMIN`, `OPERATOR`, `FINANCE`, `INSTALLER`, `CUSTOMER_ADMIN`, `CUSTOMER_VIEWER`.
- `RN-003-002` Último admin ativo do tenant não pode ser removido.
- `RN-003-003` Cliente final exige vínculo `CustomerUser` e grants de veículo.
- `RN-003-004` Permissão de comando crítico é separada da permissão comum.

## Modelo de dados

`Membership`, `Role`, `Permission`, `MembershipRole`, `RolePermission`, `CustomerUser`, `UserVehicleGrant`. Unicidades sempre compostas por tenant quando locais.

## Endpoints

`/api/v1/users`, `/invites`, `/roles`, `/permissions`, `/memberships/{id}/roles`, `/customers/{id}/users` e `/vehicles/{id}/grants` com verbos REST apropriados.

No MVP, `/roles` e `/permissions` são somente leitura; não existem endpoints de criação/edição de role. O contrato normativo está em `../../contracts/openapi/phase-1.openapi.json`.

## Permissões e Traccar

Namespaces: `users:*`, `roles:*`, `customers:access:*`, `vehicles:access:*`. Mudanças de grants geram jobs para atualizar permissões de usuário/device no Traccar.

## Validações, erros e fluxos

Convite expira e é de uso único. Papel de outro tenant retorna `404`. Escalada proibida retorna `403 PERMISSION_ESCALATION_DENIED`; último admin `409 LAST_TENANT_ADMIN`.

## Critérios de aceite e testes

- `CA-003-001` Operador não concede privilégios acima dos próprios.
- `CA-003-002` Revogação bloqueia acesso SaaS e agenda revogação Traccar.
- `CA-003-003` Cliente vê somente vehicles explicitamente concedidos.
- `CA-003-004` IDs de outro tenant não revelam existência.
- Testar tabela de decisão, cache invalidado, convites concorrentes e sync Traccar.

## Definition of Done

DoD comum e catálogo de permissões versionado e documentado no OpenAPI/UI.

## Catálogo mínimo da Etapa 1

`tenant:profile:read`, `tenant:profile:update`, `users:read`, `users:invite`, `users:update`, `users:disable`, `roles:read`, `roles:assign`, `billing:read`, `billing:manage`, `support:access`, `audit:read` e `audit:export`.

Permissions dos módulos posteriores são acrescentadas pela respectiva spec. O catálogo é seed versionado, não dado livre enviado pelo cliente.

## Regras de atribuição

- Somente `TENANT_ADMIN` com `roles:assign` atribui roles no tenant.
- Ninguém atribui permission fora de uma role permitida pelo catálogo.
- `TENANT_ADMIN` não remove a última membership administrativa ativa.
- `CUSTOMER_ADMIN` e `CUSTOMER_VIEWER` exigem `CustomerUser`; seus grants não abrangem todo o tenant implicitamente.
- Alterar roles, status ou grants incrementa `permissionsVersion` atomicamente e produz evento/outbox.

## Eventos de domínio e auditoria

`membership.invited`, `membership.activated`, `membership.updated`, `membership.disabled`, `membership.role.assigned`, `membership.role.revoked`, `resource.grant.created` e `resource.grant.revoked`.

## Bloqueadores para a spec completa ficar ready

Specs 004, 005 e 007 precisam fechar grants de customer/vehicle e sincronização de permissões Traccar. O contrato da Etapa 1 cobre memberships, roles e permissions fixas.
