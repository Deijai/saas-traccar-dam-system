---
name: traccar-integration
description: Implementar e revisar integração REST, WebSocket, sincronização e reconciliação entre o SaaS DMA e Traccar. Usar em adapters, mappings externos, outbox, retries, permissões e instâncias compartilhadas.
---

# Traccar Integration

## Fontes

Ler `../../architecture/traccar.md` e `../../specs/007-traccar-integration/SPEC.md`. Conferir a versão e o contrato reais em `../../../traccar/openapi.yaml` e no código local; não presumir endpoints.

## Fluxo obrigatório

1. Definir estado desejado no SaaS e objeto externo correspondente.
2. Persistir domínio e outbox na mesma transação.
3. Executar adapter tipado com timeout, auth, correlation ID e lock por recurso.
4. Consultar mapping antes de criar; tornar retry idempotente.
5. Aplicar grupo/permissões e gravar external ID/checksum/status.
6. Classificar falha, aplicar backoff/jitter ou dead-letter e expor retry seguro.
7. Reconciliar ausentes, órfãos e divergentes periodicamente.

## Guardrails

- Nunca escrever no banco Traccar nem enviar credencial administrativa ao cliente.
- Não usar external ID como ID público SaaS.
- Tratar Traccar como fonte de telemetria, não de billing/tenancy.
- Validar ownership antes de cada chamada.
- Proteger configuração de URL contra SSRF e exigir TLS fora de DEV.
- Sanitizar payload/erro externo antes de logar ou retornar.

## Verificação

Adicionar contract tests contra a versão suportada e testes de timeout, auth, retry, duplicidade, concorrência, falha parcial, reconciliação e cross-tenant.

