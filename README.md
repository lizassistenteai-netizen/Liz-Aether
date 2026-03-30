# Liz-Aether Language - Documentacao Completa

Este pacote de documentacao foi escrito para ser publicado no GitHub e usado como manual oficial do projeto Liz-Aether.

## O que voce vai encontrar

- Guia passo a passo para instalar, rodar e distribuir o interpretador.
- Referencia completa da linguagem (.la) baseada na implementacao atual de `liz_aether.py`.
- Documentacao da arquitetura interna (lexer, parser, gerador, runtime, import hook).
- Troubleshooting dos erros mais comuns.
- Exemplos prontos para copiar, executar e adaptar.

## Como usar esta documentacao

1. Comece por [SUMARIO.md](SUMARIO.md).
2. Siga os arquivos da pasta `guias/` na ordem numerada.
3. Use `linguagem/` e `referencia/` para consulta rapida.
4. Leia `arquitetura/` se for contribuir no codigo do interpretador.

## Escopo desta versao

- Distribuicao principal para usuario final: `dist/LizAether.exe`
- Linguagem alvo: arquivos `.la`
- REPL interativo com comandos de terminal e execucao de scripts `.la`
- Usuario final com `.exe` pronto: nao precisa instalar nada alem do proprio executavel

## Mapa rapido

- Inicio rapido: [guias/01-instalacao.md](guias/01-instalacao.md)
- Primeiro script: [guias/02-primeiro-programa.md](guias/02-primeiro-programa.md)
- REPL e comandos: [guias/03-repl.md](guias/03-repl.md)
- Execucao de arquivos `.la`: [guias/04-execucao-de-arquivos.md](guias/04-execucao-de-arquivos.md)
- Build de executavel: [guias/05-gerar-exe.md](guias/05-gerar-exe.md)
- Referencia de palavras-chave: [referencia/mapa-palavras-chave.md](referencia/mapa-palavras-chave.md)

## Observacao importante

Esta documentacao descreve o comportamento atual do codigo no repositorio. Sempre que o interpretador mudar, atualize os arquivos desta pasta para manter consistencia.

---
**Navegacao**

- ⬅️ Anterior: inicio
- ➡️ Proximo: [SUMARIO.md](SUMARIO.md)
