# modelo-sdd

Modelo de repositório para desenvolvimento orientado a especificações (SDD) com agentes de IA.

## Como usar

1. Neste repositório, clique em **Use this template** para criar o novo.
2. Substitua os marcadores `{{PRODUTO}}`, `{{DESCRICAO_CURTA}}` e `{{TECH_LEAD}}`.
3. Copie o [GitHub Project modelo](https://github.com/users/marlonbraga/projects/8) (**Make a copy**) e ligue a cópia ao repositório. O modelo de repositório não copia o quadro.
4. Proteja a `main`: exigir PR e o check `Compilar e testar`, sem exceção para administradores.
5. Instale as skills: `npx @tech-leads-club/agent-skills install -s tlc-spec-driven` e as de apoio citadas em `docs/agentes/`.
6. Ajuste `.github/workflows/ci.yml` à tecnologia do projeto.
7. Preencha `docs/arquitetura.md` e `docs/glossario.md`.

Projeto distribuído: veja `docs/distribuido.md` e a pasta `repo-produto/`. Num repositório único, apague os dois.

## Mapa

| Caminho | Conteúdo |
|---|---|
| `CLAUDE.md` | Regras gerais e qual arquivo ler em cada coluna |
| `docs/agentes/` | Instruções de cada etapa |
| `docs/arquitetura.md` | C4 da arquitetura atual, a preencher |
| `docs/glossario.md` | Linguagem ubíqua |
| `docs/modelos/` | Modelos de `spec.md`, `design.md` e `tasks.md` |
| `.specs/README.md` | Índice das especificações |
| `.specs/STATE.md` | ADRs (decisões de arquitetura) |
| `.specs/features/` | Uma pasta por funcionalidade |
| `repo-produto/` | Modelo do repositório central de produto |
