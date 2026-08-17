# Fluxo — rastreamento em tempo real

```mermaid
sequenceDiagram
  participant GPS as Rastreador
  participant T as Traccar
  participant G as Gateway SaaS
  participant R as Redis
  participant UI as Web/App
  GPS->>T: posição por protocolo
  T-->>G: WebSocket position/event
  G->>G: resolve externalId e tenant
  G->>R: publica canal tenant/device
  UI->>G: conexão autenticada
  G->>G: calcula devices autorizados
  R-->>G: atualização
  G-->>UI: mensagem filtrada
```

## Garantias

- Mensagem desconhecida ou sem mapeamento é descartada e medida.
- Toda entrega exige tenant e autorização do device.
- Ordem pode ser eventual; cliente usa timestamp/position ID para ignorar regressões.
- Ao reconectar, UI consulta snapshot REST e depois assina deltas.
- Backpressure prioriza última posição por device; eventos não descartáveis usam canal durável quando necessário.

