### LISTER Class
The LISTER class outputs page-formatted information to the list file as a "log" of the translation process of a specific source file. The list file is named with the name of its source file and an extension _.list_.

Each page is identified at the top of the page with the source file name and a sequential page number. Source code lines (with sequential line numbers) are echoed automatically to the list file. Other useful information may also be output to the list file.

### READER Class
POTATO source files, like all **free-form** programming language source files, are composed of one or more source lines contained in a text file. SPC, TAB, and LF are the only whitespace that the READER class recognizes outside of string literals.

A POTATO source file **_must_** be named using an extension _.p_. Every source line is terminated with an actual **end-of-line** character. The source file is terminated with _EOPC_, the **end-of-program pseudo-character**. The READER class provides one-character-at-a-time, top-to-bottom, left-to-right traversal of the characters contained in the source file.

The characters returned include pseudo-characters to indicate both end-of-lines (EOLC) and end-of-program (EOPC) characters. The READER class also provides multiple-character **look-ahead** (when required) to aid the **scanning** and **lexical analysis** functions.
