This page is intended to just be a dumping ground for interesting details and features of jsqsh that are probably pretty easy to miss unless you take the time to read all of the built-in help (which you should, I spent a lot of time writing it!)

**Table of Contents**

* [[Configuration variables|Tips-and-Tricks#configuration-variables]]
  * [[prompt|Tips-and-Tricks#prompt]]
  * [[timer|Tips-and-Tricks#timer]]

## Configuration variables

This section covers some of the more interesting configuration variables in jsqsh.

### prompt

The contents of the **$prompt** variable is used to construct the jsqsh prompt.  This variable may, itself, contain references to jsqsh variables and [Velocity](http://velocity.apache.org/engine/devel/user-guide.html) macros, which are expanded immediately prior to display.  For example, the default value for the jsqsh prompt is:

    #if($connected==true)[$server][$user] #end$lineno>

so what does this confusing mess do? 

* The `#if($connected==true)...#end` is a velocity macro. It checks the jsqsh **$connected** variable (see `\help connected` for details), and if the variable has a value of **true** then the contents up to the `#end` are left in place, otherwise they are removed.
* The **$server** will expand to the hostname that was used for the current connection and **$user** will refer to the username used for the connection (see `\help server` and `\help user`)
* The **$lineno** variable always expands to be the line number you are typing into in the current [[SQL Buffer|Users-Guide#editing]].

JSqsh has a number of additional variables that are useful to display in the prompt:

* **$database** - The current working database
* **$driver** - The driver you are connected with
* **$histid** - The id of the current SQL buffer you are editing (useful for history recall)
* **$jdbc_url** - The JDBC URL currently in use
* **$name** - The logical name used for the connection
* **$port** - The port on which the connection was established

When you are setting the prompt, do not forget to wrap the value in single quotes, otherwise jsqsh will expand the variables before executing the `\set` command, which isn't what you want:

    1> \set prompt='$histid:$lineno>'
    31:1> 

Also, you can set the value for the prompt in a persistent fashion by adding your set command to your [[$HOME/.jsqsh/sqshrc|Users-Guide#the-sqshrc-file]] file.


### timer

The **$timer** variable is used to control jsqsh's display of a running timer of the current query's execution.  The timer doesn't appear until the current query has been running for 5 seconds or longer:

    [db2inst1][gray] 1> select count(*) from really_large_table
    Elapsed time: 01:31:15


