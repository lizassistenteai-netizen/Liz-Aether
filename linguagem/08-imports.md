# 08 - Imports e Modulos

## Sintaxe

- `incluir` -> `import`
- `de` -> `from`
- `como` -> `as`

Exemplos:

```liz
incluir acaso
incluir tempo
```

```liz
de acaso incluir randint como sorteio
```

## Modulos .la

O interpretador registra um import hook para carregar:

- `modulo.la`
- `modulo/__init__.la`

Isso permite importar codigo escrito em Liz-Aether como modulo.

## Busca de modulos

A busca usa `sys.path` e diretorio atual.

---
**Navegacao**

- ⬅️ Anterior: [07-excecoes.md](07-excecoes.md)
- ➡️ Proximo: [09-builtins.md](09-builtins.md)
