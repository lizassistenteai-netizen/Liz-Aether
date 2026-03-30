# Visao Geral da Arquitetura

O interpretador Liz-Aether e composto por camadas.

## Pipeline principal

1. `Lexer`: converte codigo fonte em tokens.
2. `Parser`: agrupa tokens em statements por linha/indentacao.
3. `PythonGenerator`: traduz tokens Liz-Aether para Python.
4. `compile()/exec()`: runtime Python executa o codigo gerado.

## Componentes centrais

- `LizAetherCompiler`
- `LizAetherInterpreter`
- `LizAetherREPL`
- `LizAetherModuleFinder` / `LizAetherModuleLoader`

## Estrategia de design

A linguagem nao implementa um AST semantico completo de alto nivel. Ela usa traducao direta para Python para manter simplicidade e alto reaproveitamento do runtime Python.

## Consequencia pratica

A maior parte da semantica e herdada do Python, mas com tokens, aliases e experiencia de uso em portugues.

---
**Navegacao**

- ⬅️ Anterior: [limitacoes.md](../referencia/limitacoes.md)
- ➡️ Proximo: [lexer.md](lexer.md)
