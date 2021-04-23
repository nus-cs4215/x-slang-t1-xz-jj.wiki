Welcome to the SICPy (x-slang) wiki!

This wiki serves as the source for the language specifications of SICPy as well as the reference for developers who are interested in extending SICPy Academy.

For more info about SICPy, please refer [here](https://github.com/nus-cs4215/x-slang-t1-xz-jj/wiki/About).

You can now access SICPy [here](http://174.138.16.102:8000)!

## Overview

SICPy is a series of sublanguages of Python, adapted from the Source programming language used in the textbook Structure and Interpretation of Computer Programs, JavaScript Adaptation (SICP JS). This project comprises of two components, `x-slang` and `x-frontend` which makes up the SICPy Academy. The SICPy Playground comes with linting functionalities for better coding experiences.

### SICPy

SICPy consists of five sublanguages of Python, i.e., from SICPy §0-§4.

The following pages define the scope of each respective chapters as well as links to their specifications in BNF:
- [SICPy §0](https://github.com/nus-cs4215/x-slang-t1-xz-jj/wiki/SICPy_0)
- [SICPy §1](https://github.com/nus-cs4215/x-slang-t1-xz-jj/wiki/SICPy_1)
- [SICPy §2](https://github.com/nus-cs4215/x-slang-t1-xz-jj/wiki/SICPy_2)
- [SICPy §3](https://github.com/nus-cs4215/x-slang-t1-xz-jj/wiki/SICPy_3)
- [SICPy §4](https://github.com/nus-cs4215/x-slang-t1-xz-jj/wiki/SICPy_4)

### Execution Flow
The following diagram illustrates the execution flow of the SICPy Playground.

![execution flow](https://raw.githubusercontent.com/nus-cs4215/x-slang-t1-xz-jj/master/docs/images/Execution_Flow.jpg)

First, upon receipt of the the user's code input from `x-frontend`, the `call_variant` function would handover the input to `x-slang`'s `runInContext` along with context related info (i.e., variant of sublanguage used).

A pipeline of processes will then take place to process the provided SICPy program from the user, starting with the *syntax validation* process through ANTLR4. Subsequently, the *abstract syntax tree* in the form of Zephyr Abstract Syntax Description Language (ASDL) would be generated using Python's AST module. Using the generated AST, the *syntax analysis* process would take place, and only permitted syntaxes as defined in the respective sublanguage variants would pass. Depending on the variant/ sublanguage, *specific predeclared names/ modules* would be *injected* to the execution environment right before handing over the user's SICPy program for execution in Pyodide.js.

The result of the execution will then be returned to the `call_variant` function at `x-frontend` and the output is then displayed. 

More detailed information can be found in their respective pages:
- [x-frontend](https://github.com/nus-cs4215/x-frontend-t1-xz-jj/wiki)
- x-slang
    - [Syntax Validation](https://github.com/nus-cs4215/x-slang-t1-xz-jj/wiki/ANTLR4)
    - [AST Generation](https://github.com/nus-cs4215/x-slang-t1-xz-jj/wiki/PythonAST)
    - [Syntax Analysis/ Restriction](https://github.com/nus-cs4215/x-slang-t1-xz-jj/wiki/Syntax_Analysis)
    - [Injecting Predeclared Names](https://github.com/nus-cs4215/x-slang-t1-xz-jj/wiki/Injecting_Modules)
    - [Pyodide.js](https://github.com/nus-cs4215/x-slang-t1-xz-jj/wiki/Pyodide)

## Getting Started

To get started, check out the [Quick Development Guide](https://github.com/nus-cs4215/x-slang-t1-xz-jj/wiki/Quick-Development-Guide).

### Further Enhancements 

SICPy Academy is a work-in-progress.
For TODOs/ issues related to SICPy (x-slang), checkout [TODOs.md](https://github.com/nus-cs4215/x-slang-t1-xz-jj/wiki/TODOs).


## Slides
The slides used for the presentation on April 7, 2021 can be found [here](https://github.com/nus-cs4215/x-slang-t1-xz-jj/blob/master/docs/XZ_JJ_Project_Presentation.pdf).