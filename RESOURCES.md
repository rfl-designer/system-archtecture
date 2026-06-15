# Arquitetura Laravel/Inertia Resources

## Knowledge

- [Laravel Docs: Controllers](https://laravel.com/docs/controllers)
  Fonte oficial para entender controllers como ponto de entrada HTTP e retorno de respostas. Use para: limites do controller, resource controllers e route model binding.
- [Laravel Docs: Validation](https://laravel.com/docs/validation)
  Fonte oficial para validação e Form Requests. Use para: separar validação/autorização do controller e entender `$request->validated()`.
- [Laravel Docs: Authorization](https://laravel.com/docs/authorization)
  Fonte oficial para policies e gates. Use para: decidir onde regras de permissão vivem.
- [Laravel Docs: Eloquent ORM](https://laravel.com/docs/eloquent)
  Fonte oficial para models, relationships, casts, scopes e persistência. Use para: evitar models anêmicos demais ou inchados demais.
- [Laravel Docs: Database](https://laravel.com/docs/database)
  Fonte oficial para conexões, queries e transações de banco (`DB::transaction`). Use para: atomicidade, rollback automático, retries de deadlock e limites de consistência dentro do banco.
- [Laravel Docs: Queries — Pessimistic Locking](https://laravel.com/docs/queries#pessimistic-locking)
  Fonte oficial para `lockForUpdate()` e `sharedLock()`. Use para: invariantes fortes que dependem de leitura+escrita concorrente, como estoque ou uso único de cupom.
- [Laravel Docs: Eloquent Events and Observers](https://laravel.com/docs/eloquent#events)
  Fonte oficial para eventos de ciclo de vida do Eloquent, observers, registro de observers e comportamento com transações. Use para: decidir quando usar Observer em vez de Action ou Domain Event.
- [Laravel Docs: Eloquent API Resources](https://laravel.com/docs/eloquent-resources)
  Fonte oficial para transformar models em arrays de resposta. Use para: controlar props/API payloads sem vazar models inteiros.
- [Laravel Docs: HTTP Client](https://laravel.com/docs/http-client)
  Fonte oficial para integrações externas. Use para: automações, APIs de terceiros, retries, timeouts e testes com fakes.
- [Laravel Docs: Testing](https://laravel.com/docs/testing)
  Fonte oficial para testes Laravel. Use para: feature tests, database assertions e fakes.
- [Laravel Docs: Mocking](https://laravel.com/docs/mocking)
  Fonte oficial para fakes em testes Laravel, incluindo Event::fake(), Mail::fake(), Bus::fake() e assertions de eventos. Use para: testar Events/Listeners sem executar efeitos colaterais reais.
- [Pest Docs: Writing Tests](https://pestphp.com/docs/writing-tests)
  Fonte oficial para Pest. Use para: estilo de teste, expectations e organização de testes.
- [Inertia.js Docs: Responses](https://inertiajs.com/responses)
  Fonte oficial para entender como Laravel retorna páginas Inertia e props. Use para: fronteira backend/frontend.
- [Inertia.js Docs: Pages](https://inertiajs.com/pages)
  Fonte oficial para estrutura de páginas no client. Use para: organização de páginas React usadas pelo Inertia.
- [Inertia.js Docs: Forms](https://inertiajs.com/forms)
  Fonte oficial para submissão de forms com Inertia. Use para: loading states, erros de validação e UX de forms.
- [Inertia.js Docs: Validation](https://inertiajs.com/validation)
  Fonte oficial para como erros de validação Laravel chegam ao frontend Inertia. Use para: não duplicar validação no React.
- [React Docs: Thinking in React](https://react.dev/learn/thinking-in-react)
  Fonte oficial para decompor UI em componentes e estado. Use para: separar página, componentes e estados locais.
- [React Docs: TypeScript](https://react.dev/learn/typescript)
  Fonte oficial para React com TypeScript. Use para: props tipadas, componentes e eventos.
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
  Fonte oficial para fundamentos TypeScript. Use para: tipos, interfaces, narrowing e modelagem de props.
- [Martin Fowler: Service Layer](https://martinfowler.com/eaaCatalog/serviceLayer.html)
  Referência clássica sobre camada de serviço como fronteira de operações da aplicação. Use para: discutir quando usar Service/Action.
- [Martin Fowler: Data Transfer Object](https://martinfowler.com/eaaCatalog/dataTransferObject.html)
  Referência clássica sobre DTOs como transporte de dados entre fronteiras. Use para: DTOs de entrada/saída sem misturar HTTP, model e UI.
- [Matthias Noback: Is it a DTO or a Value Object?](https://matthiasnoback.nl/2022/09/is-it-a-dto-or-a-value-object/)
  Diferenciação precisa entre DTO (schema sem garantias de negócio) e Value Object (schema + invariantes). Use para: decidir se uma classe de dados deve ser DTO ou Value Object.
- [Spatie: laravel-data](https://spatie.be/docs/laravel-data/v4/introduction)
  Pacote de DTOs para Laravel. Cria DTOs tipados, com casting e transformação. Use para: referência de implementação quando FormRequest simples não basta.
- [Eric Evans: _Domain-Driven Design_](https://www.domainlanguage.com/ddd/)
  Livro fundador de DDD. Use para: linguagem ubíqua, entidades, value objects, aggregates e bounded contexts quando avançarmos.
- [Martin Fowler: DDD Aggregate](https://martinfowler.com/bliki/DDD_Aggregate.html)
  Explicação concisa de aggregate como cluster de objetos tratado como unidade para alterações de dados. Use para: definir aggregate root, fronteira de consistência e referências externas por identidade.
- [Spatie: Laravel Beyond CRUD](https://stitcher.io/blog/laravel-beyond-crud-01-domain-oriented-laravel)
  Série prática sobre organizar Laravel por domínio. Use para: comparar estrutura Laravel convencional com estrutura orientada a domínio.
- [Pest Arch: Documentação Oficial](https://pestphp.com/docs/arch-testing)
  Documentação completa do plugin de testes de arquitetura do Pest. Use para: referência de API (toOnlyUse, not->toUse, toBeFinal, toHaveMethod, etc.).
- [GitHub: pestphp/pest-plugin-arch](https://github.com/pestphp/pest-plugin-arch)
  Repositório oficial do plugin. Use para: issues, changelog, exemplos da comunidade.
- [Google Engineering Practices: What to look for in a code review](https://google.github.io/eng-practices/review/reviewer/looking-for.html)
  Guia de revisão de código com checklist de design, funcionalidade, complexidade, testes, nomes, comentários, estilo, consistência e documentação. Use para: transformar revisão de código IA em uma sequência objetiva de verificação.
- [Google Engineering Practices: The Standard of Code Review](https://google.github.io/eng-practices/review/reviewer/standard.html)
  Define o padrão de aprovação: favorecer mudanças que melhoram a saúde geral do sistema, sem exigir perfeição. Use para: separar bloqueadores, sugestões e nits em reviews de IA.
- [GitHub Docs: Reviewing proposed changes in a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/reviewing-proposed-changes-in-a-pull-request)
  Documentação operacional sobre revisar diffs, commits, arquivos alterados e submeter uma review. Use para: estruturar o rito de review em PRs reais.
- [GitHub Docs: Using GitHub Copilot code review](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/request-a-code-review/use-code-review)
  Documenta como usar review automatizada do Copilot e deixa claro que seus comentários não contam como aprovação humana obrigatória. Use para: tratar revisão por IA como apoio, não como substituto da decisão do revisor.
- [OWASP Code Review Guide](https://owasp.org/www-project-code-review-guide/)
  Guia da OWASP para revisão manual de segurança e identificação de vulnerabilidades. Use para: adicionar uma passada de segurança quando o código IA tocar autenticação, autorização, input externo, uploads, pagamentos ou dados sensíveis.
- [Laravel Docs: Queues](https://laravel.com/docs/queues)
  Documentação oficial sobre filas, Jobs, supervisores, retries, batching e Horizon. Use para: tudo relacionado a processamento assíncrono — dispatch, handle, failed, retry, timeout, backoff.
- [Laravel Docs: Events](https://laravel.com/docs/events)
  Documentação oficial sobre eventos, listeners, event discovery, queued listeners, subscribers e dispatch after commit. Use para: modelar fatos de domínio e reações desacopladas em Laravel.
- [Laravel Docs: Job Events](https://laravel.com/docs/queues#job-events)
  Eventos de ciclo de vida do Job (queued, processed, failed). Use para: logging, monitoramento e alertas de Jobs.
- [Laravel Docs: Job Batching](https://laravel.com/docs/queues#job-batching)
  Processamento de lotes de Jobs com then/catch/finally. Use para: importação de CSVs grandes, processamento em chunks com callback de conclusão.
- [Laravel Horizon](https://laravel.com/docs/horizon)
  Dashboard e configuração avançada de filas com Redis. Use para: monitoramento, balanceamento de workers e priorização de filas.
- [Laravel Docs: Global Scopes](https://laravel.com/docs/eloquent#global-scopes)
  Mecanismo oficial do Eloquent para aplicar constraints automaticamente a todas as queries de um model. Use para: implementar a Camada 3 da fronteira de segurança com `tenant_id`.
- [Spatie: laravel-multitenancy](https://spatie.be/docs/laravel-multitenancy/v3/introduction)
  Pacote robusto para multi-tenancy em Laravel. Suporta single DB e DB por tenant. Use para: referência de implementação madura, eventos de ciclo de vida do tenant, comandos de console tenant-aware.
- [Stancl: Tenancy for Laravel](https://tenancyforlaravel.com/docs/v3/)
  Pacote completo de multi-tenancy com identificação por domínio, múltiplas estratégias e eventos de lifecycle. Use para: referência quando single DB não basta e precisa de DB por tenant ou schema por tenant.

## Wisdom (Communities)

- [Laravel.io Forum](https://laravel.io/forum)
  Comunidade Laravel de longa data. Use para: dúvidas de arquitetura Laravel e revisão de abordagens.
- [Laracasts Discuss](https://laracasts.com/discuss)
  Fórum com muitos exemplos práticos de Laravel. Use para: comparar soluções idiomáticas e padrões usados no ecossistema.
- [Laravel Discord](https://discord.com/invite/laravel)
  Comunidade em tempo real. Use para: obter feedback rápido sobre dúvidas específicas.
- [Inertia.js Discord](https://discord.gg/inertiajs)
  Comunidade focada em Inertia. Use para: dúvidas sobre forms, props, adapters e integração Laravel/React.
- [Reactiflux Discord](https://www.reactiflux.com/)
  Comunidade React grande e moderada. Use para: dúvidas React/TypeScript que não sejam específicas de Laravel.

## Gaps

- Precisamos coletar exemplos reais de código/problemas do usuário para calibrar os exercícios de revisão de IA.
- Precisamos coletar prompts reais usados pelo usuário em agentes de código para refinar o template de revisão CAFE com exemplos do próprio fluxo de trabalho.
