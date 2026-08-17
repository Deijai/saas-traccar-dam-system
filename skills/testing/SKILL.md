---
name: testing
description: Projetar e implementar testes rastreáveis para specs do SaaS DMA. Usar em unitários, integração, E2E, contract, carga, segurança, migrations, WebSocket e isolamento cross-tenant.
---

# Testing

## Fluxo obrigatório

1. Ler a spec e mapear cada `CA`, regra e cenário de erro a pelo menos um nível de teste.
2. Priorizar invariantes no teste mais baixo confiável e jornadas críticas em E2E.
3. Criar fixtures/factories com dois tenants, roles distintas e external IDs plausíveis.
4. Testar caso positivo, autorização negada, cross-tenant, concorrência, retry e falha parcial.
5. Isolar relógio, randomness, provider e Traccar com fakes/contract environment apropriados.
6. Executar suite relevante e reportar exatamente o que foi ou não validado.

## Pirâmide e contratos

- Unitário: regras, policies, máquina de estados e mapeamento.
- Integração: Prisma/PostgreSQL real, migrations, transações, Redis e outbox.
- Contract: adapters Traccar/provider contra contrato/versão suportada.
- E2E: API/web e jornadas SDD.
- Não funcional: carga realtime/reports, segurança, acessibilidade, backup/restore.

## Guardrails

- Não usar apenas mocks para provar isolamento ou constraints.
- Não compartilhar estado entre testes nem depender de ordem.
- Não mascarar flakiness com retries indiscriminados.
- Não registrar segredos/PII em snapshots.
- Referenciar IDs da spec no nome/metadado do teste quando prático.

## Saída

Entregar matriz requisito→teste, comandos/resultados, cobertura de risco e gaps explícitos.

