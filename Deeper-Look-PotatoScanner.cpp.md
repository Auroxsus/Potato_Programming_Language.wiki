The algorithmic design of a scanner is determined, in large part, by the grammar of the language being recognized.

### GetNextToken()
**_GetNextToken()_ is the POTATO scanner.** Each call to _GetNextToken()_ first finds the next lexeme using a top-to-bottom, left-to-right, character-by-character “read” of the source file, then updates the array tokens[] with the next token’s attributes. 

> After each call to _GetNextToken()_, _tokens[0]_ contains the “next” token; _tokens[1]_ contains the token that occurs immediately after the “next” token; _tokens[2]_ contains the token that occurs immediately after _tokens[1]_; etcetera; and _tokens[LOOKAHEAD]_ contains the most-recently recognized token. 

The scanner is designed to “look ahead” **LOOKAHEAD** tokens. The token look-ahead capability mimics the _PotatoReader.cpp’s_ character look-ahead capability. 

On exit, _GetNextToken()_ must always ensure _nextCharacter[0]_ (the “next character”) contains the first character to be considered by the next call to _GetNextToken()_! While seemingly a waste of time, the building of the lexeme for terminal symbols that are “spelled” in only one way provides the instrumented output that is enabled by the macro TRACESCANNER.