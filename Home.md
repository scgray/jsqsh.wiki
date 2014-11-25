# Welcome to the jsqsh wiki!

Please use the navigation menu on the right to find what you need -->

JSqsh (pronounced jay-skwish) is a Java re-implementation of a tool that I originally authored called sqsh (also hosted on SourceForge). The original sqsh was a Sybase-specific console based tool (i.e. non-graphical) that combined the ability to query the database with much of the functionality of a shell, such as piping the results of queries out to external programs (grep, more, etc.), expanding variables, redirecting output to files, command line editing, etc.

Jsqsh attempts to re-create the most frequently used features found in sqsh but, with the use of JDBC (Java's database driver architecture), allow it to be used against any database that provides a good JDBC driver. JSqsh attempts to shield the user from much knowledge of Java and JDBC as much as possible, so it should be suitable for the average user to use, but there are a couple of places in which some knowledge of the basics of JDBC are useful.

![Awesome Screenshot](https://cloud.githubusercontent.com/assets/1461324/4958665/1ba4fc86-66b1-11e4-95b5-9a53cd7f47c8.jpg)

# Version 2.1 Released!

Version 2.1 was a long time in the making and is now available! This version includes the following major changes (see the ChangeLog for a detailed list of changes):

* Interative setup wizards! Forget confusing commands to set up connections and drivers, now just run "**jsqsh --setup**" and be guided through the process!
* One binary to rule them all: there is now one binary build for all platforms
* Each JDBC driver may now have its own classpath
* Metadata commands like "**\show**" and "**\describe**" will now try to follow identifier normalization rules of the database platform (e.g. convert to upper case or lower case before looking information up) and allow for quoted identifiers like "My Table".
* History recall like now allows negative values like "!-2" will retrieve the statement executed two times ago.
* Exit value of jsqsh can be configured with -X (--exit-value) to specify what jsqsh should use to indicate the exit value, e.g. --exit-value=total indicates jsqsh should exit indicating the total number of commands that failed.
* New build system (now uses Maven)

## Bug Fixes 
* Improved the PL/SQL determination of whether or not ';' is a statement terminator.
* The visual timer is better about clearing itself before results are displayed
* JSqsh will try to recognize tabs that come from a cut and paste operation and avoid doing tab completion under those circumstances.
* Connection variables, such as $server, will expand correctly now. Previously these would only contain a value if the value was provided explicitly, but when the value was provided explicitly by the driver definition, the value would be null.
* Fixed inability to start jsqsh if a driver throws an error (java.lang.Error) while being loaded.
* Fixed handling of Hive DECIMAL type