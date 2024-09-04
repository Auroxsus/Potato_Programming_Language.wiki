## Symbols
The various elements such as data types, variables, identifiers, and their declarations that play a role in the structure and semantics 
| Non-Terminal | Definition | Explanation | Symbol Example | Keyword Example |
|---|---|---|---|---|
| `<data_type>` | "spud", "tater", "chip", "sack" <data_type> | Represents data types | | `spud`, `tater`, `chip`, `sack spud`, `sack sack spud`|
| `<variable>` | Stored value | A named storage location that holds a value or data | | |
| `<identifier>` | | A name used to uniquely identify a user-defined item | | |
| `<variable_declaration>` | | Specifying the type and name of a variable, can also assign a value | | `spud intVal = 4`, `tater bin`, `tater bin = true`, `chip str`, `chip str = "this is a string"`, `sack spud arr[]`, `sack spud arr[4] = {0,1,2,3}` |
| `<size>` | Placeholder | Specifying the quantity or length of something | | |

```
<data_type>              ::= "spud"    // Integer
                           | "tater"   // Boolean
                           | "chipper" // String
                           | "sack" <data_type> // Array of a specific data type
<variable>               ::= <identifier>
<identifier>             ::= <letter> {<letter> | <digit> | "_"}*
<variable_declaration>   ::= <data_type> <variable> 
                           | <data_type> <variable> "=" <term>
                           | "sack" <data_type> <variable> "[" <size> "]"
<size>                   ::= <variable> | <digit>
```
---
## Literals
| Non-Terminal | Definition | Explanation | Symbol Example | Keyword Example |
|---|---|---|---|---|
| `<literal>` |  | A constant value directly specified in the code | | |
| `<integer_literal>` | | Represents integers |`spud x = 42`  | `spud x plant 42` |
| `<floating_point_literal>` | | Represents floating-point numbers | `spud y = 3.14` | `spud y plant 3.14` |
| `<boolean_literal>` | | Represents boolean values. | `tater flag = true` | `tater flag plant true`|
| `<string_literal>` | | Represents strings enclosed in quotes. |`chip greeting = "Hello, world!"` | `chip greeting plant "Hello, world!"`|
```
<literal>        ::= <integer_literal>
                   | <boolean_literal>
                   | <string_literal>
<integer_literal> ::= <digit> { <digit> }*
<floating_point_literal> ::= <digit> { <digit> }* "." <digit> { <digit> }*
<boolean_literal> ::= "true" | "false"
<string_literal> ::= "\"" { <character> }* "\""
```
---
## Expression
Any valid expression including arithmetic, logical, comparison, or assignment expressions.
| Non-Terminal | Definition | Explanation | Symbol Example | Keyword Example |
|---|---|---|---|---|
| `<arithmetic_expression>` |   | Performs mathematical operations on numbers.  |  |  |
| `<logical_expression>` |   | Evaluates boolean values and uses logical operators  |  |  |
| `<relational_expression>` |   | Compares two values and returns a boolean result based on relational operators   |  |  |
| `<term>` | | Represents a basic unit of an arithmetic expression, such as a number, variable, or more complex expression.|`5`, `x`, `(a+b)` | |
| `<primary>` | |Refers to the simplest, indivisible components of expressions. | `3`, `x`, `sqrt(16)`, `(3 + x)`| |
| `<factor>` | Extends the concept of primary by including the application of unary operators| |`3`, `x`, `sqrt(16)`, `(3 + x)`, ` - (3 + x)` | |
```
<expression>     ::= <arithmetic_expression> 
                   | <logical_expression>
                   | <relational_expression>
<term>           ::= <factor> { <arithmetic_operator> <factor> }*
<primary>        ::= <literal>
                   | <variable>
                   | "(" <expression> ")"
                   | <function_call>
<factor>         ::= <primary>
                   | <unary_operator> <factor>
<unary_operator> ::= "-" | "abs"
```
---
### Arithmetic Operations
| Non-Terminal | Definition | Explanation | Symbol Example | Keyword Example |
|---|---|---|---|---|
| `<addition_operator>` | "+" or "mash" | Represents addition | `x + 1` | `x mash 1` |
| `<subtraction_operator>` | "-" or "peel" | Represents subtraction | `x - 1` | `x peel 1` |
| `<multiplication_operator>` | "*" or "fry" | Represents multiplication | `x * 1` | `x fry 1` |
| `<division_operator>` | "/" or "slice" | Represents division | `x / 1` | `x slice 1` |

```
<arithmetic_expression>   ::= <term> { <arithmetic_operator> <term> }*
<arithmetic_operator>     ::= <addition_operator>
                            | <subtraction_operator>
                            | <multiplication_operator>
                            | <division_operator>
<addition_operator>       ::= "+" | "mash"
<subtraction_operator>    ::= "-" | "peel"
<multiplication_operator> ::= "*" | "fry"
<division_operator>       ::= "/" | "slice"
```
---
### Logical Operations
| Non-Terminal | Definition | Explanation | Symbol Syntax | Keyword Syntax |
|---|---|---|---|---|
| `<and_operator>` | "&&" or "prep" | Evaluates to true if both A and B are true. If either A or B is false, the result is false. | `x == 10 && y == 20` |`x planted 10 prep y planted 20` |
| `<or_operator>`  | "\\" or "mix" |  Evaluates to true if either A or B is true. If both are false, the result is false | `x == 10 \\ x == 20` | `x planted 10 mix x planted 20` |
| `<not_operator>` | "!" or "raw" | Inverts the boolean value| `!x` | `raw x` |
```
<logical_expression> ::= <relational_expression> { <logical_operator> <relational_expression> }**
<logical_operator>   ::= <and_operator>
                       | <or_operator>
                       | <not_operator>
<and_operator>       ::= "&&" | "prep"
<or_operator>        ::= "\\" | "mix"
<not_operator>       ::= "!"  | "raw"
```
* No separate operators for NAND or NOR
* Not compatible with bitwise XOR operator
---
### Assignment Operations

| Non-Terminal | Definition | Explanation | Symbol Example | Keyword Example |
|---|---|---|---|---|
| `<assignment_expression>` |   | Assigns a value to a variable. Simple assignments or assignments combined with arithmetic operations. |  |  |
| `<assignment_operator>` | "=" or "plant" | Assigns a value to a variable | `x = 1` | `x plant 1` |
| `<addition_assignment_operator>` | "+=" or "mashed" | Addition and assignment | `x += 1` | `x mashed 1` |
| `<subtraction_assignment_operator>` | "-=" or "peel" | Subtraction and assignment | `x -= 1` | `x peeled 1` |
| `<multiplication_assignment_operator>` | "*-" or "fried" | Multiplication and assignment | `x * 1` | `x fried 1` |
| `<division_assignment_operator>` | "/=" or "sliced" | Division and assignment | `x /= 1` | `x sliced 1` |

```
<assignment_expression>              ::= <variable> <assignment_operator> { <variable> | <digit> }
<assignment_operator>                ::= "=" | "plant"
                                       | <addition-assignment-operator>
                                       | <subtraction-assignment-operator>
                                       | <multiplication-assignment-operator>
                                       | <division-assignment-operator>
<addition_assignment_operator>       ::= "+=" | "mashed"
<subtraction_assignment_operator>    ::= "-=" | "peeled"
<multiplication_assignment_operator> ::= "*=" | "fried"
<division_assignment_operator>       ::= "/=" | "sliced"
```
---
### Relational Operations
| Non-Terminal | Definition | Explanation | Symbol Syntax | Keyword Syntax |
|---|---|---|---|---|
| `<equal_to_operator>` | "==" or "spudMatch" | Checks if A is equal to B. | `x == 10` | `x spudMatch 10` |
| `<not_equal_to_operator>` | "!=" or "mashApart" | Checks if A is not equal to B. | `x != y` | `x mashApart y` |
| `<less_than_operator>` | "<" or "smallerSpud" | Checks if A is less than B. | `x < 10` | `x smallerSpud 10` |
| `<greater_than_operator>` | ">" or "biggerSpud" | Checks if A is greater than B. | `x > 10` | `x biggerSpud 10` |
| `<less_than_or_equal_to_operator>` | "<=" or "notBiggerSpud" | Checks if A less than or equal to B. | `x <= 10` | `x notBiggerSpud 10` |
| `<greater_than_or_equal_to_operator>` | ">=" or "notSmallerSpud" | Checks if A greater than or equal to B. | `x >= 10` |  `x notSmallerSpud 10` |
```
<relational_expression>            ::= <primary> <relational_operator> <primary>
<relational_operator>                ::= <equal_to_operator>
                                       | <not_equal_to_operator>
                                       | <less_than_operator>
                                       | <greater_than_operator>
                                       | <less_than_or_equal_to_operator>
                                       | <greater_than_or_equal_to_operator>
<equal_to_operator>                  ::= "==" | "spudMatch"
<not_equal_to_operator>              ::= "!=" | "mashApart"
<less_than_operator>                 ::= "<"  | "smallerSpud"
<greater_than_operator>              ::= ">"  | "biggerSpud"
<less_than_or_equal_to_operator>     ::= "<=" | "notBiggerSpud"
<greater_than_or_equal_to_operator>  ::= ">=" | "notSmallerSpud"
```

## Control Flow Statements
### Conditional Statements
| Non-Terminal | Definition | Explanation | Symbol Syntax | Keyword Syntax |
|---|---|---|---|---|
| `<if_statement>` | "bake" |Executes <statement> if <expression> evaluates to true. | | [Code Sample](#if-statement)|
| `if_elif_statement>` | "bake" "else bake"| Executes the first <statement> if the first <expression> is true; otherwise, checks subsequent elif conditions. | | [Code Sample](#if-statement)|
| `<if_else_statement>`| "bake" "else"| Executes <statement> if <expression> is true; otherwise, executes the else block. | | [Code Sample](#if-statement)|
```
<if_statement>      ::= "bake (" <condition> ")" 
                           "{" { <statement> }* "}"
                      { "else bake (" <condition> ")" 
                           "{" { <statement> }* "}" } *
                      { "else
                           "{" { <statement> }* "}" }
                     | <condition> ? {<expression> | <function_call>} : {<expression> | <function_call>}
<condition>         ::= <relational_expression>
```

#### If Statement
```
bake (x == 10) {
      bite " X is worth 10 potatoes "
}
```
```
bake (x == 10) {
      bite " X is worth 10 potatoes "
} else bake (x == 20) {
      bite " You have doubled our potatoes worth! "
}
```
```
bake (x == 10) {
      bite " X is worth 10 potatoes "
} else bake (x == 20) {
      bite " You have doubled our potatoes worth! "
} else {
      bite " You know what a potato is, right? "
}
```
 
### Looping Statements
| Non-Terminal | Definition | Explanation | Symbol Syntax | Keyword Syntax |
|---|---|---|---|---|
| `<bounded_loop>` | "season" | Executes <statement> repeatedly while <condition> is true, initializing and incrementing as specified. | | [Code Sample](#bounded-loop)|
| `<unbounded_loop>`| "fryAsLongAs" | Repeatedly executes <statement> until <condition> becomes true. | | [Code Sample](#unbonded-loop)|
| `<do_while_loop>` | "do" "fryAsLongAs" | Executes <statement> at least once, then repeats while <expression> is true. | | [Code Sample](#do-while-loop)|

```
<bounded_loop>      ::= "season (" [ <data_type> ] <assignment_expression> ";" <condition> ";" <assignment_expression> ")"
                           "{" { <statement> }* "}"
<unbounded_loop>    ::= "fryAsLongAs (" <condition> ")" 
                           "{" { <statement> }* "}"
<do_while_loop>     ::= "do" 
                           "{" { <statement> }* "}"
                        "fryAsLongAs (" <condition> ")" 
```
#### Bounded Loop
```
season ( spud x = 10 ; x >= 0 ; x = x - 1) {
      bite " Potato #" x
}
```

#### Unbounded Loop
```
spud x = 10
fryAsLongAs ( x >= 0) {

      bite " Potato #" x
}
```

#### Do While Loop
```Code Sample```

### Jump Statements
| Non-Terminal | Definition | Explanation | Symbol Syntax | Keyword Syntax |
|---|---|---|---|---|
|`<return-statement` |"serve" or ":<="| Exits a function and optionally returns a value to the calling code | `:<=` | `serve`, `serve false` |
```
<return-statement> ::= ":<=" [ <expression> ] | "serve" [ <expression> ]
```

```

## Input/Output Statements
* Unearth (User Input)
  * `unearth potato`
* Bite (Print Output)
  *`bite("Hello, world!")`
```
chip potato plant "world!"
bite("Hello, %s", ^potato)
```

1. **Program Structure:**
     ```plaintext
     potato
        { <statement> }*
     cookedpotato
     ```

2. **Data Definitions:**
     ```plaintext
     <variable definition> | <constant definitions>
     ```

3. **Procedure Definition:**
     ```plaintext
     roast <identifier> [ ( <formalParameter> { , <formalParameter> }* ) ]
        { <dataDefinitions> }*
        { <statement> }*
     cookedpotato
     ```

4. **Formal Parameter:**
     ```plaintext
     [ (( IN | OUT | IO | REF )) ] <datatype> <identifier>
     ```

5. **Statements:**
     ```plaintext
     { <assertion> }*
     ( 
        <print statement>
      | <input statement>
      | <assignment statement>
      | <if statement>
      | <fryUntil statement>
      | <season statement>
      | <call statement>
      | <return statement>
     )
     { <assertion> }*
     ```

6. **Assertions:**
     ```plaintext
     { <expression> }
     ```

7. **Print Statement:**
     ```plaintext
     serve (( <chipper> | <expression> | \n | \t )) .
     { , {( <chipper> | <expression> | \n | \t )) }* 
     ```

8. **Input Statement:**
     ```plaintext
     pluck <chipper> <variable> .
     ```

9. **Assignment Statement:**
     ```plaintext
     <variable> { , <variable> }* = <expression> .
     ```

10. **If Statement:**
      ```plaintext
      bake ( <expression> ) 
         { <statement> }*
      { elif ( <expression> ) 
         { <statement> }* }
      [ else
         { <statement> }* ]
      cookedpotato
      ```

11. **FryUntil Statement:**
      ```plaintext
      fryUntil ( <expression> )
         { <statement> }*
      cookedpotato
      ```

12. **Season Statement:**
      ```plaintext
      season (<assignment statement> <expression> <assignment statement> )
         { <statement> }* 
      cookedpotato
      ```

13. **Call Statement:**
      ```plaintext
      call <identifier> [ ( (( <expression> | <variable> )) 
                           { , (( <expression> | <variable> )) }* ) ] .
      ```

14. **Return Statement:**
      ```plaintext
      return .
      ```

15. **Expression Syntax:**
    - **Expression:** 
      ```plaintext
      <conjunction> { (( OR | NOR | XOR )) <conjunction> } .
      ```
    - **Conjunction:** 
      ```plaintext
      <negation> { (( AND | NAND )) <negation> }* .
      ```
    - **Negation:** 
      ```plaintext
      [ NOT ] <comparison>
      ```
    - **Comparison:** 
      ```plaintext
      <comparator> [ (( < | <= | == | > | >= | (( <> | != )) )) <comparator> ]
      ```
    - **Comparator:** 
      ```plaintext
      <term> { (( mash | peel )) <term> }*
      ```
    - **Term:** 
      ```plaintext
      <factor> { (( fry | slice )) <factor> }*
      ```
    - **Factor:** 
      ```plaintext
      [ (( ABS | + | - )) ] <secondary>
      ```
    - **Secondary:** 
      ```plaintext
      <prefix> [ (( ^ | ** )) <prefix> ]
      ```
    - **Prefix:** 
      ```plaintext
      <primary> | (( ++ | -- )) <variable>
      ```
    - **Primary:** 
      ```plaintext
      <literal> <variable> ( <expression> )
      ```

16. **Variable and Identifier:**
    - **Variable:** 
      ```plaintext
      <identifier>
      ```
    - **Identifier:** 
      ```plaintext
      <letter> { (( <letter> | <digit> | _ )) }*
      ```

17. **Literal:**
      ```plaintext
      <spud> | <tater> | <chipper>
      ```
    - **Integer (Spud):** 
      ```plaintext
      <digit> { <digit> }*
      ```
    - **Boolean (Tater):** 
      ```plaintext
      true | false
      ```
    - **String (Chipper):** 
      ```plaintext
      "{ <ASCIICharacter> }*" 
      ```

18. **Comment Syntax:**
    - **Single-line Comment:** 
      ```plaintext
      // spud note:
      ```
    - **Multi-line Comment:** 
      ```plaintext
      /* tater note:
         this is a longer comment */
      ```

19. **Version-Specific Syntax:**
    - **POTATO Version 4:**
      - **Do2 While Statement:**
        ```plaintext
        do2
           { <statement> }*
        while ( <expression> )
        ```
      - **While Statement:**
        ```plaintext
        bake ( <expression> )
           { <statement> }*
        cookedpotato
        ```
    - **POTATO Version 5:**
      - **For2 Statement:**
        ```plaintext
        for2 <expression> to <expression> [ by <expression> ]
           { <statement> }* 
        cookedpotato
        ```
      - **Choose Statement:**
        ```plaintext
        choose [ (( ONE | ALL )) ]
           { when <expression> : { <statement> }* }*
           [ else { <statement> }* ]
        cookedpotato
        ```

20. **Main Program:**
    - **Main Program Definition:**
      ```plaintext
      mainCrisp() {
          { <statement> }*
      }
      ```


| Non-Terminal             | Definition                                                                                             | Explanation                                                   |
|--------------------------|--------------------------------------------------------------------------------------------------------|---------------------------------------------------------------|
| `<translation-unit>`      | `{ <external-declaration> }*`                                                                          | A sequence of one or more external declarations.              |
| `<external-declaration>`  | `<function-definition> \| <declaration>`                                                              | Either a function definition or a declaration.                |
| `<function-definition>`   | `{ <declaration-specifier> }* <declarator> { <declaration> }* <compound-statement>`                   | Defines a function with a return type, parameters, and body.  |
| `<declaration-specifier>` | `<storage-class-specifier> \| <type-specifier> \| <type-qualifier>`                                   | Specifies storage class, type, or type qualifiers.            |
| `<storage-class-specifier>` | `auto \| register \| static \| extern \| typedef`                                                   | Defines the storage class of a variable (e.g., static, extern).|
| `<type-specifier>`        | `void \| char \| short \| int \| long \| float \| double \| signed \| unsigned \| <struct-or-union-specifier> \| <enum-specifier> \| <typedef-name>` | Specifies the data type of a variable.                        |
| `<struct-or-union-specifier>` | `<struct-or-union> <identifier> { {<struct-declaration>}+ } \| <struct-or-union> { {<struct-declaration>}+ } \| <struct-or-union> <identifier>` | Defines a struct or union with its members.                   |
| `<struct-or-union>`       | `struct \| union`                                                                                     | Specifies whether it’s a struct or a union.                   |



| Non-Terminal | Definition | Explanation | Symbol Syntax | Keyword Syntax |
|---|---|---|---|---|
| | | | | |