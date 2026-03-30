# 04 - Execucao de Arquivos .la

Este guia explica todas as formas de rodar scripts `.la`.

## Via REPL

Com `LizAether.exe` aberto:

```text
run C:\Users\panhard\Documents\LIZ-AETHER\pingpong.la
```

Outras formas equivalentes:

```text
executar C:\...\arquivo.la
rodar C:\...\arquivo.la
C:\...\arquivo.la
```

## Via linha de comando (sem REPL)

```powershell
.\dist\LizAether.exe C:\...\arquivo.la
```

ou

```powershell
.\dist\LizAether.exe --run C:\...\arquivo.la
```

## Execucao repetida no mesmo terminal

No executavel `LizAether.exe`, cada `run arquivo.la` roda em processo isolado.

Isso evita residuos de estado entre execucoes, especialmente em apps com GUI (`turtle`/`tkinter`).

## Diagnostico de erro comum

Mensagem:

```text
[ErroNome] Arquivo nao encontrado: ...
```

Checklist:

1. Caminho esta correto e absoluto.
2. Extensao e `.la`.
3. Arquivo existe no disco (`dir caminho`).

---
**Navegacao**

- ⬅️ Anterior: [03-repl.md](03-repl.md)
- ➡️ Proximo: [05-gerar-exe.md](05-gerar-exe.md)
