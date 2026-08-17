# Modelo de negócio

## Modelo B2B2C

A DMA System cobra da empresa de rastreamento. O tenant pode cobrar seus clientes finais conforme sua própria política. O cadastro financeiro do cliente final é separado da assinatura do tenant com a DMA.

## Assinatura

- Stripe Billing é o provedor de cobrança e recorrência da DMA System.
- Plano define recursos e limites: usuários, dispositivos, retenção, comandos, branding e suporte.
- Assinatura referencia um plano versionado para preservar condições contratadas.
- Uso é medido no SaaS; o enforcement ocorre antes do provisionamento e em rotinas de reconciliação.
- Upgrade pode ser imediato e pró-rata; downgrade não pode deixar uso acima do limite sem fluxo explícito.
- Inadimplência segue estados graduais: `past_due`, carência, `suspended` e cancelamento.

## Estados principais

`trialing → active → past_due → suspended → canceled`. Reativação deve restaurar acesso sem recriar identidades ou perder telemetria ainda retida.

## Decisões em aberto

Periodicidade, meios de pagamento habilitados no Stripe, Checkout/Customer Portal ou telas próprias, trial, carência, reajuste, impostos, nota fiscal, moeda, política de estorno, comissão e retenção precisam de validação comercial antes da spec de billing ficar `ready`.
