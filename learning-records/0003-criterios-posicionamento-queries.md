# Critérios para posicionamento de queries: Controller, Scope, Action ou Query Object

O usuário aprendeu o decision tree de 4 perguntas para decidir onde colocar uma query Eloquent: (1) é reutilizada? → (2) expressa estado do modelo? → Scope; (3) é complexa (≥ 4 cláusulas, joins, subqueries)? → Query Object; (4) faz parte de caso de uso com side effects? → Action; senão → Controller. Demonstrou aplicar corretamente em 5 cenários interativos. Próximo passo natural: aprofundar em Query Objects com exemplos reais de composição (`when`, subqueries, `addSelect`) ou explorar a diferença Action vs Service.

**Evidence:** Acertou os 5 cenários interativos da lição 0001 e demonstrou entendimento dos tradeoffs (quando um scope vira query object, quando um controller pede uma action).
