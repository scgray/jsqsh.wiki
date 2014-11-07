This page covers everything you need to get jsqsh connected to a database.  

The first time you start jsqsh you will be presented with the setup wizard screen.

If you want to re-enter this wizard later, you can do so either by lanching jsqsh with:

    $ jsqsh --setup

or at the jsqsh prompt by doing:

    1> \setup

## Driver setup

The world of JDBC drivers can be a bit difficult if you aren't used to them (well, and frankly, sometimes even if you are).  To assist with this jsqsh has a built-in database of JDBC drivers for a variety of different database vendors, and tries to make the configuration as easy as possible.

Before you can use a particular JDBC driver, you should enter the _Driver Management Wizard_ by choosing (D) on the setup wizard.  This will present you with a screen like:

If your driver is shown with an asterisk (*) next to it then the driver is available and you have nothing to do!  JSqsh locates JDBC drivers according to the following rules:

1. If you have the driver in the CLASSPATH environment variable
1. By looking in the directory `share/jsqsh` (if you are using jsqsh from a .tar.gz or .zip package) 
1. By looking in the directory `/usr/share/jsqsh`
1. By looking at the classpath that is associated with the JDBC driver (see [[Editing|#Editing]])

### Editing 



