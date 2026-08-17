# SPEC 020 — Relatórios

**Status:** draft  
**Objetivo:** gerar relatórios operacionais e gerenciais autorizados, escaláveis e exportáveis.

## Contexto e atores

Operadores e customers executam relatórios conforme grants; Super Admin vê métricas agregadas da plataforma, não detalhes sem justificativa.

## Requisitos funcionais

- `RF-020-001` Catálogo inicial: viagens/paradas, eventos, velocidade, distância, geofence, devices offline, instalações, manutenções e uso.
- `RF-020-002` Filtrar por período, vehicles, customers, drivers e timezone aplicável.
- `RF-020-003` Visualizar resumo e gerar export assíncrono CSV/XLSX/PDF conforme suporte.
- `RF-020-004` Acompanhar/cancelar job e baixar artefato temporário.
- `RF-020-005` Agendamento e envio são fase posterior, sujeitos à mesma autorização.

## Requisitos não funcionais

- `RNF-020-001` Jobs têm limites, prioridade, timeout e quotas por tenant.
- `RNF-020-002` Arquivos são privados, criptografados e expiram.
- `RNF-020-003` Resultado registra fonte, filtros e data de geração.
- `RNF-020-004` Relatórios pesados não degradam realtime.

## Regras de negócio

- `RN-020-001` Autorização ocorre ao criar job e ao baixar.
- `RN-020-002` Relatório vehicle histórico usa assignments correspondentes.
- `RN-020-003` Retenção/plano limitam intervalo e granularidade.
- `RN-020-004` Campos sensíveis dependem de permissão adicional.

## Modelo de dados

`ReportDefinition`, `ReportJob`, `ReportArtifact`, filtros JSON validados e mappings; dados técnicos são consultados no Traccar.

## Endpoints

`GET /api/v1/reports/catalog`; `POST /reports/jobs`; `GET /reports/jobs/{id}`; `POST /{id}/cancel`; `GET /{id}/download` com autorização/redirect assinado.

## Permissões e Traccar

`reports:<type>:read|export`, mais grants dos recursos. Adapter Traccar normaliza reports técnicos; relatórios SaaS consultam réplicas/tabelas próprias.

## Validações e erros

Filtros seguem schema por tipo; intervalos/quantidade limitados. `422 REPORT_RANGE_EXCEEDED`, `429 REPORT_QUOTA_EXCEEDED`, `503 REPORT_SOURCE_UNAVAILABLE`.

## Critérios de aceite e testes

- `CA-020-001` Job não inclui vehicle sem grant.
- `CA-020-002` Grant revogado impede download posterior.
- `CA-020-003` Timezone e totais são determinísticos.
- `CA-020-004` Quota protege workers sem perder jobs aceitos.
- Testar cada definição, grandes volumes, cancelamento, artifacts e cross-tenant.

## Definition of Done

DoD comum, catálogo/formato inicial aprovados e capacidade medida.

