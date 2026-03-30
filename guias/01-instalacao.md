# 01 - Instalacao e Ambiente

Este guia prepara o ambiente para usar a linguagem Liz-Aether.

## Requisitos (usuario final)

- Windows 10/11
- PowerShell

## Importante

Se voce vai distribuir e usar apenas o executavel pronto (`LizAether.exe`), nao precisa instalar Python na maquina do usuario final.

Python e necessario apenas para desenvolvimento/manutencao do interpretador.

## Estrutura atual do projeto

- Interpretador fonte: `liz_aether.py`
- Executavel principal: `dist/LizAether.exe`
- Exemplos `.la`: raiz do projeto e pasta `exemplos/`

## Opcao A - Uso direto com executavel

1. Abra `dist/LizAether.exe`.
2. Aguarde o banner do REPL.
3. Digite `/ajuda` para listar comandos.

## Opcao B - Uso com Python (somente desenvolvimento)

### Requisitos de desenvolvimento

- Python 3.8+ (recomendado 3.13 no projeto atual)

1. Abra PowerShell na raiz do projeto.
2. Execute:

```powershell
python liz_aether.py
```

Se `python` nao estiver no PATH, use o caminho absoluto do Python instalado.

## Verificacao rapida

No REPL, execute:

```text
mostrar("Liz-Aether ok")
```

Saida esperada:

```text
Liz-Aether ok
```

## Validacao automatica

Para executar os testes internos do interpretador:

```powershell
python liz_aether.py --test
```

No executavel:

```powershell
.\dist\LizAether.exe --test
```
