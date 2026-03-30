# 06 - Modelos (Classes)

`modelo` equivale a `class`.

## Construtor

- `__origem__` -> `__init__`
- `eu` -> `self`

```liz
modelo Pessoa:
    fn __origem__(eu, nome):
        eu.nome = nome

    fn apresentar(eu):
        retornar f"Ola, eu sou {eu.nome}"
```

## Heranca

- `superior()` -> `super()`

```liz
modelo Base:
    fn __origem__(eu):
        eu.x = 1

modelo Filho(Base):
    fn __origem__(eu):
        superior().__origem__()
```

## Observacao

Expressoes dentro de f-strings passam pelo tradutor da linguagem (incluindo `eu` -> `self`).

---
**Navegacao**

- ⬅️ Anterior: [05-funcoes.md](05-funcoes.md)
- ➡️ Proximo: [07-excecoes.md](07-excecoes.md)
