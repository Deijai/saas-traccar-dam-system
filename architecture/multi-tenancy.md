# Multi-tenancy

## Estratégia

O MVP usa banco e schema compartilhados, com isolamento por linha. Toda tabela tenant-owned possui `tenant_id NOT NULL`. Entidades globais, como catálogo público de planos e instâncias Traccar, não recebem tenant.

## Resolução do tenant

1. JWT identifica `sub` e a sessão, não concede confiança a um `tenantId` arbitrário.
2. Middleware resolve host/subdomínio e membership ativa.
3. Guard valida que a membership pertence ao tenant resolvido.
4. Serviço/repositório recebe `TenantContext` obrigatório e injeta `tenantId` em todas as consultas e mutações.
5. Jobs carregam `tenantId` no payload e revalidam o estado do tenant antes de executar.

## Regras obrigatórias

- Não expor métodos de repositório tenant-owned sem `tenantId`.
- Chaves únicas de negócio devem ser compostas por `tenantId` quando a unicidade é local.
- Relações devem impedir vínculo entre registros de tenants diferentes; validar na aplicação e, quando possível, por chaves compostas no banco.
- Cache, locks, filas, arquivos, métricas e logs devem incluir namespace do tenant.
- Super Admin opera por endpoint e contexto explícitos; não contorna filtros silenciosamente.
- Respostas `404` são preferidas quando revelar a existência de recurso de outro tenant criaria enumeração.

## Defesa em profundidade

O MVP exige filtro de aplicação e testes automáticos cross-tenant. PostgreSQL Row-Level Security é recomendado após estabilizar o modelo e deve ser avaliado antes de produção; se ativado, a aplicação define `app.tenant_id` por transação e mantém conexão administrativa separada.

## Traccar compartilhado

Cada tenant possui grupo raiz e usuário gestor no Traccar. Dispositivos são associados ao grupo raiz e usuários finais recebem permissões explícitas. O atributo `dmaTenantId` auxilia reconciliação, mas não é mecanismo de autorização. A API valida ownership no SaaS antes de qualquer chamada ao Traccar.

