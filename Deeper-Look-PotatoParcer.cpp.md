_PotatoParcer.cpp_ is a predicative parser, a recursive-decent parser that does not require backtracking. The POTATO parser uses such logic to parse source programs. The syntax analysis requires the POTATO parser to use _GetNextToken()_ to scan the source file token-by-token, from left-to-right. 

> The non-terminal that the POTATO parse is designed to recognize is the POTATO **goal symbol** <POTATOProgram> which is the **root* of every POTATO **parse tree.** Every other terminal and non-terminal subsequently recognized by the parser derives, either directly or indirectly, from the POTATO goal symbol.

To facilitate correct parsing decisions, most parsing functions make one or more references to _GetNextToken()_ to scan the next token because it is convenient to be able to "look ahead"

### Parsing Functions
The violate-on-pain-of-death rule for designing recursive-decent parser logic is:
> 
On exit, every parsing function must always ensure tokens[0] (the “next token”) contains the first token to be considered by the next call to a parsing function.


