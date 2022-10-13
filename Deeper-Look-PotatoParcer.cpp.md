_PotatoParcer.cpp_ is a predicative parser, a recursive-decent parser that does not require backtracking. The POTATO parser uses such logic to parse source programs. The syntax analysis requires the POTATO parser to use _GetNextToken()_ to scan the source file token-by-token, from left-to-right. 

> The non-terminal that the POTATO parse is designed to recognize is the POTATO **goal symbol** <POTATOProgram> which is the **root* of every POTATO **parse tree.** Every other terminal and non-terminal subsequently recognized by the parser derives, either directly or indirectly, from the POTATO goal symbol.

To facilitate correct parsing decisions, most parsing functions make one or more references to _GetNextToken()_ to scan the next token because it is convenient to be able to "look ahead"

### Parsing Functions
The violate-on-pain-of-death rule for designing recursive-decent parser logic is:

* On exit, every parsing function must always ensure tokens[0] (the “next token”) contains the first token to be considered by the next call to a parsing function.

As an example of “obedience” to the preceding rule, consider the POTATO parsing function ParsePRINTStatement() that “recognizes” the POTATO 
***SIMPLIFIED*** PRINT statement syntax repeated below for your convenience

`
<print statement>      	::= outpotato (( <string> | <expression> | \n | \t )) { , {( <string> | <expression> | \n | \t )) }* .
`

The POTATO grammar rule for _<print statement>_ requires at the end of every print statement a period '.' token. This is true for almost **every** POTATO executable statement.

### ProcessCompilerError()
`// Use "panic mode" error recovery technique: report error message and terminate compilation! `
changes the PotatoParcer.cpp flow-of-control. It guarantees our program will never fall into a loop and easy to use. However, this technique may lead to a semantic error or runtime error in further stages.

When a syntax error is diagnosed during parsing of a POTATO program, the error is reported, then the parser always terminates. The 
recursive descent parsing algorithm that _PotatoParser.cpp_ uses can’t just “discard” the tokens remaining in the flawed statement and then resume the parse with first token in the next statement because????

### TOKENTABLERECORD
The 12 in the definition of the _description[]_ array field in the following _const_-ant _TOKENTABLERECORD struct_-ure is the 
upper-bound of the length of the strings used to initialize each _description[]_ array.

NOTE: When we implement the "_END-OF-PROGRAM-MODULE_", 12 will change to 21.

`
struct TOKENTABLERECORD
{
   TOKENTYPE type;
   char description[12+1];
   bool isReservedWord;
};`
