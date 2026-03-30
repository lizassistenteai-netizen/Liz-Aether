# Limitacoes Conhecidas

Este documento lista limitacoes atuais da implementacao.

## Parser e compilacao

- A etapa de parser da Liz-Aether e orientada a linhas/tokens.
- Parte da validacao semantica/sintatica final depende do compilador Python.

## Comentarios `//`

- O lexer usa heuristica para distinguir comentario de operador `//`.
- Em casos ambiguos, prefira espacos claros e codigo explicito.

## GUI em executavel

- Scripts GUI (`turtle`/`tkinter`) precisam de build com `hidden-import`.
- Janelas GUI podem ter comportamento sensivel ao ambiente Windows/sandbox.

## Compatibilidade

- `escolha/caso` exige Python 3.10+.
- O projeto atual e focado em Windows + Python local.

## O que NAO existe (ainda)

- Package manager proprio da linguagem.
- Compilacao para binario nativo de `.la`.
- Linter/formatter dedicado da sintaxe Liz-Aether.

---
**Navegacao**

- ⬅️ Anterior: [erros.md](erros.md)
- ➡️ Proximo: [visao-geral.md](../arquitetura/visao-geral.md)
