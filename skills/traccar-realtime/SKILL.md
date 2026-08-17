---
name: traccar-realtime
description: Implementar rastreamento ao vivo seguro a partir do WebSocket Traccar. Usar em gateway WebSocket, snapshots, Redis fan-out, filtros por device, reconexão, backpressure, positions e events.
---

# Traccar Realtime

## Fontes

Ler `../../specs/008-live-tracking/SPEC.md`, `../../flows/tracking.md`, a arquitetura Traccar e a API/código local da versão suportada.

## Fluxo obrigatório

1. Manter conexão de serviço por instância com heartbeat e backoff.
2. Normalizar mensagem e resolver external device para integration, tenant e device SaaS.
3. Descartar/medir mapping desconhecido; nunca publicar canal global não filtrado.
4. Namespacear canal Redis por tenant e recurso.
5. Autenticar cliente e calcular grants atuais; revalidar em revogação/expiração.
6. Após reconnect, obter snapshot REST e aplicar apenas deltas mais recentes.

## Guardrails

- Não confiar em tenant/device informado na mensagem do browser.
- Não registrar coordenadas em logs comuns.
- Impedir regressão por mensagens fora de ordem usando timestamp/position ID.
- Implementar backpressure: coalescer posições quando seguro, preservar eventos duráveis.
- Projetar escala horizontal e reconnect storm.

## Verificação

Medir lag, conexões, drops, mappings desconhecidos e reconexões. Testar cross-tenant, grant revogado em conexão aberta, token expirado, ordem, duplicidade, perda de Redis e indisponibilidade Traccar.

