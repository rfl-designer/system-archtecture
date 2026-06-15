# Timeline como read-model cross-context

O usuário identificou que `TimelineEntryDTO` não é uma representação de `Activity`, mas a entrada normalizada de um read-model 360° que agrega múltiplas fontes: `Activity` em Activities, `Sale` e `PreSale` em Sales, e `DealStageHistory` em Pipeline. Nesse caso, a Timeline pertence ao contexto agregador/consumidor definido pelo ADR-0039 em Entities, e seus transformers produzem o mesmo contrato de leitura (`TimelineEntryDTO`) a partir de modelos de contextos diferentes.

**Implications:** Para futuras decisões de posicionamento, transformers de projeção para um read-model cross-context devem ficar junto do read-model/agregador que define o contrato de saída, não dentro dos domínios fonte. Os domínios fonte expõem dados/consultas; o contexto de leitura normaliza, mescla e ordena para a experiência 360°.
