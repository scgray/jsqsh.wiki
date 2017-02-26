Most jsqsh commands are preceded with a backslash (`\`), however
a number of commands come with built-in aliases for convenience 
(see the **Alias(s)** column).  Most jsqsh command take additional
command line arguments, for details on how command line arguments
work within jsqsh see [[options]].

Command | Alias(s) | Description
--------|----------|------------
[[\alias|alias]] |  | Creates an alias
[[\buf-append|buf_append]] |  | Appends the contents of one SQL buffer into another
[[\buf-copy|buf_copy]] |  | Copies the contents of one SQL buffer into another
[[\buf-edit|buf_edit]] | \edit, vi, emacs | Edits a SQL buffer
[[\buf-load|buf_load]] | :r | Loads an external file into a SQL buffer
[[\call|call]] |  | Call a prepared statement
[[\connect|connect]] |  | Establishes a connection to a database.
[[\create|create]] |  | Generates a CREATE TABLE using table definitions
[[\databases|databases]] | \dbs | Displays set of available databases (catalogs)
[[\describe|describe]] |  | Displays a description of a database object
[[\drivers|drivers]] |  | Lists available JDBC driver definitions
[[\echo|echo]] |  | Displays a line of text.
[[\end|end]] |  | Ends the current session
[[\eval|eval]] | :e | Read and execute an input file full of SQL
[[\go|go]] | go | Executes the contents of the current buffer
[[\help|help]] |  | Displays help for a jsqsh command
[[\history|history]] |  | Displays a history of SQL statements executed
[[\import|import]] |  | Imports command packages into jsqsh
[[\insert|insert]] |  | Generates INSERT statements from a query
[[\macro|macro]] |  | Creates a velocimacro from the current buffer
[[\prepare|prepare]] |  | Display prepared query metadata
[[\procs|procs]] |  | Displays stored procedures
[[\quit|quit]] | quit | Exits jsqsh
[[\read|read]] |  | Reads input from user into variables
[[\reset|reset]] |  | Clears the current SQL buffer of its contents.
[[\select|select]] |  | Generates a SELECT using table definitions
[[\session|session]] | \s | Displays set of sessions or switches to another session.
[[\set|set]] |  | Sets a variable or displays all variables.
[[\setup|setup]] |  | Simple guided setup for managing named connections
[[\show|show]] |  | Show various database metadata
[[\stack|stack]] |  | Display the stack trace of the most recently displayed error message
[[\tables|tables]] |  | Displays tables, views, synonyms, etc.
[[\tree|tree]] |  | Shows a tree view of all the tables
[[\unset|unset]] |  | Removes a jsqsh variable.
