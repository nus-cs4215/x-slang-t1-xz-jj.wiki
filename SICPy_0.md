SICPy follows the grammar of Python, as such its syntaxes are similar. [link to python AST grammar]
We show below the syntaxes to chapter 0.


if-statement ::= if expression : 
                     statements ...
                  [else : 
                     statements...]
                 |if expression : 
                     statements ...
                  [elif expression : 
                      statement ... 
                   [elif expression :
                       statement ... ] ... 
                    [else :
                       statement ...]
                  ]
