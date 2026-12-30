# State

## Decisions

### AD-001
- **Decision**: Desenvolver orientado a especificações, com a skill `tlc-spec-driven`.
- **Reason**: O agente precisa de critérios verificáveis antes de codificar.
- **Trade-off**: Mais etapas e aprovações em mudanças pequenas.
- **Scope**: Todo o repositório
- **Date**: 2026-12-30
- **Status**: active

### AD-002
- **Decision**: Registrar ADRs nesta seção, no formato da skill, sem arquivo paralelo.
- **Reason**: Um único registro evita decisões divergentes.
- **Trade-off**: O arquivo cresce; decisões só de uma funcionalidade ficam no `design.md`.
- **Scope**: Todo o repositório
- **Date**: 2026-12-30
- **Status**: active

### AD-003
- **Decision**: A `main` só muda por PR com o check `Compilar e testar` aprovado, e o merge é humano.
- **Reason**: Nada entra sem verificação automática e revisão.
- **Trade-off**: O agente para e espera o merge.
- **Scope**: Todo o repositório
- **Date**: 2026-12-30
- **Status**: active
