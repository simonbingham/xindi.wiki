## What do I do if my datasource and Xindi project directory have different names?

By default Xindi will assume your datasource and project directory have the same name. For example, if you installed Xindi to [http://localhost/foobar/] (http://localhost/foobar/) Xindi will assume your datasource is named "foobar". To override this open the Application.cfc file and find the line that reads:

`this.datasource = ListLast( this.applicationroot, "\/" );`

Change this to:

`this.datasource = "your-datasource-name";`

***

If your question is not answered above please [create a new issue](https://github.com/simonbingham/xindi/issues).
