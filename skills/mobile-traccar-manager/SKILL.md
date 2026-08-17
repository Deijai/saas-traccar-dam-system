---
name: mobile-traccar-manager
description: Adaptar e manter o app Flutter Traccar Manager da DMA System. Usar em branding, conexão segura ao servidor, login, deep links, push, publicação Android/iOS e estratégia white label mobile.
---

# Mobile Traccar Manager

## Fontes e escopo

Inspecionar `../../../traccar-manager` e suas versões reais. Ler `../../architecture/white-label.md` e a spec 019. Não confundir com `traccar-client`, que transforma o celular em rastreador.

## Fluxo obrigatório

1. Registrar versão upstream/base e manter diff DMA mínimo.
2. Configurar nome, assets, package/bundle IDs, links, Firebase e permissões por ambiente.
3. Obter servidor/branding somente de bootstrap confiável ou configuração gerenciada; aplicar allowlist HTTPS.
4. Guardar sessão no secure storage e validar logout/revogação.
5. Preservar experiência de rastreamento, push e links em Android/iOS.
6. Executar análise/testes Flutter e validar builds release antes de publicação.

## Guardrails

- Não fixar credenciais, segredos Firebase privados ou URL insegura no app.
- Não permitir servidor arbitrário em build DMA de produção sem decisão explícita.
- Não prometer logo/ícone/bundle ID dinâmico; isso exige build por tenant.
- Verificar licenças, políticas de loja, assinatura e privacidade.
- Planejar React Native/Expo apenas como migração futura com paridade definida, não reescrita implícita.

## Verificação

Testar instalação limpa/upgrade, login/logout, secure storage, offline, push, deep link, mudança de branding, URL inválida e Android/iOS. Registrar checklist de loja e rollback.

