---
name: security
description: Fazer threat modeling e revisão de segurança/LGPD do SaaS DMA. Usar em autenticação, tenancy, uploads, integrações, billing, logs, dados de localização, comandos críticos, secrets e preparação de release.
---

# Security

## Fluxo obrigatório

1. Ler `../../architecture/security.md`, multi-tenancy e a spec afetada.
2. Identificar ativos, fronteiras de confiança, atores e abusos com STRIDE ou método equivalente.
3. Revisar authn, authz, tenancy, validação, rate limit, segredo, criptografia, logging e dependências.
4. Mapear dados pessoais, finalidade, base, acesso, retenção e eliminação.
5. Para comando crítico, exigir permissão dedicada, confirmação, idempotência, motivo, auditoria e controle adicional definido.
6. Criar testes/mitigações verificáveis e registrar risco residual/owner.

## Guardrails

- Tratar localização, documento, contato e histórico como dados pessoais.
- Não colocar token, senha, credencial, payload secreto ou coordenada desnecessária em logs.
- Proteger URLs externas contra SSRF e uploads contra conteúdo ativo/malware.
- Usar secret manager, TLS, encryption at rest/backups e rotação.
- Aplicar menor privilégio a DB, Redis, Traccar, CI e operadores.
- Não declarar conformidade LGPD apenas por criptografia; exigir governança e processos.

## Saída

Classificar achados por impacto/explorabilidade, citar evidência e propor correção/teste. Bloquear release para cross-tenant, bypass auth, segredo exposto ou comando crítico inseguro.

