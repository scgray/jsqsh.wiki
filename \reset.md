# \reset

Clears the current SQL buffer of its contents.

## Synopsis

`\reset`
              
## Description

Adds the current SQL command buffer to the list of historical
buffers (viewable with \history) and creates a fresh buffer.
           
## Options

None.

## Examples

    1> select count(*) 
    2> from t1, t2, t3
    3> \reset
    1>
