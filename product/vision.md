# Visão do produto

## Problema

Empresas de rastreamento precisam operar clientes, frota, dispositivos, chips, instalações, suporte e cobrança, mas o Traccar sozinho é principalmente uma plataforma de rastreamento. O SaaS DMA System adiciona a camada B2B2C de operação, governança, assinatura e marca, mantendo o Traccar como motor especializado.

## Proposta de valor

Fornecer uma operação pronta para empresas de rastreamento lançarem ou ampliarem sua marca sem desenvolver sua própria plataforma. Cada empresa recebe ambiente logicamente isolado, painel operacional, experiência white label e acesso controlado para seus clientes finais.

## Atores e cadeia de valor

```text
DMA System (Super Admin)
└── Empresa de rastreamento (Tenant)
    ├── Administradores e operadores
    └── Clientes finais
        ├── Usuários autorizados
        └── Veículos ↔ dispositivos ↔ chips
```

## Escopo do produto

O SaaS cobre governança de tenants, usuários e RBAC; CRM operacional; veículos, dispositivos, chips, instalações e manutenção; planos, assinaturas, faturas e limites; branding; auditoria; provisionamento e reconciliação com Traccar; rastreamento ao vivo, histórico, alertas, cercas, comandos e relatórios.

## Fronteiras

- O SaaS não implementa decodificação de protocolos GPS; isso pertence ao Traccar.
- O SaaS não consulta nem altera diretamente tabelas internas do Traccar.
- O primeiro app de usuário final deriva do Traccar Manager. O Traccar Client não é o app principal de consulta; ele serve para enviar a posição de um celular.
- Apps exclusivos por tenant são uma evolução, não requisito do MVP.

## Métricas de sucesso

- Tempo entre criação do tenant e primeiro dispositivo online.
- Taxa de provisionamentos concluídos sem intervenção.
- Dispositivos ativos, online e com comunicação atrasada por tenant.
- Usuários ativos, retenção e disponibilidade do rastreamento.
- MRR, churn, inadimplência e uso contra limites do plano.
- Erros de sincronização e tempo médio de recuperação.
- Zero incidente confirmado de acesso cross-tenant.

