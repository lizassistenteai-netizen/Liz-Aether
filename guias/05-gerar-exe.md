# 05 - Gerar e Atualizar o Executavel

Este guia gera o executavel oficial `LizAether.exe`.

## Build recomendado

Na raiz do projeto:

```powershell
python -m PyInstaller --onefile --clean --name LizAether --hidden-import turtle --hidden-import tkinter --hidden-import _tkinter liz_aether.py
```

## Resultado

Executavel final:

```text
dist\LizAether.exe
```

## Quando usar hidden-import de GUI

Use `--hidden-import turtle` e `--hidden-import tkinter` quando scripts `.la` usam interface grafica.

Sem isso, pode ocorrer erro de modulo nao encontrado no executavel.

## Atualizacao segura do mesmo EXE

1. Feche instancias abertas de `LizAether.exe`.
2. Rode o comando de build novamente.
3. Teste:

```powershell
.\dist\LizAether.exe --test
```

## Verificacao de execucao repetida

No REPL:

```text
run C:\...\script.la
run C:\...\script.la
```

Ambas devem funcionar sem precisar fechar o terminal.

---
**Navegacao**

- ⬅️ Anterior: [04-execucao-de-arquivos.md](04-execucao-de-arquivos.md)
- ➡️ Proximo: [01-sintaxe.md](../linguagem/01-sintaxe.md)
