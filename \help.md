# \help

Displays help for a jsqsh command

## Synopsis

`\help [--raw] [[topics|vars|commands] | item]`

## Description

Displays help for a jsqsh command. If no arguments are provided,
`\help` provides a list of available categories of help: topics, vars
(variables), or commands. Running \help with one of those category
names lists a set of help items available within the category.
  
## Options

### --raw (-r)

Jsqsh documentation is stored internally in a simple markup format
called "markdown".  The --raw flag causes the raw markdown to be
displayed.

### topics

Displays a list of general help topics about jsqsh

### vars

Displays a list of all variables that control jsqsh's behavior

### commands

Displays a list of all jsqsh commands

### *item*

Given the name of a topic, variable, or command displays detailed 
help for it.
  
## Command line option

All jsqsh commands take a special command line option of `--help` or `-h`
which will cause help to be displayed on the available command line
options available for the command.

## See also

[[arguments]]
