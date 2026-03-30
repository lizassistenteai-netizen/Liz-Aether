# 05 - Tratamento de Erro

```liz
fn principal():
    tentar:
        valor = 1 / 0
        mostrar(valor)
    falhar ErroDivisaoZero:
        mostrar("Nao pode dividir por zero")
    garantir:
        mostrar("Fim")

principal()
```
