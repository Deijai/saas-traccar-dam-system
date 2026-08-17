# DMA System — Repositório SDD

Este diretório é a fonte de verdade funcional e arquitetural do SaaS B2B2C de rastreamento da DMA System. O produto atende empresas de rastreamento (`tenant`), que administram clientes finais, usuários, veículos e dispositivos conectados a um Traccar compartilhado.

## Como trabalhar com SDD

1. Selecionar uma spec em `specs/` e resolver todas as pendências que bloqueiam seu escopo.
2. Alterar primeiro a spec e registrar decisões arquiteturais relevantes.
3. Implementar somente requisitos identificados na spec.
4. Referenciar os IDs dos requisitos nos testes e no pull request.
5. Concluir apenas quando todos os critérios de aceite e a Definition of Done estiverem atendidos.

Status válidos: `draft`, `ready`, `in-progress`, `validated` e `released`. Toda spec começa em `draft`; somente passa a `ready` após revisão de produto, arquitetura, segurança e testes.

## Mapa da documentação

- `product/`: visão, personas, modelo de negócio e vocabulário.
- `architecture/`: arquitetura geral, Clean Architecture, API, frontend, mobile, tenancy, autenticação, Traccar, Stripe, white label, segurança e infraestrutura.
- `database/`: modelo relacional e ERD.
- `contracts/`: contratos executáveis OpenAPI e Prisma aprovados por etapa.
- `flows/`: jornadas transversais críticas.
- `specs/`: contratos funcionais implementáveis e verificáveis.
- `skills/`: instruções reutilizáveis para agentes de IA.
- `roadmap/`: MVP, ordem de implementação e gates de entrega.
- `product/open-decisions.md`: decisões de negócio/técnicas ainda não aprovadas.

## Decisões fundamentais

- PostgreSQL do SaaS é a fonte de verdade de identidade, tenancy, cobrança e cadastros comerciais.
- Traccar é a fonte de verdade de telemetria, posições, eventos e execução de comandos.
- A integração ocorre apenas pelas APIs REST e WebSocket do Traccar; a aplicação não escreve diretamente no banco do Traccar.
- Toda entidade pertencente a empresa contém `tenantId`; o contexto do tenant é derivado da autenticação, nunca aceito cegamente do cliente.
- Um Traccar compartilhado é o MVP, com grupo raiz, usuário gestor e permissões explícitas por tenant.
- IDs do SaaS são UUIDs; IDs externos do Traccar são persistidos como `BIGINT` em registros de integração.
- Stripe Billing é o provedor de assinaturas, faturas e pagamentos da DMA System.
- Domínio e casos de uso não dependem diretamente de NestJS, Prisma, Stripe, Redis ou Traccar; integrações são implementadas por ports/adapters.

## Repositórios do workspace

| Diretório | Papel |
|---|---|
| `api-saas-traccar-dma-system` | API/orquestrador NestJS |
| `saas-traccar-dma-system` | painel SaaS Next.js |
| `traccar` | servidor Traccar |
| `traccar-web` | web de rastreamento personalizado |
| `traccar-manager` | app de gestão/consulta personalizado |
| `traccar-client` | app que transforma o celular em rastreador; fora do MVP comercial salvo decisão posterior |

## Pendências de produto que não bloqueiam a arquitetura

- Moeda, meios de pagamento, impostos, emissão fiscal e experiência Stripe Checkout/Portal.
- Limites e preços de cada plano.
- Política de retenção de posições, eventos, auditoria e documentos.
- Comandos críticos permitidos por modelo de rastreador e política de dupla confirmação.
- Domínio principal, provedor de e-mail, mapas e observabilidade.
- Estratégia final de publicação nas lojas e quantidade de apps white label.

## Próxima execução

Seguir `product/mvp.md` e `roadmap/implementation-plan.md`. Não iniciar um slice enquanto suas specs e decisões bloqueadoras não estiverem `ready`.
