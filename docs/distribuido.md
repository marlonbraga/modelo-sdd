# Projeto distribuído

| Onde | O que fica |
|---|---|
| Repositório de produto (modelo em `repo-produto/`) | Especificação do produto, C4 níveis 1 e 2, ADRs globais (`GAD-NNN`), glossário e contratos |
| Repositório de cada serviço (este modelo) | Especificação do serviço, ADRs locais (`AD-NNN`) e C4 nível 3 |

Repositório de produto deste projeto: {{URL_DO_REPO_PRODUTO}}

- Não copie textos entre repositórios: cite o ID e um link fixado em commit ou tag.
- Quando houver mudança central, o PR no repositório de produto entra antes do desenvolvimento nos serviços.
- O PR central acontece em Specification (especificação) ou Refinement (ADRs, C4 1 e 2, contratos).
- Trabalhando na nuvem, adicione os dois repositórios à sessão. Localmente, `claude --add-dir ../[repo-produto]`.
- Em um serviço, o glossário local só acrescenta termos; os do produto prevalecem.
