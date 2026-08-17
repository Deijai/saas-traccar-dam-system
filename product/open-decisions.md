# Registro de decisões abertas

Decisões aqui não devem ser inventadas durante implementação. O owner registra escolha, data e specs impactadas; decisões que alteram contrato mantêm a spec em `draft`.

| ID | Decisão | Opções/observações | Impacto | Owner | Estado |
|---|---|---|---|---|---|
| OD-002 | Planos e preços | Limites, trial, carência, pró-rata e downgrade | 016–018 | Produto | aberta |
| OD-003 | Política de inadimplência | Acesso emergencial, comandos e prazo de suspensão | 002, 012, 017, 018 | Produto/Jurídico | aberta |
| OD-004 | Retenção de telemetria | Por plano, obrigação legal e custo | 009, 010, 020 | Produto/Jurídico | aberta |
| OD-005 | Retenção de auditoria/PII | Inclui legal hold e anonimização | 004, 013, 021 | Jurídico/Segurança | aberta |
| OD-006 | Mapas/geocoding | Provider, custos, chaves e limites | 008, 009, 011 | Produto/Infra | aberta |
| OD-007 | Comandos críticos | Catálogo, MFA recente, aprovação dupla e offline | 012 | Segurança/Operação | aberta |
| OD-008 | Login único Traccar | Sessão direta restrita no MVP ou BFF completo | 001, 007, 008 | Arquitetura | aberta |
| OD-009 | RLS PostgreSQL | Ativar antes de PRD após prova com Prisma/pooling | transversal | Arquitetura/Segurança | aberta |
| OD-010 | Canais de alerta | Push/e-mail no MVP; SMS/WhatsApp e providers | 010 | Produto | aberta |
| OD-011 | Domínio/e-mail DMA | Domínio principal, CDN/object storage e sender | 019 | Produto/Infra | aberta |
| OD-012 | White-label mobile | Um app DMA ou builds individuais por tier | 019 | Produto/Mobile | aberta |
| OD-013 | SLO, RPO e RTO | Valores por ambiente/tier | 007, 008, 020 | Infra/Produto | aberta |
| OD-014 | Fiscalidade | Nota fiscal, impostos, moeda e estorno | 018 | Financeiro/Jurídico | aberta |

## Decisões aprovadas

| ID | Decisão | Impacto | Estado |
|---|---|---|---|
| DA-001 | Usar Material Design e o sistema visual do Traccar Web como referência oficial; implementar o painel Next.js com Material UI, Emotion e `tss-react` | Frontend, white label e mobile | aprovada |
| DA-002 | Usar Stripe Billing como provedor de assinaturas, faturas e pagamentos da DMA System | Planos, assinaturas, billing e financeiro | aprovada |
| DA-003 | Usar identidade global, membership tenant-scoped, token de um tenant, refresh rotativo, MFA TOTP para Super Admin e roles fixas no MVP | Autenticação, tenancy e RBAC | aprovada |
| DA-004 | Suspensão restringe acesso, preserva ingestão GPS; auditoria crítica é durável; RLS terá PoC antes de PRD | Tenancy, auditoria e segurança | aprovada |
