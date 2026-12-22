# C Lexical Analyzer

A simple lexical analyzer (tokenizer) written in C. It reads a C source file one character at a time, skips spaces and comments, and prints every token with its type. At the end it prints a symbol table of the variables used.

## What it does

- Reads the file `input.c` character by character
- Skips whitespace, `//` comments, `/* */` comments and `#include` lines
- Classifies each token as one of:
  - Keyword (`int`, `if`, `return`, ...)
  - Identifier (names like `a`, `avg`, `main`)
  - Operator (`+`, `=`, `>=`, `&&`, `++`, ...)
  - Literal (`10`, `2.0`, `'A'`, `"text"`)
  - Delimiter (`;`, `,`, `( )`, `{ }`, `[ ]`)
- Prints a symbol table with each variable and its data type

## How to run

1. Keep `lexical_analyzer_commented.c` and `input.c` in the same folder.
2. Compile:

```
gcc lexical_analyzer_commented.c -o lexer
```

3. Run:

```
./lexer
```

(On Windows, run `lexer.exe`.)

## Sample output

```
TOKEN                TYPE
-----------------------------------
int                  Keyword
main                 Identifier
(                    Delimiter
)                    Delimiter
{                    Delimiter
int                  Keyword
a                    Identifier
=                    Operator
10                   Literal
...

SYMBOL TABLE
-----------------------------------
VARIABLE             DATA TYPE
a                    int
b                    int
avg                  float
grade                char
```

## How it works

- `getToken` reads characters and joins them into one token at a time
- `ungetc` puts back a character that belongs to the next token
- Small functions (`isKeyword`, `isIdentifier`, `isOperator`, `isLiteral`, `isDelimiter`) decide the type of each token
- A `struct` array stores the symbol table, and each name is stored only once

## What I learned

- File handling in C (`fopen`, `fgetc`, `ungetc`, `fclose`)
- Working with strings and character arrays
- Using structures to store data
- How the first step of a compiler works

## Author

NETHRA VINOTH , IT student at PSG Tech, Coimbatore.
