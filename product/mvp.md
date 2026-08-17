# Escopo do MVP

## Objetivo

Validar que a DMA System consegue ativar uma empresa de rastreamento, cobrar sua assinatura, provisionar sua operação no Traccar compartilhado e entregar rastreamento seguro aos clientes finais, sem acesso cross-tenant.

## Jornada principal

```text
Super Admin cria plano e tenant
→ tenant contrata/ativa assinatura Stripe
→ sistema provisiona grupo e usuário gestor no Traccar
→ admin do tenant convida operadores
→ operador cadastra customer, vehicle, device e chip
→ instalação/provisionamento vincula o device
→ primeiro sinal GPS ativa o rastreamento
→ cliente final acessa mapa, histórico, eventos e comandos permitidos
→ DMA acompanha uso, cobrança, falhas e auditoria
```

## Incluído

### Plataforma DMA

- Super Admin, tenants, status, limites e saúde da integração.
- Autenticação, refresh token, recuperação, sessões e MFA obrigatório para Super Admin.
- Papéis fixos iniciais, permissions e grants por customer/vehicle.
- Auditoria de ações críticas e isolamento cross-tenant testado.

### Operação do tenant

- Customers, users, vehicles, devices, chips e assignments temporais.
- Instalação básica, troca de device, primeiro sinal e manutenção corretiva básica.
- Dashboard operacional com online/offline, sync e limites.

### Rastreamento

- Traccar compartilhado com grupo raiz/usuário gestor por tenant.
- Provisionamento, retry, dead-letter e reconciliação.
- Mapa ao vivo, snapshot/reconnect, histórico, eventos básicos e geofences.
- Catálogo mínimo de comandos seguros; comando crítico somente após política aprovada.
- Relatórios básicos de viagens/paradas, eventos e devices offline.

### Comercial

- Planos versionados e limites de users/devices/features.
- Stripe Customer, Product/Price mapping, Subscription, Invoice e webhook idempotente.
- Estados active/past due/suspended/canceled e reativação.
- Tela de assinatura/faturas; formato Checkout/Portal depende de decisão aberta.

### Marca e canais

- Tema Material UI, logo, nome, cores, light/dark e fallback DMA.
- Traccar Web e Traccar Manager personalizados para DMA System.
- E-mail transacional DMA; remetente/domínio por tenant pode entrar após o piloto.

## Fora do MVP

- Apps publicados individualmente por tenant.
- Migração para React Native/Expo.
- Marketplace de integrações ou múltiplos providers de pagamento simultâneos.
- RBAC customizável avançado; iniciar com roles versionadas.
- Fiscalidade/nota fiscal automatizada sem decisão jurídica/provedor específico.
- BI avançado, agendamento complexo de relatórios e data warehouse.
- RLS PostgreSQL sem proof of concept; filtros obrigatórios e testes cross-tenant continuam inegociáveis.

## Critérios de sucesso do piloto

- Executar a jornada principal completa sem ajuste manual no banco.
- Ativar ao menos tenants piloto e devices em quantidade definida pelo plano de teste.
- Zero falha conhecida de isolamento cross-tenant em suite automatizada e pentest do piloto.
- Provisionamento repetido não duplicar objetos SaaS, Stripe ou Traccar.
- Webhook Stripe duplicado/fora de ordem convergir corretamente.
- Rastreamento reconectar e recuperar snapshot sem mostrar posição de outro tenant.
- Backup restaurado em teste e runbooks de falha de Stripe/Traccar disponíveis.

## Bloqueadores para congelar o MVP

- Aprovar OD-002 (preços/limites), OD-003 (inadimplência), OD-004/005 (retenção), OD-007 (comandos), OD-008 (sessão Traccar), OD-013 (SLO/RPO/RTO) e OD-014 (fiscalidade mínima).
- Decidir Checkout/Portal, moeda e meios de pagamento Stripe.
- Definir volume do piloto, tenants parceiros e modelos de rastreadores homologados.

