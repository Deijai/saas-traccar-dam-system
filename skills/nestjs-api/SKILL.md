---
name: nestjs-api
description: Implementar e revisar endpoints NestJS e TypeScript da API SaaS DMA conforme specs. Usar para controllers, DTOs, services, guards, OpenAPI, paginação, erros, validação e testes de API.
---

# NestJS API

## Fluxo obrigatório

1. Ler a spec funcional e `../../specs/README.md`.
2. Inspecionar `../../../api-saas-traccar-dma-system` e seguir suas versões/configurações reais.
3. Definir contrato `/api/v1`, DTOs de entrada/saída e códigos de erro antes do controller.
4. Implementar controller fino, application service transacional e adapters separados.
5. Aplicar auth, RBAC, `TenantContext`, validação allowlist e auditoria.
6. Gerar Swagger pelos DTOs e testar contrato, autorização e erros.

## Convenções

- Retornar `application/problem+json` conforme `../../specs/README.md`.
- Usar `201` para criação síncrona e `202` com job para integração assíncrona.
- Implementar paginação determinística; limitar `limit`, filtros e campos de ordenação.
- Não aceitar `tenantId`, role ou ownership do body como autoridade.
- Não expor modelo Prisma, segredo, credential, hash ou payload bruto do Traccar.
- Usar idempotency key em mutações críticas ou repetíveis.

## Verificação

Executar lint, typecheck/build e testes relevantes. Incluir testes E2E de tenant A contra recurso de tenant B e referenciar IDs `RF`, `RN` e `CA`.

