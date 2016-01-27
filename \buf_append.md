# \buf-append

Appends the contents of one SQL buffer into another

## Synopsis

`\buf-append src-buf [dst-buf]`
                  
## Description

The `\buf-append` command is utilized to append the contents of one
SQL buffer into another SQL buffer.
                  
History buffers may be referenced using the special reference
notation `!..`, where each dot indicates how far back in
history (`!.` is the current buffer `!..` the previous, and
so on).  Or with the special reference notation `!N` where 
**N** refers to the **N**th historical buffer.
                  
For example:
                  
    \buf-append !5 !.
                    
appends the SQL you ran 5 queries ago to the current buffer.
               
## Options

### src-buf

Indicates the buffer that you are copying from.
                  
### dst-buf

Indicates the buffer you are append to. If not provided this default 
to `!.`.

## See also

[[buffers]]
