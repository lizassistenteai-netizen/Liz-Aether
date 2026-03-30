# Lexer

`class Lexer` faz analise lexica de codigo `.la`.

## Responsabilidades

- Remover comentarios de bloco `/* ... */`.
- Identificar indentacao/dedentacao.
- Tokenizar strings, numeros, identificadores, keywords, operadores e delimitadores.
- Inserir tokens `NEWLINE`, `INDENT`, `DEDENT`, `EOF`.

## Tokens relevantes

- `KEYWORD`
- `IDENTIFIER`
- `STRING`
- `NUMBER`
- `OPERATOR`
- `DELIMITER`

## Operadores suportados

Inclui atribuicao composta, comparacao, shift e potencia:

`**=`, `//=`, `>>=`, `<<=`, `==`, `!=`, `>=`, `<=`, `+=`, `-=`, `*=`, `/=`, `%=` ...

## Pontos de atencao

- Comentario `//` usa heuristica para evitar conflito com operador `//`.
- Indentacao inconsistente gera `LexerError`.

---
**Navegacao**

- ⬅️ Anterior: [visao-geral.md](visao-geral.md)
- ➡️ Proximo: [parser-gerador.md](parser-gerador.md)
