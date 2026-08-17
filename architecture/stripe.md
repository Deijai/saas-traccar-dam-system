# Integração com Stripe Billing

## Decisão

Usar Stripe Billing como provedor de assinaturas, faturas e pagamentos da DMA System. O domínio e os casos de uso dependem somente da porta `BillingGateway`; `StripeBillingAdapter` implementa essa porta na infraestrutura. SDKs e objetos Stripe não atravessam controllers, application services nem substituem modelos internos.

## Porta independente do provedor

A porta deve trabalhar com conceitos canônicos do negócio, como `BillingCustomer`, `RecurringPrice`, `SubscriptionSnapshot`, `InvoiceSnapshot`, `PaymentResult` e `BillingEvent`, sem tipos `Stripe.*`.

```typescript
interface BillingGateway {
  createCustomer(input: CreateBillingCustomer): Promise<BillingCustomer>;
  createSubscription(input: CreateSubscription): Promise<SubscriptionSnapshot>;
  changeSubscription(input: ChangeSubscription): Promise<SubscriptionSnapshot>;
  cancelSubscription(input: CancelSubscription): Promise<SubscriptionSnapshot>;
  createCheckoutSession(input: CheckoutRequest): Promise<HostedSession>;
  createPortalSession(input: PortalRequest): Promise<HostedSession>;
  getSubscription(externalId: string): Promise<SubscriptionSnapshot>;
  parseWebhook(input: RawWebhook): Promise<BillingEvent>;
}
```

Esse contrato é ilustrativo e deve ser fechado pela spec antes da implementação. Capacidades opcionais usam uma matriz explícita; não adicionar condicionais `if provider === 'stripe'` aos casos de uso.

`StripeBillingAdapter` é responsável por idempotency keys, versionamento da API, mapping de objetos/estados, verificação do webhook e tradução de erros. A camada de aplicação recebe erros canônicos como `BillingUnavailable`, `BillingConflict` e `BillingRejected`.

## Fonte de verdade

- Stripe é a fonte de verdade do processamento financeiro e do estado dos objetos de cobrança.
- PostgreSQL SaaS mantém o espelho necessário para autorização, experiência, conciliação, auditoria e relatórios.
- O SaaS decide entitlements e acesso a partir do estado reconciliado; retorno do browser após pagamento não confirma cobrança sozinho.

## Mapeamentos

| SaaS | Stripe |
|---|---|
| Tenant | Customer |
| Plan | Product |
| PlanVersion/preço recorrente | Price |
| Subscription | Subscription |
| Invoice | Invoice |
| Payment/PaymentAttempt | PaymentIntent/Charge conforme fluxo aprovado |

Persistir external IDs com unicidade e sem expô-los como IDs primários públicos. Separar chaves, webhook secrets, products e prices de test/live e de cada ambiente.

## Comandos enviados ao Stripe

Usar idempotency key estável nas criações/mutações repetíveis. Persistir intenção/outbox antes da chamada quando a operação também muda estado local. Timeout ambíguo exige consultar o objeto/idempotency key antes de repetir.

## Webhook

```mermaid
sequenceDiagram
  participant S as Stripe
  participant API as Webhook NestJS
  participant DB as PostgreSQL
  participant W as Worker
  S->>API: evento + Stripe-Signature
  API->>API: verifica corpo bruto, assinatura e recência
  API->>DB: insere evento se ainda não processado
  API-->>S: 2xx rapidamente
  W->>DB: lê evento persistido
  W->>S: consulta objeto atual quando necessário
  W->>DB: aplica transição idempotente + auditoria
```

Regras obrigatórias:

- Preservar o corpo bruto para verificar `Stripe-Signature` antes do parser JSON da rota.
- Aceitar apenas os tipos de evento necessários.
- Deduplicar por event ID e proteger duplicata lógica quando aplicável.
- Não depender da ordem de entrega; recuperar o objeto atual quando faltar contexto.
- Responder `2xx` rapidamente após persistência durável e processar lógica pesada em worker.
- Fixar versão da API/event destination e executar contract tests antes de upgrade.
- Manter relógios sincronizados e proteção contra replay.

## Segurança

Chaves secretas e webhook secrets ficam no secret manager, nunca no frontend ou repositório. O frontend recebe apenas publishable key quando o fluxo aprovado exigir. Não armazenar PAN/CVV; preferir componentes hospedados/tokenizados pelo Stripe para reduzir escopo PCI.

## Reconciliação

Job compara Customers, Subscriptions e Invoices locais com Stripe, repara eventos perdidos e sinaliza divergências. Uma correção financeira destrutiva ou reembolso exige ação autorizada e auditoria, não reconciliação automática cega.

## Decisões ainda abertas

- Stripe Checkout hospedado, embedded ou experiência própria.
- Uso do Stripe Customer Portal.
- Meios de pagamento disponíveis no Brasil e por plano.
- Moeda, impostos, nota fiscal, descontos, trial, pró-rata, estorno e carência.
- Regras exatas que transformam estados Stripe em `PAST_DUE` e `SUSPENDED` no SaaS.

## Referências oficiais

- [Stripe webhooks](https://docs.stripe.com/webhooks)
- [Verificação de assinatura](https://docs.stripe.com/webhooks/signature)
- [Stripe Customer Portal](https://docs.stripe.com/customer-management)
- [Construção de assinaturas](https://docs.stripe.com/billing/subscriptions/build-subscriptions)
