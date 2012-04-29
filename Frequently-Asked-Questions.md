## What do I do if my datasource has a different name to my Xindi project directory?

By default Xindi will use the name of your project directory as the datasource name. For example, if you installed Xindi to [ http://localhost/xindi/]( http://localhost/xindi/) Xindi will assume your datasource is called "xindi". To override this open the Application.cfc and find the line that reads:

`this.datasource = ListLast( this.applicationroot, "\/" );`

Change this to:

`this.datasource = "your-datasource-name";`