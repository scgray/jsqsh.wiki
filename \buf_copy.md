# \buf-copy

Copies the contents of one SQL buffer into another

## Synopsis

`\buf-copy src-buf [dst-buf]`
              
## Description

The `\buf-copy` command is utilized to copy the contents of one
SQL buffer into another SQL buffer, replacing the contents of
the receiving buffer.
              
History buffers may be referenced using the special reference
notation `!..`, where each dot indicates how far back in
history (`!.` is the current buffer `!..` the previous, and
so on).  Or with the special reference notation `!N` where 
**N** refers to the **N**th historical buffer.
              
For example:
              
    \buf-copy !5 !.
                
copies the SQL you ran 5 queries ago, to the current buffer.
           
## Options

### src-buf

Indicates the buffer that you are copying from.
              
### dst-buf

Indicates the buffer you are copying to. If not provided 
this default to `!.`.

## See also

[[buffers]]
