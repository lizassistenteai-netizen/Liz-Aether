# 01 - Sintaxe Basica

A Liz-Aether traduz codigo `.la` para Python e executa em runtime.

## Regras gerais

- Blocos usam `:` e indentacao por espacos.
- Comentario de linha: `//`
- Comentario de bloco: `/* ... */`
- Strings: aspas simples ou duplas.
- Numeros: inteiro e decimal.

## Exemplo basico

```liz
// comentario
fn principal():
    nome = "Liz"
    mostrar(f"Ola, {nome}")

principal()
```

## Delimitadores reconhecidos

- `(` `)`
- `[` `]`
- `{` `}`
- `:` `,` `.` `;`

## Observacao de compatibilidade

A camada de parser da Liz-Aether e orientada a traducao. A validacao sintatica final ocorre quando o Python compila o codigo traduzido.

---
**Navegacao**

- ⬅️ Anterior: [05-gerar-exe.md](../guias/05-gerar-exe.md)
- ➡️ Proximo: [02-tipos.md](02-tipos.md)
