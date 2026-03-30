# Como Testar Localmente

## 1) Testes internos

```powershell
python liz_aether.py --test
```

ou

```powershell
.\dist\LizAether.exe --test
```

## 2) Smoke test de REPL

1. Abra o REPL.
2. Rode:

```text
mostrar("ok")
```

3. Teste comando de arquivo:

```text
run C:\caminho\script.la
```

## 3) Teste de compilacao de um .la sem executar

```powershell
python -c "from pathlib import Path; from liz_aether import LizAetherCompiler; LizAetherCompiler().compile_to_python(Path('pingpong.la').read_text(encoding='utf-8')); print('ok')"
```

## 4) Teste de build do EXE

Use o comando do guia `guias/05-gerar-exe.md`.

---
**Navegacao**

- ⬅️ Anterior: [06-pingpong.md](../exemplos/06-pingpong.md)
- ➡️ Proximo: [troubleshooting.md](troubleshooting.md)
