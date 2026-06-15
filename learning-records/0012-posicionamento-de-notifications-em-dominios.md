# Posicionamento de Notifications em arquitetura por domínios

Ficou estabelecido que Notifications pertencentes a um único domínio ficam em `app/Domains/{Domain}/Notifications/`, enquanto notificações globais ou reutilizáveis ficam em `app/Shared/Notifications/`. Também ficou registrado que `app/Domains/Notifications/` só deve existir se notificações virarem um domínio real, com regras próprias como preferências, templates, canais, consentimento, logs de entrega, unsubscribe ou throttling.

**Implications:** Em futuras features, a Notification deve apenas formatar e entregar a mensagem; a decisão de quando notificar deve ficar em Action, Domain Event ou Listener. Se houver fila, escolher um único ponto principal de enfileiramento — Listener com `ShouldQueue` ou Notification com `ShouldQueue` — sem duplicar assíncrono sem necessidade.
