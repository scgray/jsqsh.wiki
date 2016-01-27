# \go

Executes the contents of the current buffer

## Synopsis

`\go [-i table] [-h] [-f] [-m style] [-n repeat] [-t sec]`
              
## Description

Executes the SQL statement contained in the current buffer.  This command
is also provided by a built-in alias of `go`.
           
## Options

### --insert=*table* (-i *table*)

  Causes the results to be generated as INSERT statements for 
  the specified table name. This flag causes the value provided by 
  `-m` to be ignored.

### --display-style=*style* (-m *style*)

  Specifies a custom display style for showing the results of the 
  execution. The available styles may be found by running `\help style`. 
  Note that the set of valid display styles depends upon the type of 
  session that is currently established. For example, attempting to set 
  a SQL display style, such as `pretty` for a non-SQL session will cause 
  an error.

### --no-headers (-H)

  Toggles the display of column header information. This flag  effectively 
  flips the  value of ${[[header]]} for the duration of the query execution.

### --repeat=n (-n)

  Execute the SQL n times, reporting the total and average execution times. 
  When this flag is provided the variable ${iteration} will be available 
  during variable expansion and will reflect which iteration the query 
  is being executed in (starting from 0).

### --no-footers (-F)

  Toggles the display of result footer information (row count and timing 
  information). This flag effectively flips the  value of ${[[footer]]} for 
  the duration of the query execution.

### --timeout=*sec* (-t *sec*)

  Places a time restriction (in terms of seconds) on the query.  If the 
  underlying driver supports setting query timeouts, then the driver will 
  be asked to do the timeout processing. If the driver does not support such 
  a feature then jsqsh will automatically cancel the query when the timeout 
  period has been reached.

## See also

[[style]], [[header]], [[footer]], [[timer]]
