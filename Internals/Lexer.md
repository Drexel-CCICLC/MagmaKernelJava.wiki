# Lexer

## Goal

Takes in a string and outputs a list of relevant tokens.

## Example

`val x = 10;` as input to the lexer may produce

- DECLARE mutable = 'false'
- CONTENT value   = 'x'
- SYMBOL  value   = '='
- INTEGER value   = '10'
