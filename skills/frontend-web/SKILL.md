---
name: frontend-web
description: Implementar módulos Next.js, TypeScript, Material UI, Emotion, TanStack Query e Zustand do painel DMA. Usar em páginas, formulários, tabelas, autenticação, realtime, temas tenant e experiência responsiva.
---

# Frontend Web

## Fluxo obrigatório

1. Ler a spec e inspecionar `../../../saas-traccar-dma-system`.
2. Antes de codificar, ler a documentação local relevante em `node_modules/next/dist/docs/`, pois a versão instalada define as APIs válidas.
3. Definir estados loading, empty, error, forbidden, stale e success.
4. Usar TanStack Query para estado remoto; Zustand apenas para estado cliente transversal que não pertence ao servidor.
5. Montar módulos por domínio, com cliente API tipado e componentes acessíveis.
6. Resolver branding pelo host/bootstrap e aplicar tokens CSS sem flash ou cache cross-tenant.
7. Testar comportamento, autorização visual e contrato; o backend continua sendo autoridade.

## Guardrails

- Não guardar token longo no localStorage nem segredo no bundle.
- Não incluir `tenantId` arbitrário para tentar selecionar ownership.
- Não duplicar servidor state em Zustand.
- Não esconder erro de API como lista vazia.
- Usar o mesmo ecossistema visual do Traccar Web: Material UI, MUI Icons/Lab quando necessários, Emotion e `tss-react`.
- Centralizar light/dark e branding no tema Material UI; garantir teclado, foco e contraste WCAG AA.
- Não alterar profundamente `traccar-web` ao implementar painel SaaS.

## Verificação

Executar lint, typecheck/build e testes. Cobrir responsividade, acessibilidade, tema A/B, cache por tenant, expiração de sessão e estados da spec.
