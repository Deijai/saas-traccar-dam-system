# Segurança e LGPD

## Controles mínimos

- Deny-by-default no RBAC e menor privilégio.
- Tenant derivado da sessão e filtro obrigatório em toda camada de dados.
- Rate limit por IP, usuário, tenant e endpoint sensível.
- Validação estrita de DTOs, limites de payload e allowlist de campos.
- Segredos em secret manager; nunca no repositório, log ou resposta.
- TLS em trânsito e criptografia de volumes/backups; campos altamente sensíveis com criptografia de aplicação quando necessário.
- Logs estruturados com correlation ID e sem tokens, senhas ou localização excessiva.
- Dependências e imagens verificadas continuamente.

## Comandos críticos

Bloqueio de motor, desbloqueio e equivalentes exigem permissão específica, veículo autorizado, dispositivo online quando aplicável, confirmação explícita, motivo, idempotency key, auditoria imutável e status final. Política pode exigir MFA recente ou aprovação dupla. Nunca registrar payload secreto em claro.

## LGPD

- Mapear finalidade e base legal para identidade, contato, localização e histórico.
- Minimizar coleta, definir retenção e permitir exportação/correção/exclusão quando juridicamente aplicável.
- Separar controlador/operador conforme contrato entre DMA, tenant e cliente final.
- Registrar consentimento quando ele for a base legal; consentimento não deve ser usado indiscriminadamente.
- Anonimizar ou eliminar dados ao fim da retenção, preservando apenas obrigações legais.
- Manter processo de incidente, titulares, suboperadores e transferência internacional.

## Auditoria

Registrar ator, tenant, ação, recurso, resultado, motivo, IP, user-agent, correlation ID e diff seguro. Auditoria não substitui logs técnicos e deve possuir retenção e acesso restritos.

