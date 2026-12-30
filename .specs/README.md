# Especificações de {{PRODUTO}}

O **que** o sistema faz. O **como** está em [`../docs/arquitetura.md`](../docs/arquitetura.md) e as decisões em [`STATE.md`](STATE.md).

## Como ler

- Uma pasta por funcionalidade: `features/FNN-nome/` (`spec.md`, `design.md`, `tasks.md`). Modelos em [`../docs/modelos/`](../docs/modelos/).
- Critérios com ID estável (`FNN-NN`) em EARS. IDs nunca são renumerados nem reaproveitados.
- Os títulos das seções ficam em inglês porque o validador da skill os exige; o conteúdo é em português.
- Antes de pedir aprovação: `python3 <pasta-da-skill>/scripts/validate_spec.py FNN-nome --root .`

A próxima funcionalidade é a `F01`.

## Funcionalidades

| Id | Funcionalidade | Status |
|---|---|---|

## Fora do escopo

- [O que o produto não fará]
