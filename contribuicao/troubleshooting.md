# Troubleshooting

## Erro: arquivo .la nao encontrado

Mensagem:

```text
[ErroNome] Arquivo nao encontrado: ...
```

Resolucao:

1. Use caminho absoluto.
2. Confirme extensao `.la`.
3. Rode `dir` no REPL para confirmar arquivo.

## Erro: modulo nao encontrado (GUI)

Mensagem comum:

```text
[ModuleNotFoundError] No module named 'turtle'
```

Resolucao:

1. Rebuild do exe com hidden-import de `turtle`, `tkinter`, `_tkinter`.
2. Ver guia `guias/05-gerar-exe.md`.

## Erro ao sobrescrever LizAether.exe

Mensagem de acesso negado no build.

Resolucao:

1. Feche instancias abertas do `LizAether.exe`.
2. Rode build novamente.

## REPL executa apenas uma vez e trava

O comportamento atual no executavel usa subprocesso para cada `run`. Se ocorrer travamento:

1. Feche o REPL.
2. Abra o executavel novamente.
3. Atualize para ultimo build.

## GUI abre sem desenhar esperado

1. Confirme se teclas de inicio foram acionadas.
2. Verifique cores/contraste do script.
3. Teste com script minimo de turtle para validar ambiente grafico.

---
**Navegacao**

- ⬅️ Anterior: [testes.md](testes.md)
- ➡️ Proximo: [roadmap.md](roadmap.md)
