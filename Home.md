Welcome to the SICPy (x-slang) wiki!

This wiki serves as the source for the language specifications of SICPy as well as the reference for developers who are interested in extending SICPy Academy.

To get started, check out the [Quick Development Guide](https://github.com/nus-cs4215/x-slang-t1-xz-jj/wiki/Quick-Development-Guide).

SICPy Academy is a work-in-progress.
For TODOs/ issues related to SICPy (x-slang), checkout [TODOs.md](https://github.com/nus-cs4215/x-frontend-t1-xz-jj/wiki/TODOs).

SICPy
===
> Source is a family of languages, designed for the textbook Structure and Interpretation of Computer Programs, JavaScript Adaptation (SICP JS). The languages are called Source §1, Source §2, Source §3 and Source §4, corresponding to the respective chapters 1, 2, 3 and 4 of the textbook. Each previous Source language is a sublanguage of the next, and all Source languages are sublanguages of JavaScript.

SICPy *is the python version of that*.

SICPy is fully integrated into Source Academy, as such students can **now** type in Python source code and have them evaluated  at once in the front end. At the same time, source help functions up to §2 (such as list and ) are also available in SICPy [ url to SICPy playground]. SICPy implements code auto-completion, and is compatible with Ace-editor syntax highlighting. 

Following the pedagogy in SICP JS, beginning with chapter §0 and up to §4, students are limited to a subset of Python syntaxes/ keywords. As the students work through the chapters, they are progressively introduced to newer computing concepts. SICPy does this restriction of syntaxes by first compiling the source code into an abstract syntax tree [link to generating python AST]. We then use our syntax analyser [link to source] to walk through the AST and filter out any restricted syntaxes (based on the chapter § the student is using). Shall the code pass the syntax analyser, it is passed to the pyodide [link to pyodide] interpreter to be executed. The results are returned and presented in the Source Academy front end. 

[img of execution flow]