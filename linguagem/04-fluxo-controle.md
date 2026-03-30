# 04 - Fluxo de Controle

## Condicionais

- `se`
- `ouse`
- `senao`

```liz
idade = 20
se idade >= 18:
    mostrar("maior")
ouse idade == 17:
    mostrar("quase")
senao:
    mostrar("menor")
```

## Lacos

- `para`
- `enquanto`
- `parar` (`break`)
- `pular` (`continue`)

```liz
para i em [1, 2, 3, 4]:
    se i % 2 != 0:
        pular
    mostrar(i)
```

## Match/case (Python 3.10+)

- `escolha`
- `caso`

Se o runtime for Python abaixo de 3.10, o compilador retorna erro para `escolha/caso`.

---
**Navegacao**

- ⬅️ Anterior: [03-operadores.md](03-operadores.md)
- ➡️ Proximo: [05-funcoes.md](05-funcoes.md)
