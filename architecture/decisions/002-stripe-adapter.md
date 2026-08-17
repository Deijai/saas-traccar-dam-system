# ADR 002 — Stripe atrás de BillingGateway

**Status:** aceita  
**Data:** 2026-08-17

## Contexto

Stripe foi escolhido como provedor inicial, mas regras de planos, assinatura, acesso e inadimplência não podem depender do SDK ou dos estados brutos do Stripe.

## Decisão

Definir `BillingGateway` provider-agnostic na application layer e implementar `StripeBillingAdapter` na infraestrutura. Normalizar objetos, eventos e erros; manter external mappings; validar compatibilidade com uma contract suite.

## Consequências

Trocar SDK ou provedor exige novo adapter e migração operacional, preservando o domínio. Capacidades exclusivas do Stripe devem ser expostas como capability explícita ou decididas por ADR, nunca por condicionais espalhadas.

