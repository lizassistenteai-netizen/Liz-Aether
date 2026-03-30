# 02 - Tipos e Colecoes

A linguagem fornece aliases em portugues para tipos Python.

## Tipos basicos

- `inteiro` -> `int`
- `decimal` -> `float`
- `texto` -> `str`
- `logico` -> `bool`
- `Vazio` -> `None`

## Colecoes

- `lista` -> `list`
- `fixo` -> `tuple`
- `mapa` -> `dict`
- `grupo` -> `set`
- `grupo_fixo` -> `frozenset`
- `serie` -> `range`
- `binario` -> `bytes`
- `binario_mutavel` -> `bytearray`
- `visao_memoria` -> `memoryview`

## Exemplos

```liz
numeros = lista([1, 2, 3])
pares = grupo([2, 4, 6])
dados = mapa(nome="Liz", idade=20)
mostrar(tipo(numeros).__name__)
mostrar(dados["nome"])
```

---
**Navegacao**

- ⬅️ Anterior: [01-sintaxe.md](01-sintaxe.md)
- ➡️ Proximo: [03-operadores.md](03-operadores.md)
