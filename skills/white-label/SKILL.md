---
name: white-label
description: Implementar e revisar white label por tenant na DMA System. Usar em logos, cores, temas, domínios, e-mails, assets, bootstrap público, Traccar Web ou estratégia de builds mobile individuais.
---

# White Label

## Fontes

Ler `../../architecture/white-label.md` e `../../specs/019-white-label/SPEC.md`.

## Fluxo obrigatório

1. Resolver tenant pelo host normalizado e domínio verificado.
2. Carregar somente bootstrap público seguro, versionado e cacheado por host/tenant.
3. Validar assets por conteúdo, MIME, tamanho, malware e sanitização SVG.
4. Validar tokens, contraste WCAG AA e fallback DMA antes de publicar.
5. Separar branding runtime de propriedades que exigem build mobile.
6. Verificar domínio, TLS e SPF/DKIM/DMARC antes de ativar canal correspondente.

## Guardrails

- Não colocar segredo/configuração privada no bootstrap.
- Não compartilhar cache/CDN key entre tenants.
- Não aceitar `Host` sem allowlist/resolução confiável.
- Não remover texto legal obrigatório.
- Manter o fork `../../../traccar-web` pequeno e atualizável a partir do upstream.
- Tratar app individual por tenant como pipeline/produto próprio, não simples troca runtime.

## Verificação

Testar dois hosts/tenants, cache poisoning, host spoofing, upload malicioso, contraste, fallback, domínio não verificado e indisponibilidade de assets.

