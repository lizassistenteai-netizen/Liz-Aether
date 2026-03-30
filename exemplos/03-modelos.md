# 03 - Modelos e Metodos

```liz
modelo Pessoa:
    fn __origem__(eu, nome, idade):
        eu.nome = nome
        eu.idade = idade

    fn resumo(eu):
        retornar f"{eu.nome} ({eu.idade})"

fn principal():
    p = Pessoa("Liz", 20)
    mostrar(p.resumo())

principal()
```

---
**Navegacao**

- ⬅️ Anterior: [02-funcoes.md](02-funcoes.md)
- ➡️ Proximo: [04-colecoes.md](04-colecoes.md)
