# Modulos .la e Import Hook

Liz-Aether registra `LizAetherModuleFinder` em `sys.meta_path`.

## Como funciona

Ao importar um modulo:

1. Finder busca `<nome>.la` no `sys.path`.
2. Se nao achar, busca `<nome>/__init__.la`.
3. Loader le o arquivo `.la`.
4. Interpretador compila e executa no namespace do modulo.

## Beneficios

- Permite dividir projeto em multiplos arquivos `.la`.
- Reaproveita mecanismo padrao de import do Python.

## Observacao

No executavel, imports de bibliotecas Python dinamicas podem exigir `hidden-import` no build.

---
**Navegacao**

- ⬅️ Anterior: [runtime.md](runtime.md)
- ➡️ Proximo: [README.md](../exemplos/README.md)
