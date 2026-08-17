# Infraestrutura

## Ambientes

DEV, HML e PRD têm bancos, Redis, segredos, domínios e integrações isolados. Dados pessoais de produção não são copiados para ambientes inferiores sem anonimização.

## Serviços

```mermaid
flowchart LR
  RP[Reverse proxy / WAF / TLS] --> WEB[Next.js]
  RP --> API[NestJS API]
  RP --> TR[Traccar]
  API --> PG[(PostgreSQL SaaS)]
  API --> REDIS[(Redis)]
  API --> WORKER[Workers]
  WORKER --> TR
  TR --> TPG[(PostgreSQL Traccar)]
  API --> OBJ[(Object storage)]
```

## Docker Compose inicial

O ambiente local deve conter web, API, worker, PostgreSQL SaaS, Redis, Traccar, PostgreSQL Traccar e proxy. Bancos usam volumes e credenciais diferentes. Health checks distinguem processo vivo de serviço pronto.

## Produção

- Containers imutáveis, execução sem root e imagens fixadas por versão/digest.
- Migrations como etapa controlada, compatível com rollback da aplicação.
- Backups criptografados e testes periódicos de restauração, com RPO/RTO aprovados.
- Métricas, logs e traces correlacionados; alertas para disponibilidade, latência, filas, WebSocket, banco, dispositivos e sincronização.
- Deploy gradual e rollback documentado.

## Escala

API e web são stateless. Redis oferece coordenação/fan-out, mas estado durável permanece no PostgreSQL. Workers usam locks e idempotência. Instâncias Traccar podem ser particionadas por capacidade/região; a alocação do tenant é explícita e migrável por procedimento futuro.

