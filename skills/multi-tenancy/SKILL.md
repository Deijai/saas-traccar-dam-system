---
name: multi-tenancy
description: Implementar e auditar isolamento multi-tenant do SaaS DMA System. Usar em queries, APIs, caches, jobs, WebSockets, arquivos, integrações Traccar ou qualquer fluxo que processe dados de uma empresa.
---

# Multi-tenancy

## Fluxo obrigatório

1. Ler `../../architecture/multi-tenancy.md` e a spec relacionada.
2. Classificar cada recurso como global, tenant-owned ou explicitamente compartilhado.
3. Derivar tenant da sessão/membership/host verificado; ignorar tenant informado pelo cliente como autoridade.
4. Propagar `TenantContext` por controller, service, repository, job e evento.
5. Namespacear cache, lock, fila, arquivo, canal WebSocket, métrica e mapping externo.
6. Criar testes negativos usando dois tenants com IDs plausíveis.

## Checklist de isolamento

- Filtrar leitura, update, delete, count, aggregate e existência por tenant.
- Validar ambos os lados de toda relação.
- Evitar lookup global seguido de checagem tardia.
- Retornar `404` quando a existência de recurso alheio não deve ser revelada.
- Revalidar autorização em download, job e mensagem realtime, não apenas na criação.
- Exigir contexto/justificativa auditada para operação global de Super Admin.
- No Traccar, validar mapping e ownership SaaS; não confiar apenas em atributo `dmaTenantId`.

## Saída

Relatar superfícies revisadas, consultas protegidas, testes cross-tenant e riscos residuais. Bloquear release ao detectar qualquer caminho sem tenant explícito.

