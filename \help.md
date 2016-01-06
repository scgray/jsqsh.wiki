## Synopsis

`\help [[topics|vars|commands] | item]`

## Description

Displays help for a jsqsh command. If no arguments are provided,
`\help` provides a list of available categories of help: topics, vars
(variables), or commands. Running \help with one of those category
names lists a set of help items available within the category.
  
## Options

Option    | Description
----------|----------------------------------------------------------------
topics    | Displays a list of overall topics about jsqsh
vars      | Displays a list of variables that control jsqsh's behavior
commands  | Displays a list of commands supported by jsqsh
*item*    | The name of a specific help item (command, variable, or topic)
  
## Command line option

All jsqsh commands take a special command line option of `--help` or `-h`
which will cause help to be displayed on the available command line
options available for the command.