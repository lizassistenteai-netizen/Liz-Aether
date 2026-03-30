# 02 - Primeiro Programa

Este guia cria e executa seu primeiro arquivo `.la`.

## Passo 1 - Criar arquivo

Crie `hello.la` com:

```liz
fn principal():
    mostrar("Ola, Liz-Aether!")

principal()
```

## Passo 2 - Executar pelo REPL

Com o `LizAether.exe` aberto:

```text
run C:\caminho\hello.la
```

Tambem funciona com:

```text
executar C:\caminho\hello.la
rodar C:\caminho\hello.la
C:\caminho\hello.la
```

## Passo 3 - Executar direto por CLI

```powershell
.\dist\LizAether.exe C:\caminho\hello.la
```

## Passo 4 - Ver Python gerado

Com Python:

```powershell
python liz_aether.py --run C:\caminho\hello.la --mostrar-python
```

## Dica

Use caminhos absolutos no Windows para evitar erro de arquivo nao encontrado.

---
**Navegacao**

- ⬅️ Anterior: [01-instalacao.md](01-instalacao.md)
- ➡️ Proximo: [03-repl.md](03-repl.md)
