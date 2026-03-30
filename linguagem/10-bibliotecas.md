# 10 - Bibliotecas Alias

Aliases de modulos Python disponiveis no runtime:

- `astros` -> `math`
- `acaso` -> `random`
- `tempo` -> `time`
- `data` -> `datetime`
- `padrao` -> `re`
- `sistema` -> modulo combinado com recursos de `os` e referencia `sys`

## Exemplo

```liz
incluir acaso
mostrar(acaso.randint(1, 10))
```

```liz
incluir astros
mostrar(astros.sqrt(81))
```

## Observacao

No executavel, se um modulo nao estiver embutido, use hidden-import no build.

---
**Navegacao**

- ⬅️ Anterior: [09-builtins.md](09-builtins.md)
- ➡️ Proximo: [mapa-palavras-chave.md](../referencia/mapa-palavras-chave.md)
