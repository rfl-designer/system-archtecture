# Action vs Service: diferença e hierarquia de chamada

O usuário aprendeu a distinção fundamental: **Action** = caso de uso atômico (1 método `execute()`, nome no imperativo, orquestra passos, recebe DTO); **Service** = capacidade técnica reutilizável (vários métodos coesos, nome como substantivo, tem interface para troca de implementação, NÃO orquestra). Aprendeu também a hierarquia Controller → Action → Service e o anti-padrão God Service (classe `XxxService` com > 5 métodos não relacionados). Demonstrou aplicar corretamente em 5 cenários interativos.

**Evidence:** Acertou os 5 cenários interativos da lição 0003, distinguindo quando usar Action (CancelOrder, InviteMember, ExportSalesReport) vs Service (TransactionalMail, LoyaltyDiscountCalculator) vs Job (trabalho assíncrono).

**Implications:** O usuário agora tem todas as peças fundamentais do fluxo arquitetural: Controller (orquestração HTTP), Form Request (validação), DTO (contrato de dados), Action (caso de uso), Service (capacidade técnica), Query Object (consulta complexa), Model Scope (filtro reutilizável), API Resource (resposta controlada), Job (trabalho assíncrono). Próximo passo natural: juntar tudo em um exemplo prático completo (feature vertical ponta-a-ponta) ou aprofundar em Value Objects e linguagem ubíqua (DDD).
