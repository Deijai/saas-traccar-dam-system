# SPEC 004 — Clientes

**Status:** draft  
**Objetivo:** manter clientes finais do tenant e seus acessos.

## Contexto e atores

Administradores e operadores autorizados gerenciam pessoas/empresas contratantes. Cliente final consulta o próprio perfil conforme permissão.

## Requisitos funcionais

- `RF-004-001` Criar, listar, consultar, atualizar, arquivar e reativar customer.
- `RF-004-002` Manter contatos, endereço, documento e observações com acesso restrito.
- `RF-004-003` Associar usuários finais e veículos.
- `RF-004-004` Pesquisar por nome, documento, contato e status.
- `RF-004-005` Exportar dados conforme permissão e finalidade.

## Requisitos não funcionais

- `RNF-004-001` PII é minimizada, mascarada na UI quando aplicável e ausente de logs.
- `RNF-004-002` Listagem paginada e filtros usam índices tenant-scoped.

## Regras de negócio

- `RN-004-001` Documento é único dentro do tenant quando informado.
- `RN-004-002` Arquivamento bloqueia novos vínculos, mas preserva histórico.
- `RN-004-003` Cliente com veículo/contrato ativo não é excluído fisicamente.
- `RN-004-004` Mesmo User pode acessar vários customers somente por grants explícitos.

## Modelo de dados

`Customer`, `CustomerContact`, `CustomerAddress`, `CustomerUser`, `Vehicle` e `AuditLog`; índice `(tenant_id,status,name)` e unicidade parcial de documento.

## Endpoints

CRUD em `/api/v1/customers`; sub-recursos `/contacts`, `/addresses`, `/users`, `/vehicles`; exportação `POST /{id}/exports` assíncrona.

## Permissões e Traccar

`customers:read|create|update|archive|export`. Criar customer não cria objeto Traccar; associar usuário com acesso de rastreamento pode provisionar usuário/permissões.

## Validações e erros

Tipo pessoa/empresa determina documento; e-mail/telefone normalizados; vínculo cross-tenant retorna `404`; duplicidade `409 CUSTOMER_DOCUMENT_EXISTS`.

## Critérios de aceite e testes

- `CA-004-001` Customer criado aparece somente no tenant atual.
- `CA-004-002` Busca e paginação são determinísticas.
- `CA-004-003` Arquivar preserva vehicles e auditoria e impede novos vínculos.
- `CA-004-004` Exportação contém apenas campos autorizados.
- Testar validação, PII, isolamento, soft delete e autorização por customer.

## Definition of Done

DoD comum e matriz de retenção/PII validada.

