# Arquitetura do produto

Substitua os textos entre colchetes. O nível 3 fica no repositório de cada serviço.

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
