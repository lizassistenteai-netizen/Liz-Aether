# 05 - Funcoes

## Declaracao

`fn` equivale a `def`.

```liz
fn soma(a, b):
    retornar a + b
```

## Retorno

- `retornar`

## Lambda

- `anon` -> `lambda`

```liz
dobro = anon x: x * 2
mostrar(dobro(21))
```

## Yield

- `gerar` -> `yield`

```liz
fn contador(n):
    i = 0
    enquanto i < n:
        gerar i
        i += 1
```

## Escopo

- `universal` -> `global`
- `externo` -> `nonlocal`

---
**Navegacao**

- ⬅️ Anterior: [04-fluxo-controle.md](04-fluxo-controle.md)
- ➡️ Proximo: [06-modelos.md](06-modelos.md)
