# Catálogo de specs

| ID | Funcionalidade | Dependências principais |
|---|---|---|
| 001 | Autenticação | — |
| 002 | Tenants | 001 |
| 003 | Usuários e RBAC | 001, 002 |
| 004 | Clientes | 002, 003 |
| 005 | Veículos | 004 |
| 006 | Dispositivos | 005 |
| 007 | Integração Traccar | 002, 006 |
| 008 | Rastreamento ao vivo | 007 |
| 009 | Histórico de posições | 007 |
| 010 | Eventos e alertas | 007 |
| 011 | Cercas | 007 |
| 012 | Comandos | 006, 007 |
| 013 | Motoristas | 004, 005 |
| 014 | Instalações | 005, 006, 013 |
| 015 | Manutenção | 005, 006 |
| 016 | Planos | 002 |
| 017 | Assinaturas | 016 |
| 018 | Billing | 017 |
| 019 | White label | 002 |
| 020 | Relatórios | 007 e domínios consultados |
| 021 | Auditoria | transversal |

## Regras de escrita

- Requisito funcional: `RF-<spec>-NNN`; não funcional: `RNF-<spec>-NNN`; regra de negócio: `RN-<spec>-NNN`; critério de aceite: `CA-<spec>-NNN`.
- `MUST`, `SHOULD` e `MAY` têm o sentido de obrigatório, recomendado e opcional.
- Endpoint tenant-scoped deriva `tenantId` da sessão; o campo não é aceito como autoridade no body.
- Toda lista aceita `limit` com máximo definido, cursor, ordenação allowlisted e filtros documentados.
- Erro segue `application/problem+json` com `type`, `title`, `status`, `code`, `detail`, `instance`, `correlationId` e `errors[]`.
- Mutação assíncrona retorna `202` com recurso/job consultável; criação síncrona retorna `201`.

## Definition of Ready comum

Uma spec só fica `ready` quando regras abertas que alteram contrato foram decididas, modelo e API revisados, riscos de tenant/security avaliados e critérios de aceite testáveis.

## Definition of Done comum

Código, migration e OpenAPI revisados; testes unitários, integração, E2E e cross-tenant passando; auditoria/telemetria implementadas; documentação atualizada; segurança e acessibilidade avaliadas; rollback e observabilidade definidos; nenhum segredo ou dado pessoal indevido em logs.

