# Testes de Arquitetura com Pest Arch: protegendo as camadas com código

O usuário aprendeu a usar o `pestphp/pest-plugin-arch` para transformar o diagrama de camadas (Lições 0001–0005) em testes automáticos que falham quando alguém viola as regras de dependência. Entendeu a diferença entre assertions de dependência (`toOnlyUse`, `not->toUse`, `toBeUsedIn`) e estruturais (`toBeFinal`, `toHaveMethod`, `toExtend`), e demonstrou aplicar em 5 cenários interativos: identificou violações em Controller, escolheu o teste arch correto para uma violação, completou a lista de namespaces proibidos, identificou falhas estruturais, e analisou código gerado por IA contra as regras de arquitetura.

**Evidence:** Acertou os 5 cenários interativos da lição 0006, demonstrando saber tanto escrever quanto interpretar testes de arquitetura para as 7 regras de camada.

**Implications:** O usuário agora pode proteger qualquer codebase Laravel com arch tests no CI, bloqueando PRs que violem as camadas sem review humano. Próximos passos possíveis: multi-tenancy (como `tenant_id` atravessa as camadas), Jobs e filas (processamento assíncrono na arquitetura), revisão de código IA (avaliação sistemática de output de IA), ou integrações externas (HTTP Client, retries, circuit breaker).
