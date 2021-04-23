Syntax Analyser
===

Each chapter of SICPy opens up new computing concepts for students to learn. Of course, this also means that there is a need to restrict some functionalities the students can access to in each chapter. SICPy accomplish this by analysing the Python AST that was generated from the students' source code. 

The codes responsible for analysing the AST can be found [here](https://github.com/nus-cs4215/x-slang-t1-xz-jj/blob/a81740af8b0286b5aebacfc78b50b6a684e52bb4/src/parser/parser_python.ts#L160). 

'''typescript
function evaluate(component: JSON, context:object):any{
    return  is_Module(component)?Module_(component, context):
            is_Interactive(component)?Interactive_(component, context):
            is_Expression(component)?Expression_(component, context):
            is_Interactive(component)?Interactive_(component, context):
            is_Expression(component)?Expression_(component, context):
            is_FunctionType(component)?FunctionType_(component, context):
            is_FunctionDef(component)?FunctionDef_(component, context):
            is_AsyncFunctionDef(component)?AsyncFunctionDef_(component, context):
            is_ClassDef(component)?ClassDef_(component, context):
            is_Return(component)?Return_(component, context):
            is_Delete(component)?Delete_(component, context):
            is_Assign(component)?Assign_(component, context):
            is_AugAssign(component)?AugAssign_(component, context):
            is_AnnAssign(component)?AnnAssign_(component, context):
'''