# 03 - REPL Interativo

O REPL e o modo interativo da linguagem.

## Prompt

Formato atual:

```text
!comandos> C:\pasta\atual>
```

## Comandos especiais

- `/ajuda`: mostra ajuda
- `/limpar`: limpa a tela
- `/sair` ou `/exit`: encerra o REPL

## Comandos de terminal suportados

- `cd <pasta>`: muda diretorio
- `cd` ou `pwd`: mostra diretorio atual
- `dir` ou `ls`: lista arquivos
- `run <arquivo.la>`: executa script `.la`
- `executar <arquivo.la>`
- `rodar <arquivo.la>`
- `<caminho\arquivo.la>` direto

## Execucao de shell

O REPL reconhece comandos comuns (`git`, `npm`, `echo`, etc.).

- Prefixo `!` tambem funciona para shell.
- Exemplo: `!echo teste`

## Comportamento de multiline

Se voce iniciar um bloco (exemplo: `se ...:`), o prompt muda para `... ` ate o bloco fechar.

## Erros no REPL

Erros sao exibidos com alias amigavel:

- `[ErroSintaxe]`
- `[ErroNome]`
- `[ErroTipo]`
- `[ErroValor]`
- `[ErroDivisaoZero]`

---
**Navegacao**

- ⬅️ Anterior: [02-primeiro-programa.md](02-primeiro-programa.md)
- ➡️ Proximo: [04-execucao-de-arquivos.md](04-execucao-de-arquivos.md)
