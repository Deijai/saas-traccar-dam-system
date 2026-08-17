# SPEC 016 — Planos

**Status:** draft  
**Objetivo:** definir catálogo versionado de recursos, preços e limites oferecidos pela DMA.

## Contexto e atores

Super Admin administra planos; tenant consulta ofertas e uso. Planos publicados não são mutados retroativamente.

## Requisitos funcionais

- `RF-016-001` Criar plano e versões em rascunho.
- `RF-016-002` Configurar periodicidade, preço, moeda, recursos e limites.
- `RF-016-003` Publicar, retirar de venda e arquivar versão.
- `RF-016-004` Comparar uso atual com limites e simular mudança.
- `RF-016-005` Expor catálogo elegível sem dados internos.

## Requisitos não funcionais

- `RNF-016-001` Versão publicada é imutável e auditada.
- `RNF-016-002` Entitlements são avaliados de forma consistente e cache invalidável.
- `RNF-016-003` Valores monetários não usam float.

## Regras de negócio

- `RN-016-001` Limite `null` significa ilimitado; zero significa recurso indisponível.
- `RN-016-002` Chaves de feature/limit pertencem a catálogo tipado e versionado.
- `RN-016-003` Arquivar não altera assinaturas existentes.
- `RN-016-004` Publicação exige preço/moeda/período e schema válidos.

## Modelo de dados

`Plan`, `PlanVersion`, `FeatureDefinition`, `LimitDefinition`; índices por status/código e unicidade `(plan_id,version)`.

## Endpoints

Admin CRUD `/api/v1/admin/plans` e `/versions`; `POST /versions/{id}/publish|retire`; público autenticado `GET /api/v1/plans`; tenant `GET /api/v1/tenant/entitlements|usage`.

## Permissões e Traccar

`platform:plans:*`; tenants leem catálogo elegível. Limites de device/user/geofence/comando são aplicados no SaaS antes do Traccar.

## Validações e erros

Schema rejeita chave desconhecida, preço negativo e transição inválida. Publicado mutável retorna `409 PLAN_VERSION_IMMUTABLE`.

## Critérios de aceite e testes

- `CA-016-001` Alterar draft não afeta assinatura atual.
- `CA-016-002` Publicação congela conteúdo e gera auditoria.
- `CA-016-003` Enforcement interpreta zero/null corretamente.
- `CA-016-004` Tenant não consulta plano privado inelegível.
- Testar versionamento, decimal, schema e cache.

## Definition of Done

DoD comum e catálogo inicial de features/limits aprovado comercialmente.

