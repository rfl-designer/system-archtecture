# Posicionamento de DTOs em arquitetura por domínios

Ficou estabelecido que, no padrão atual da arquitetura por domínios, DTOs têm pasta própria dentro do domínio: `app/Domains/{Domain}/DTOs/`. Eles não devem ser co-locados dentro de `Actions/` porque são contratos entre camadas — normalmente usados por Requests, Actions, Resources e testes — e não detalhes privados de uma Action.

**Implications:** Em futuras features, usar `app/Domains/{Domain}/DTOs/` para DTOs específicos do domínio e `app/Shared/DTOs/` apenas para DTOs realmente genéricos/reutilizáveis. Co-locar DTOs com Actions só faz sentido se a codebase adotar explicitamente um estilo de feature folder, como `app/Domains/Orders/Features/CreateOrder/`.
