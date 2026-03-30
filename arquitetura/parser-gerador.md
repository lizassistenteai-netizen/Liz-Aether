# Parser e Gerador Python

## Parser

`class Parser` recebe lista de tokens e monta `ProgramNode` com `StatementNode`.

- Parser acompanha nivel de indentacao.
- Agrupa tokens por linha de codigo.
- Detecta `DEDENT` inesperado.

## Gerador

`class PythonGenerator` traduz statement por statement.

### Transformacoes importantes

- Keyword map completo Liz-Aether -> Python.
- `nao eh` -> `is not`
- `nao em` -> `not in`
- Traducoes de identificador (`__origem__`, `superior`).
- Reescrita de expressoes dentro de f-strings.

## Validacao extra

`LizAetherCompiler._validate_program()` bloqueia `escolha/caso` em runtime Python < 3.10.

---
**Navegacao**

- ⬅️ Anterior: [lexer.md](lexer.md)
- ➡️ Proximo: [runtime.md](runtime.md)
