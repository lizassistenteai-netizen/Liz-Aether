# Erros e Mensagens

## Aliases de erro

| Alias Liz-Aether | Excecao Python |
|---|---|
| `ErroSintaxe` | `SyntaxError` |
| `ErroNome` | `NameError` |
| `ErroTipo` | `TypeError` |
| `ErroValor` | `ValueError` |
| `ErroDivisaoZero` | `ZeroDivisionError` |

## Formatos comuns

```text
[ErroSintaxe] mensagem
[ErroNome] mensagem
[ErroTipo] mensagem
```

## Fontes frequentes de erro

1. Indentacao inconsistente.
2. String nao fechada.
3. Caminho `.la` incorreto.
4. Modulo nao encontrado no executavel.
5. API Python nao disponivel no runtime.

## Diagnostico recomendado

1. Teste compilacao com `--mostrar-python`.
2. Rode `--test` para validar base do interpretador.
3. Confirme caminho absoluto do script `.la`.
4. No executavel, inclua `hidden-import` quando necessario.

---
**Navegacao**

- ⬅️ Anterior: [repl-comandos.md](repl-comandos.md)
- ➡️ Proximo: [limitacoes.md](limitacoes.md)
