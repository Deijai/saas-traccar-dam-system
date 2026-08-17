# Integração com Traccar

## Divisão da fonte de verdade

| Domínio | Fonte de verdade |
|---|---|
| Tenant, customer, veículo, contrato, cobrança e RBAC SaaS | PostgreSQL SaaS |
| Device físico e seus vínculos comerciais | SaaS, com espelho provisionado |
| Posição, evento, status online e protocolo | Traccar |
| Geofence/notification | SaaS governa ownership; Traccar executa |
| Command | SaaS autoriza e audita; Traccar entrega |

## Topologia compartilhada do MVP

- Uma ou mais instâncias Traccar cadastradas pela DMA.
- Tenant é alocado a uma instância.
- Para cada tenant: grupo raiz, usuário gestor e metadados externos.
- `externalId` é armazenado em mapeamentos com `tenantId`, `integrationId`, tipo e ID SaaS.
- `uniqueId` de device deve ser globalmente único na instância Traccar.

## Provisionamento confiável

1. Persistir entidade SaaS e item de outbox na mesma transação.
2. Worker obtém lock por recurso e verifica se já há mapeamento externo.
3. Criar/atualizar recurso pela REST do Traccar.
4. Aplicar grupo e permissões.
5. Persistir `externalId`, checksum, timestamps e status `SYNCED`.
6. Em falha transitória, retry exponencial com jitter; em falha permanente, `DEAD_LETTER` e ação operacional.

Não há transação distribuída. Compensação remove recursos incompletos somente quando seguro; caso contrário, a reconciliação repara o estado desejado.

## WebSocket

A API mantém conexões de serviço com as instâncias Traccar, normaliza posições/eventos, resolve o `externalId` para `tenantId` e publica em canais Redis tenant-scoped. O gateway autentica cada cliente, calcula os devices autorizados e filtra toda mensagem. Reconexão usa backoff, heartbeat e ressincronização do estado atual via REST.

## Traccar Web e Manager

Podem conversar diretamente com Traccar usando uma sessão de usuário Traccar restrita. Nunca recebem credenciais administrativas. O SaaS provisiona as permissões e oferece bootstrap seguro de URL/branding. A alternativa futura é rotear todo acesso por um BFF, se requisitos de login único e auditoria exigirem.

## Reconciliação

Job periódico detecta: SaaS sem Traccar, Traccar órfão, atributos divergentes, permissões ausentes e IDs duplicados. O relatório separa correção automática segura de casos que exigem operador.

