## Pyodide.js - The Python Backend
To execute SICPy programs, we rely on a well-established Python environment that runs on the browser - [Pyodide.js](https://pyodide.org/en/latest/usage/quickstart.html#). The WebAssembly-based Pyodide.js provides a rich set of built in packages available as well as the support for installing third party wheels from PyPI.

### T-Diagram

The following T-Diagram shows how SICPy programs are executed.

<img src="https://raw.githubusercontent.com/nus-cs4215/x-slang-t1-xz-jj/master/docs/images/t-diagram.jpg" width="250" height="300" />

### Usage
In SICPy Academy, code related to the usage of Pyodide.js can be found in `x-frontend/public/index.html` and `x-slang/src/index.ts`.

#### Getting Pyodide.js via CDN

The simplest way to get Pyodide.js is from CDN sources.

The following lines are added into `x-frontend/public/index.html`, which will then be accessed by `x-slang` through dynamic binding.

```html
<script type="text/javascript">
    // set the Pyodide files URL (packages.json, pyodide.asm.data etc)
    window.languagePluginUrl = 'https://cdn.jsdelivr.net/pyodide/v0.17.0a2/full/';
</script>
<script src="https://cdn.jsdelivr.net/pyodide/v0.17.0a2/full/pyodide.js"></script>
```

#### Accessing Pyodide.js

In `x-slang/src/index.ts`, since Pyodide.js is a dynamic script loaded by `x-frontend` from the CDN, to dynamically bind it in `x-slang`, the following is implemented in `x-slang/src/index.ts`.

```js
// link to frontend external lib
declare const pyodide: any
declare const languagePluginLoader: any

// use this to replace print
languagePluginLoader.then(() => {
  // Pyodide is now ready to use...
  initPyodide();    // some helper function defined to init modules
  console.log("Pyodide.js is loaded!");
})
```

> See later sections for `initPyodide()`.

#### Running Python/ SICPy Code

Executing code with Pyodide is straightforward via a call to `runPython`.
The names in the environment are bind to the current browser context (i.e., current tab).

Example:
```python
pyodide.runPython(`
  import sys
  sys.version
`);
```

More details can be found at Pyodide.js's official [page](https://pyodide.org/en/latest/usage/quickstart.html).

#### Redirecting Output to Browser Console (IMPORTANT!)

By default, Pyodide.js standard output returns `undefined` after executing `pyodide.runPython`. This prevents one to display the print outs from standard output.

Therefore, the standard output has to be "manually retrieved".
The following boiler plate code is necessary to wrap the user code in order to display standard output on SICPy Academy's Playground.

```python
import sys
import io
sys.stdout = io.StringIO()

# insert user code here!

sys.stdout.getvalue()
```

> More details can be found in `runInContext` of `x-slang/src/index.ts`.

#### Installing External Packages from PyPi (IMPORTANT!)
For the [AST Generation](https://github.com/nus-cs4215/x-slang-t1-xz-jj/wiki/PythonAST) process, we rely on Python's (Pyodide.js) built in `ast` module to generate the abstract syntax tree.

Then, we convert the output from Python's `ast` module into JSON before handing over to the [Syntax Analysis and Restriction](https://github.com/nus-cs4215/x-slang-t1-xz-jj/wiki/Syntax_Analysis) module. However, that requires an external package, `ast2json` which is not built into Pyodide.js.

Thus, during the initialization stage, we load `ast2json` from an external server.
As follows:

```js
async function initPyodide() {
  await pyodide.loadPackage('micropip');
  await pyodide.runPythonAsync(`
    import micropip
    await micropip.install('https://files.pythonhosted.org/packages/bd/36/e169b23043c43ee73b7604932c66cf9afd804a75b7fc2c32509a7ab23e3b/ast2json-0.2.1-py2.py3-none-any.whl')
    from ast2json import ast2json
  `);
}
```
The (async) helper function `initPyodide()` uses the built in `micropip` package to download the `ast2json` from the PyPI servers. Once downloaded, the package `ast2json` is promptly loaded into the environment.

> More details can be found in `x-slang/src/index.ts`.

