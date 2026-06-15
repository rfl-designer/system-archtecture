# Feature vertical ponta-a-ponta: a ordem canônica das camadas

O usuário aprendeu o fluxo completo de uma feature: Route → FormRequest → Controller → DTO → Action → Service → Model/VO → Event/Job → Resource → Inertia Page. Entendeu que cada camada só conhece a imediatamente abaixo e que a ordem é inviolável. Demonstrou aplicar em 5 cenários interativos: identificou peça faltante (DTO), código no lugar errado (extrair Action+Service), modelo anêmico (VO+Enum), God Service (quebrar em Actions+Services+Jobs) e ordenação correta do fluxo (Controller → FormRequest → Action → Service → Job).

**Evidence:** Acertou os 5 cenários interativos da lição 0005, demonstrando entender não só onde cada peça vive, mas também a ordem de chamada e as transformações de dados em cada fronteira.

**Implications:** O ciclo de fundamentos está completo. O usuário agora pode projetar qualquer feature com confiança arquitetural e escrever prompts precisos para IA. Próximos passos possíveis: multi-tenancy (como `tenant_id` atravessa as camadas), testes de arquitetura (tests que falham se alguém pular camada), Jobs e filas, revisão de código IA, ou integrações externas.
