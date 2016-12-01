## Variable

   `style` - Controls the output display style.
   
## Description

   The `${style}` variable can be set to switch how jsqsh displays its results
   to the user.  This variable is a little different from most jsqsh variables,
   please read the NOTES section, below carefully.

## SQL styles

   The following styles may be set for a SQL (JDBC) session established
   using `\connect`, or may be set when no session has been started.
   
   * `csv`  
     Displays the output as a set of comma separated values suitable for 
     loading into, say, Excel. For example:

        1> select DB_ID, OWNER, TBL_NAME from TBLS LIMIT 3
        2> go -m csv
        DB_ID,OWNER,TBL_NAME
        1,gray,struct_simple1
        1,gray,struct_nested3
        81,gray,dist_inventory_fact

     The results displayed attempts to conform to:

     http://www.creativyst.com/Doc/Articles/CSV/CSV01.htm  

     Here are some things you should be aware of, though:
        
     * Unless headers are suppressed with the `${headers}` variable or
       via the `--no-headers` (`-H`) option to `\go`, the first row in the
       file will contain the column headers.
     * A NULL value is represented by a completely empty field.
     * A zero-length string is represented by "" in order to differentiate 
       it from NULL.
     * A field will be quoted with double-quotes if the value contains:
       * A double quote (which will be escaped with as "").
       * Leading or trailing white space
       * A comma
       * A newline

   * `discard`  
      This causes all rows to be retrieved from the query but to
      be discarded (i.e. not displayed). This is primarily useful only
      for timing queries that return rows where you want to discount 
      (most of) the overhead involved in formatting and displaying the
      final rows (this overhead can be quite high for some display formats!).

   * `graphical`  
      Displays the results in a graphical window (GUI). This will
      only work on environments where the graphical interface is 
      available to the JVM. 
        
      Note: the variable `${window_size}` can be used to control the size
      of the window that is opened to display results.
   
   * `graph`   
     A synonym for `graphical`.     
   
   * `isql`  
     This formats its output in a fashion similar to that of Sybase's (or 
     Microsoft SQL Server's) `isql` program.  For example:

        1> select DB_ID, OWNER, TBL_NAME from TBLS LIMIT 3
        2> go -m isql
         DB_ID
            OWNER
            TBL_NAME
         ----------------------
            -----------------------------------------------
            -----------------------------------------------
                              1
            gray
            struct_simple1
                              1
            gray
            struct_nested3
                             81
            gray
            dist_inventory_fact

   * `json`
     Displays results as an array of JSON records (http://json.org). For
     example:

        1> select DB_ID, OWNER, TBL_NAME from TBLS LIMIT 3
        2> go -m json
        [
           {
              "DB_ID": 1,
              "OWNER": "gray",
              "TBL_NAME": "struct_simple1"
           },
           {
              "DB_ID": 1,
              "OWNER": "gray",
              "TBL_NAME": "struct_nested3"
           },
           {
              "DB_ID": 81,
              "OWNER": "gray",
              "TBL_NAME": "dist_inventory_fact"
           }
        ]
   
   * `perfect`  
     This is the default display style and is very similar to how tools like 
     the mySQL client display their output. The output is contained in a 
     text-based grid, like so:
              
        +----------+----------+
        | COLUMN 1 | COLUMN 2 |
        +----------+----------+
        |     1234 | hello    |
        +----------+----------+
              
     The `perfect` display style is so called because it holds rows 
     in memory prior to display, then analyzes the maximum amount of
     data to be displayed in each column and attempts to adjust the
     display accordingly so that as much data as possible fits cleanly
     on the display. To avoid consuming too much memory, the variable 
     `${perfect_sample_rows}` is used to determine how many rows are 
     sampled before the display  process begins--after which point 
     no more rows are held in memory and results are streamed to the
     display as they arrive. For example:
        
        \set perfect_sample_rows=20
            
     indicates that the first 20 rows of the results will be held in
     memory for analysis before display begins. Setting this variable
     to a value less than one will cause all rows to be sampled.
   
   * `pretty`  
     This is visually identical to `perfect` except that it does not
     attempt to perform a perfect fit on the data before display and,
     thus, does not need to hold the results in memory during display.
     Use this style when you need to work with very large result sets.

   * `simple`
     The `simple` style is a simpler form of `pretty`. With it, the
     outer borders are dropped providing a simpler, tighter output
     like so:

        COLUMN 1 | COLUMN 2
        ---------+---------
            1234 | hello

   * `tight`
     The `tight` style is the same as `simple` except that it follows
     the same logic as `perfect` to try to "perfect" the space
     consumed on the final output.  Just like perfect, it consumes
     memory buffering sample rows (dictated by [[perfect_sample_rows]])
     in its attempt to maximize screen real estate.

   * `vertical`  
     The vert (or vertical) style rotates the output, so that every 
     line is represented by a column name followed by a column value. This 
     is nice for looking at particularly wide output.  For example:

        1> select DB_ID, OWNER, TBL_NAME from TBLS LIMIT 3
        2> go -m vertical
        DB_ID:    1
        OWNER:    gray
        TBL_NAME: struct_simple1

        DB_ID:    1
        OWNER:    gray
        TBL_NAME: struct_nested3

        DB_ID:    81
        OWNER:    gray
        TBL_NAME: dist_inventory_fact
   
   * `vert`  
     A synonym for `vertical`.
   
   * `tree`  
     Displays the results in a graphical window (GUI).  Just like graphical 
     except it  displays the resuts in a tree syle format. 

     Note: the variable `${window_size}` can be used to control the size
     of the window that is opened to display results.
        
## Notes

   This variable is a little odd in that it has slightly different
   behavior in different contexts:
   
   * If no session/connection is established, then the style name provided
     must be a valid SQL display style.
   * If a session is established, then the style name must be a valid
     display style for that type of session.
   
This means that you cannot use `${style}` to set the display style of a non-
   SQL session type before the session is started, and when the session ends
   the value of `${style}` will revert to the current SQL display style.

## See also

   [[maxrows]], [[maxlen]], [[perfect_sample_rows]]
