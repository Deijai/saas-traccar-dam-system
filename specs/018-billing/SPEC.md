# SPEC 018 — Billing

**Status:** draft  
**Objetivo:** integrar o Stripe Billing para faturar a assinatura do tenant, conciliar pagamentos e tratar inadimplência.

## Contexto e atores

Financeiro DMA acompanha todas as faturas; admin do tenant consulta/paga as próprias. Casos de uso dependem da porta provider-agnostic `BillingGateway`; `StripeBillingAdapter` isola SDK/API Stripe na infraestrutura.

## Requisitos funcionais

- `RF-018-001` Gerar/listar/detalhar invoices por competência.
- `RF-018-002` Criar cobrança no Stripe e disponibilizar os meios aprovados pela DMA.
- `RF-018-003` Receber, verificar e deduplicar webhooks.
- `RF-018-004` Registrar payments, falhas, estornos e conciliação.
- `RF-018-005` Aplicar lembretes, carência, suspensão e reativação.
- `RF-018-006` Exportar relatórios financeiros autorizados.

## Requisitos não funcionais

- `RNF-018-001` Não armazenar dados completos de cartão; delegar coleta/tokenização ao Stripe.
- `RNF-018-002` Verificar `Stripe-Signature` sobre o corpo bruto, aplicar proteção contra replay e deduplicar eventos antes do processamento assíncrono.
- `RNF-018-003` Dinheiro usa decimal, moeda explícita e cálculos determinísticos.
- `RNF-018-004` Segregar permissões e logs financeiros.
- `RNF-018-005` Nenhum módulo de domínio/application importa o SDK Stripe ou tipos do provedor.
- `RNF-018-006` Uma suíte de contract tests deve poder ser executada contra qualquer implementação de `BillingGateway`.

## Regras de negócio

- `RN-018-001` Invoice emitida não é editada; correção usa cancelamento/crédito conforme regra fiscal.
- `RN-018-002` Evento do provider não é confiável até assinatura e correspondência validadas.
- `RN-018-005` Não depender da ordem de entrega dos eventos Stripe; consultar o objeto atual na API quando necessário para convergir.
- `RN-018-006` Fixar e testar a versão da API Stripe por ambiente; upgrade exige contract tests.
- `RN-018-003` Pagamento confirmado reativa apenas se não houver outro bloqueio.
- `RN-018-004` Suspensão é workflow da assinatura/tenant e auditada.

## Modelo de dados

`Invoice`, `InvoiceItem`, `Payment`, `PaymentAttempt`, `ProviderWebhookEvent`, `CreditNote` e mappings para Stripe Customer, Product, Price, Subscription, Invoice e PaymentIntent/Charge conforme o fluxo aprovado. `ProviderWebhookEvent` possui `UNIQUE(provider,event_id)`.

Objetos persistidos do domínio usam estados canônicos. Payload Stripe bruto fica restrito ao inbox técnico, criptografado/retido pelo menor prazo necessário, e não é usado diretamente por regras de negócio.

## Endpoints

Tenant `GET /api/v1/billing/invoices`, `GET /{id}`, `POST /{id}/payment-session`; webhook `POST /api/v1/webhooks/billing/stripe` com acesso ao corpo bruto; admin `/api/v1/admin/billing/*`.

## Permissões e Traccar

`billing:read|pay`, `platform:billing:read|manage|refund`. Sem chamada direta ao Traccar; mudança de assinatura aciona política de acesso.

`BillingGateway` é uma port de saída. Controller e webhook chamam casos de uso; somente o composition root conhece `StripeBillingAdapter`.

## Validações e erros

Webhook inválido `400 WEBHOOK_SIGNATURE_INVALID`; evento repetido retorna `2xx` sem reaplicar; evento válido é persistido e enfileirado antes da resposta rápida; invoice de outro tenant `404`; pagamento inconsistente vai para reconciliação.

## Critérios de aceite e testes

- `CA-018-001` Webhook repetido gera uma transição/pagamento.
- `CA-018-002` Tenant acessa somente próprias invoices e artefatos.
- `CA-018-003` Total fecha exatamente com itens, desconto e imposto.
- `CA-018-004` Pagamento após suspensão reativa conforme política uma vez.
- Contract tests do SDK/API Stripe, assinatura com corpo bruto, replay, duplicidade, entrega fora de ordem, decimal, concorrência e cross-tenant. Usar Stripe CLI/test mode em DEV/CI quando aplicável.

## Definition of Done

DoD comum; meios de pagamento, experiência Checkout/Portal, fiscalidade, moeda, carência e estorno decididos antes de `ready`.
