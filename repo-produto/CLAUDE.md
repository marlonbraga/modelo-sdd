# {{PRODUTO}}: repositório de produto

Guarda o que vale para mais de um serviço. Não há código de produção aqui.

- Mude só em Specification (especificação do produto) ou Refinement (ADRs globais, C4 1 e 2, contratos).
- Toda mudança entra por PR, e o merge é de {{TECH_LEAD}}. O agente nunca faz o merge.
- ADRs globais são `GAD-NNN` em `.specs/STATE.md`. Não apague: marque como `superseded by GAD-NNN`.
- Critérios do produto têm ID próprio (`PNN-NN`), citado pelos serviços.
- Use os termos de `docs/glossario.md`.
