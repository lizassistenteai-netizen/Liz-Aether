# 07 - Excecoes

## Blocos

- `tentar` -> `try`
- `falhar` -> `except`
- `garantir` -> `finally`

## Lancamento e assercao

- `lancar` -> `raise`
- `checar` -> `assert`

## Excecoes alias

- `ErroSintaxe`
- `ErroNome`
- `ErroTipo`
- `ErroValor`
- `ErroDivisaoZero`

## Exemplo

```liz
tentar:
    valor = 10 / 0
falhar ErroDivisaoZero:
    mostrar("divisao por zero")
garantir:
    mostrar("fim")
```

## Formatacao de erros no runtime

O REPL e CLI mostram erros no formato:

```text
[ErroNome] mensagem
```
