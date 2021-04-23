# SICPy
> [Source](https://github.com/source-academy) is a family of languages, designed for the textbook Structure and Interpretation of Computer Programs, JavaScript Adaptation (SICP JS). The languages are called Source §1, Source §2, Source §3 and Source §4, corresponding to the respective chapters 1, 2, 3 and 4 of the textbook. Each previous Source language is a sublanguage of the next, and all Source languages are sublanguages of JavaScript.

SICPy *is the python version of that*.

SICPy is fully integrated into Source Academy, as such students can **now** type in Python source code and have them evaluated  at once in the front end. At the same time, part of the [source pre-declared functions](https://github.com/nus-cs4215/x-slang-t1-xz-jj/wiki/Injecting_Modules) up to source §2 (such as list, append, etc) are also available in [SICPy](). SICPy implements code auto-completion, and is compatible with React-Ace editor [syntax highlighting](https://github.com/nus-cs4215/x-frontend-t1-xz-jj/wiki/Quick-Development-Guide#linting). 

Following the pedagogy in SICP JS, beginning with chapter §0 and up to §4, students are limited to a subset of Python syntaxes/ keywords. As the students work through the chapters, they are progressively introduced to newer computing concepts. SICPy does this restriction of syntaxes by [first compiling the source code into an abstract syntax tree](https://github.com/nus-cs4215/x-slang-t1-xz-jj/wiki/PythonAST). We then use our [syntax analyser](https://github.com/nus-cs4215/x-slang-t1-xz-jj/wiki/Syntax_Analysis) to walk through the AST and filter out any restricted syntaxes (based on the chapter §x the student is using). Shall the code pass the syntax analyser, it is passed to the [pyodide](https://github.com/nus-cs4215/x-slang-t1-xz-jj/wiki/Pyodide) interpreter to be executed. The results are returned and presented in the Source Academy front end. 

# Quick Start Guides to SICPy Development
---
Visit the [To](https://github.com/nus-cs4215/x-slang-t1-xz-jj/wiki/TODOs)-[Dos](https://github.com/nus-cs4215/x-frontend-t1-xz-jj/wiki/TODOs) lists and [Quick](https://github.com/nus-cs4215/x-frontend-t1-xz-jj/wiki/Quick-Development-Guide) [Start](https://github.com/nus-cs4215/x-slang-t1-xz-jj/wiki/Quick-Development-Guide) guides to take a glimpse on how to kick start development of SICPy.

# About us
---
Khoo Xin Zhe is currently a PhD student in NUS pursuing SDN research. Ang Jun Jie is a masters student in NUS majoring in the CyberSecurity track. They met in CS4215 and became close friends very quickly. Both share the same enthusiasm in programming languages implementations, computer science and often talk about these subjects with the company of good food. 