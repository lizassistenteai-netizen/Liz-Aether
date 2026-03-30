# CLI Oficial

O interpretador suporta modo REPL e execucao direta de arquivo.

## Sintaxe

```text
LizAether.exe [arquivo.la]
LizAether.exe --run arquivo.la
LizAether.exe --demo
LizAether.exe --test
LizAether.exe --mostrar-python --run arquivo.la
```

## Argumentos

- `arquivo` (posicional): arquivo `.la` para execucao.
- `--run`: equivalente ao posicional.
- `--demo`: roda exemplo embutido.
- `--test`: roda suite de validacao interna.
- `--mostrar-python`: imprime codigo Python gerado antes da execucao.

## Codigos de saida

- `0`: sucesso
- `1`: erro de execucao/compilacao/arquivo

## Exemplos

```powershell
.\dist\LizAether.exe C:\projetos\app.la
```

```powershell
.\dist\LizAether.exe --test
```

---
**Navegacao**

- ⬅️ Anterior: [mapa-palavras-chave.md](mapa-palavras-chave.md)
- ➡️ Proximo: [repl-comandos.md](repl-comandos.md)
