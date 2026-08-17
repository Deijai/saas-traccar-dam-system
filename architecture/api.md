# Arquitetura da API

## Stack e organização

NestJS + TypeScript, Prisma + PostgreSQL, Redis, Swagger/OpenAPI e workers. A API inicia como modular monolith com módulos `identity`, `tenancy`, `customers`, `fleet`, `devices`, `operations`, `billing`, `branding`, `traccar`, `reports` e `audit`.

Cada módulo separa:

```text
domain/          entidades, invariantes e policies puras
application/     casos de uso, ports, transações e DTOs internos
infrastructure/  Prisma, Redis, Traccar, providers e filas
presentation/    controllers, DTOs HTTP, guards e OpenAPI
```

A regra de dependência está detalhada em `clean-architecture.md`. `domain` não importa NestJS, Prisma, Stripe, Redis ou Traccar. `application` define ports; `infrastructure` fornece adapters; o módulo de composição conecta implementações às portas.

## Convenções REST

- Base `/api/v1`; substantivos plurais, JSON e datas ISO-8601 UTC.
- `GET` seguro; `POST` cria/aciona; `PATCH` altera parcialmente; `DELETE` arquiva/revoga quando domínio exige histórico.
- `201 Created` mais `Location` para criação síncrona; `202 Accepted` mais `jobId/statusUrl` para workflow assíncrono.
- `204 No Content` para mutação concluída sem representação.
- `Idempotency-Key` obrigatória em onboarding, billing e comandos; recomendada em provisionamento.
- ETag/controle otimista deve ser usado onde edição concorrente causa perda relevante.

## DTOs e validação

DTOs aceitam somente campos allowlisted e usam validação/transformação explícita. DTO de resposta é separado do Prisma e do Traccar. IDs são UUIDs SaaS; external IDs nunca fazem parte do contrato público comum. `tenantId`, roles, preço calculado, status técnico e campos auditáveis não são definidos livremente pelo cliente.

## Paginação, filtros e ordenação

Listas de alto volume usam cursor opaco e ordenação estável com desempate por ID. Cadastros pequenos podem usar offset quando documentado. `limit` padrão 25, máximo inicial 100. Filtros e `sort` usam allowlist por endpoint. Resposta por cursor contém `data` e `pageInfo { nextCursor, hasNextPage }`; total só é calculado quando necessário.

## Autenticação e autorização

Guard autentica sessão e resolve `TenantContext`; policy valida permission, ownership, estado e entitlement. Super Admin usa rotas `/admin` e contexto explícito. API nunca confia em autorização da UI.

## Erros

Content type `application/problem+json`:

```json
{
  "type": "https://docs.dmasystem/errors/resource-not-found",
  "title": "Recurso não encontrado",
  "status": 404,
  "code": "RESOURCE_NOT_FOUND",
  "detail": "O recurso solicitado não está disponível.",
  "instance": "/api/v1/vehicles/...",
  "correlationId": "uuid",
  "errors": []
}
```

Usar `400` sintaxe, `401` autenticação, `403` autorização conhecida, `404` inexistente/não revelável, `409` conflito/invariante, `410` expirado, `422` semântica, `429` limite e `503` dependência indisponível. Não retornar stack trace nem erro bruto de provider.

## OpenAPI e versionamento

Swagger é gerado e validado em CI. Toda rota documenta auth, permission, DTO, paginação, erros e exemplos seguros. Mudança incompatível exige nova versão ou período formal de compatibilidade; adicionar campo opcional é preferível. WebSocket possui envelope/versionamento próprio.

## Observabilidade

Propagar `correlationId` por HTTP, jobs e Traccar. Medir latência, taxa/erro, queries lentas, fila, retry e circuit breaker por endpoint/módulo sem usar `tenantId` de alta cardinalidade como label irrestrita.
