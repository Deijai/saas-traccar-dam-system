# Arquitetura frontend web

## Stack

Next.js 16, React 19, TypeScript, Tailwind, TanStack Query e Zustand. A camada visual usa o mesmo ecossistema do Traccar Web: Material UI (`@mui/material`, `@mui/icons-material` e, quando necessário, `@mui/lab`), Emotion (`@emotion/react`, `@emotion/styled`, `@emotion/cache`) e `tss-react`. As versões devem ser compatíveis com React 19 e preferencialmente alinhadas às adotadas no `traccar-web`. A versão instalada e a documentação local do Next.js prevalecem sobre conhecimento genérico.

## Aplicações e superfícies

O painel Next.js atende Super Admin e operação do tenant. O rastreamento do cliente final começa no Traccar Web personalizado, podendo compartilhar o design system e bootstrap de branding. Não duplicar o motor de mapas sem necessidade de produto.

## Direção visual oficial

Adotar o Material Design usado pelo Traccar Web como referência visual da DMA System. Preservar sua linguagem de navegação, mapas, cards, diálogos, formulários, tabelas, ícones, densidade e feedback de interação, adaptando a experiência aos módulos administrativos do SaaS.

Criar um tema Material UI compartilhado com tokens DMA e variações por tenant. O white label pode alterar marca, cores, tipografia aprovada e assets, mas deve preservar padrões de interação, acessibilidade e consistência entre painel SaaS, Traccar Web e mobile.

Reutilizar conceitos e componentes quando fizer sentido, mas não copiar componentes acoplados ao Redux, roteamento ou domínio interno do Traccar Web diretamente para o Next.js. Extrair primeiro o contrato visual e então implementar uma versão adequada à arquitetura do painel SaaS.

## Organização por módulo

```text
app/                    rotas, layouts e boundaries
modules/<domain>/       features, schemas, hooks e componentes
components/ui/          componentes compartilhados baseados em Material UI
lib/api/                cliente tipado, auth e problem details
lib/branding/           bootstrap e tokens de tema
stores/                 somente estado cliente transversal
```

TanStack Query governa server state, cache, invalidação e mutations. Zustand governa estado efêmero transversal, como preferências locais de mapa; não replica entidades da API.

## Sessão e tenancy

Preferir cookies seguros. Middleware/layout resolve host e bootstrap público; a API valida tenant/membership. Query keys incluem tenant quando a sessão pode alterná-lo, e todo cache é limpo na troca/logout.

## Design system e acessibilidade

Centralizar tokens semânticos no tema Material UI (`palette`, `typography`, `shape`, `spacing` e overrides de componentes) e não usar cores hardcoded do tenant. Usar Emotion/`tss-react` para estilos que não sejam cobertos pelo tema. Suportar light/dark, responsividade, navegação por teclado, foco visível, labels e contraste WCAG AA. Branding inválido usa fallback DMA.

## Estados e erros

Toda feature define loading/skeleton, empty, stale, forbidden, validation, dependency unavailable e retry. Interpretar Problem Details por `code`; não acoplar comportamento ao texto traduzido.

## Realtime

WebSocket autentica com sessão curta, revalida grants e reconecta com backoff. Ao reconectar, obter snapshot REST antes de aplicar deltas. A UI rejeita posição mais antiga que a atual.

## Qualidade

Lint/typecheck/build, testes de componente e E2E das jornadas críticas; acessibilidade automatizada e manual; testes com dois tenants/temas e sessão expirada.
