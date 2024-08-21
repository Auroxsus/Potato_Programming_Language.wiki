## Overview of Updates and Design

### Adding New Features to POTATO

Each addition to the POTATO language involves:

1. **New Scanning Logic:** New tokens require updated scanning rules.
2. **New Parsing Logic:** New rules or changes to existing rules necessitate updates to the parsing logic.
3. **New Code Generation Logic:** Syntax changes always imply corresponding semantic adjustments.

This section outlines how semantic analysis and code generation are integrated into the POTATO language. Updates will be reflected here and in the Potato Language Reference Documentation.

---

### Detailed Examination of Files
#### PotatoCompiler.cpp
- Understand the purpose of `EmitBeginningCode()` and `EmitEndingCode()` in the context of POTATO compiler code generation.
- `ParsePROGRAMDefinition()` has been updated to include pre- and post-parsing code generation segments, with unchanged parsing segments reflecting the semantics.

#### Potato.h
- **LISTER Class:** Outputs formatted information to a list file as a log of the translation process. The list file is named with the source file name and has a _.list_ extension.
- **READER Class:** Handles one-character-at-a-time traversal of the source file and provides look-ahead functionality for scanning and lexical analysis.
- **Source File Requirements:** Must use _.p_ extension and end with an actual end-of-line character. Source files are terminated with the end-of-program pseudo-character _EOPC_.

#### Other Components
- **IDENTIFIERTABLE Class:** Handles case-neutral comparison and identifier management.

---

### Planned Changes

- **Run-Time Error Handling:** Considering a shift from top-down to bottom-up parsing for better error analysis. Exploring recursive descent or table-driven approaches.
- **Mixed-Mode Arithmetic Expressions**
- **Multi-Assignment Statement:** Similar to switch statements.
- **Type Handling:** Option to assign direct types or infer types like in Python.
- **Postfix Increment Handling:** Implement `ParsePostfix` for `x++` and `++x`.
- **Optional For-Loop Condition:** Make the loop condition optional.
- **Period Identifier:** Remove the need for a `PERIOD` at the end of for-loop incrementations.
- **Additional Features:** Explore other potential enhancements.

---

### Version History

#### Version 1 (Added: Oct 15th, 2022)
- Commented out inherited macros and added `_TRACECOMPILER_` macro definition: `#define TRACECOMPILER`.
- Implemented global code definitions for code generation.
- Updated `_main()` function:
  - Added `code.EmitBeginningCode(sourceFileName);`
  - Added `code.EmitEndingCode();`

#### Version 2 (Added: Nov 1st, 2022)
- Specified unnamed **literal constants** for **Integer**, **Boolean**, and **String**.
- Enabled computation using expression syntax with a set of **unary** and **binary** operators for Integer and Boolean data types.
- Defined the main program module.
- Added an **output**-statement for formatted console output of Integer and Boolean expressions.
- Included comments.

#### Version 3 (Added: Nov 4th, 2022)
- Added `#define TRACEIDENTIFIERTABLE` macro.
- Enabled naming program variables and modules with identifiers.
- Defined scalar variables for Integer and Boolean data types.
- Added an **input**-statement for console text input.

#### Version 4 (Added: Nov 28th, 2022)
- Added classic structured flow-of-control statements:
  - **If-statement**
  - Unbounded pretest- and/or posttest-loop-statement
- Introduced reserved words: `IF`, `ELIF`, `ELSE`, `DO`, `WHILE`.
- Added parsing functions: `ParseIFStatement()` and `ParseDOWHILEStatement()`.
- Made minor adjustments to `ParseStatement()`.

#### Version 5 (Added: Dec 1st, 2022)
- Added bounded-loop-statements.
- Introduced assertions.
- Added reserved words: `FOR`, `TO`, `BY`.
- Added punctuation symbols `{` and `}`.
- Added parsing functions: `ParseAssertion()` and `ParseFORStatement()`.
- Made minor changes to `ParseStatement()`.
