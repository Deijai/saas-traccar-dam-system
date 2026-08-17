---
name: docker-infrastructure
description: Criar e revisar infraestrutura Docker do SaaS DMA e Traccar. Usar em Compose, imagens, proxy, TLS, PostgreSQL, Redis, ambientes, migrations, backup, observabilidade, health checks e deploy.
---

# Docker Infrastructure

## Fontes

Ler `../../architecture/infrastructure.md`, `../../architecture/security.md` e inspecionar Dockerfiles/configurações existentes.

## Fluxo obrigatório

1. Separar DEV/HML/PRD, bancos SaaS/Traccar, redes, volumes e segredos.
2. Fixar versões, criar imagens mínimas multi-stage e executar sem root.
3. Definir healthcheck de liveness/readiness e dependências por prontidão.
4. Centralizar entrada no proxy com TLS, headers, WebSocket e limites corretos.
5. Executar migrations como etapa controlada e compatível com rollout/rollback.
6. Instrumentar logs, métricas, traces e alertas; testar backup/restore.
7. Validar Compose/config, subir ambiente e executar smoke tests.

## Guardrails

- Não commitar `.env`, senha, certificate key ou credential Traccar.
- Não expor PostgreSQL/Redis publicamente.
- Não reutilizar banco/segredo entre ambientes nem entre SaaS e Traccar.
- Não usar tag `latest` em produção.
- Não considerar container iniciado como serviço pronto.
- Não fazer backup sem teste de restauração e RPO/RTO.

## Verificação

Verificar permissões, portas, volumes, rede, limites, restart, graceful shutdown, WebSocket, migração, rollback, restore, ausência de secrets na imagem e comportamento sob falha de dependência.

