# \set

Sets a variable or displays all variables.

## Synopsis

`\set [[-x] [-l] name=value]`
              
## Description

Sets a variable or displays all variables.
           
## Options

If no arguments are provided to `\set`, then the value of all variables is displayed.
              
### --export (-x)

Will cause the variable to be exported to the environment of any processes that are 
spawned by jsqsh during its execution.

### --local (-l)

Sets the value of the variable local to the current session only. No other sessions will 
see it and it will mask similarly named variables in other session.

## See also

[[\echo]]
