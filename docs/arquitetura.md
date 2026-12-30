# Arquitetura atual

Retrato do que está implementado. Substitua os textos entre colchetes. As decisões ficam em [`.specs/STATE.md`](../.specs/STATE.md).

## Nível 1: contexto

```mermaid
C4Context
  title Contexto - {{PRODUTO}}
  Person(usuario, "[Usuário]", "[O que ele faz]")
  System(sistema, "{{PRODUTO}}", "[Responsabilidade]")
  System_Ext(externo, "[Sistema externo]", "[Para que serve]")
  Rel(usuario, sistema, "[usa para]")
  Rel(sistema, externo, "[integra por]")
```

## Nível 2: contêineres

```mermaid
C4Container
  title Contêineres - {{PRODUTO}}
  Person(usuario, "[Usuário]")
  System_Boundary(sistema, "{{PRODUTO}}") {
    Container(app, "[Aplicação]", "[Tecnologia]", "[Responsabilidade]")
    ContainerDb(dados, "[Armazenamento]", "[Tecnologia]", "[O que guarda]")
  }
  Rel(usuario, app, "[usa]")
  Rel(app, dados, "[lê e grava]")
```

## Nível 3: componentes

```mermaid
C4Component
  title Componentes - [Aplicação]
  Container_Boundary(app, "[Aplicação]") {
    Component(entrada, "[Interface ou API]", "[Tecnologia]", "[Responsabilidade]")
    Component(casos, "[Aplicação]", "[Tecnologia]", "[Casos de uso]")
    Component(dominio, "[Domínio]", "[Tecnologia]", "[Regras de negócio]")
    Component(infra, "[Infraestrutura]", "[Tecnologia]", "[Persistência e integrações]")
  }
  Rel(entrada, casos, "chama")
  Rel(casos, dominio, "usa")
  Rel(infra, casos, "implementa interfaces de")
```

## Regras de dependência

- As dependências apontam para o domínio.
- O domínio não conhece interface, banco nem integrações.
- Testes de arquitetura quebram o build se isso mudar.
