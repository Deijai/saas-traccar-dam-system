---
name: authorization-rbac
description: Projetar, implementar e testar RBAC e ownership no SaaS DMA System. Usar ao definir permissões, papéis, guards, policies, acesso de clientes a veículos ou proteção de ações administrativas e críticas.
---

# Authorization RBAC

## Fluxo obrigatório

1. Ler `../../specs/003-users-rbac/SPEC.md`, a spec do recurso e a arquitetura multi-tenant.
2. Montar tabela ator × ação × recurso × ownership × estado.
3. Definir permissão granular em catálogo versionado; adotar deny-by-default.
4. Avaliar tenant, membership ativa, permissão e grant de recurso no servidor.
5. Impedir delegação acima dos privilégios do ator e proteger o último admin.
6. Incrementar `permissionsVersion`, invalidar cache e sincronizar grants Traccar.

## Guardrails

- Não tratar esconder botão como autorização.
- Não confiar em roles/permissions contidos apenas em token antigo.
- Separar leitura, alteração, exportação, custos e comandos críticos.
- Retornar `404` para recurso alheio quando apropriado.
- Auditar mudanças de papel, grants, elevação e acesso global.

## Verificação

Criar testes tabelados para cada policy e E2E com Super Admin, admin, operador, cliente e dois tenants. Verificar revogação durante sessão e conexão realtime.

