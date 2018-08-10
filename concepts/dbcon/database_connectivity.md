---
AUTHOR: Toby Zines
CHANGED: '20050906;18342456'
CHANGEDBY: Toby Zines
CREATED: '20050906;9170000'
GENERATOR: 'OpenOffice.org 1.1.4 (Win32)'
title: How to set up database connectivity using plsqleditor 0
---

How to set up database connectivity using plsqleditor 0.3.15

\

1.  [First, let us assume you have a new project called DemoProject.\
    It would look something like the following:]

\

![](concepts/dbcon/database_connectivity_html_3d66decc.png)

\

\

2.  [Set up the properties for the project.\
    The database connectivity for the project is now in the project
    properties.\
    The schema mapping is here too.\
    You are able to set the default database connectivity in the project
    preferences, however, in this demo I will show you the project
    specific way of doing this.\
    So, first select the properties, as the diagram below
    indicates]

![](concepts/dbcon/database_connectivity_html_41f306d9.png)

\

3.  Next, select the Database Properties.

![](concepts/dbcon/database_connectivity_html_3c03580c.png)

You must choose to set Use Local DB Settings to checked to get this.

The only important setting here is the URL.

The Number of ResultSet rows per fetch, Auto Commit connections on
close, Initial Connections and Max Connections also affect the schema
connections, but you can leave these as default.

The Dba parameters are for auto completing from the database.

Ensure that your URL is correct.

\

4.  Next, select the Schema Mapping

![](concepts/dbcon/database_connectivity_html_m4e66de3c.png)

[You can delete the unknown schema for your new file (the schema will by
default be the name of the directory in which your file is located. If
no smart name can be detected, "unknown" will be the selected
name.]

We will create a new schema, because the package name has not been named
the default way.

If you name the file (your blah.pkb) in the format
schemaname\_packagename.pkb, then the schema will be detected as the
first part of the file name (prior to the underscore). Otherwise you
will have to do it manually. This demo does it manually.

\

5.  [Now, add the schema by pressing the Add Schema Details
    button:]

![](concepts/dbcon/database_connectivity_html_m2dc6b98f.png)

\

This will cause the following dialog to pop up:

![](concepts/dbcon/database_connectivity_html_36fcb274.png)

\

6.  [Now you must populate the schema details (as populated above).\
    Important fields:]

    1.  The schema name MUST be a valid schema. For this demo, I have
        selected system, which is valid in every (or almost every?)
        oracle database.

    2.  The Schema Location is the directories (identified relative to
        the project base) in which your package files are located. This
        particular schema currently only has files (one file
        specifically) in ONE directory -- the directory called
        schemaname.

    3.  The password MUST be the correct password for the schema. My
        system password is sys. Imaginative aren't I?

This will cause the schema mapping page to look like this:

![](concepts/dbcon/database_connectivity_html_195e8e11.png)

\

7.  Now add the package by pressing the Add Package Button as below:

![](concepts/dbcon/database_connectivity_html_m6b63d32b.png)

\

This will result in the following dialog box:

![](concepts/dbcon/database_connectivity_html_57635ee7.png)

\

8.  [Now populate the package details (as populated above)\
    Important fields:]

    2.  Location -- this is IMPORTANT. It MUST be the name of the file.
        In our case blah.pkb.

Now your Schema Mapping properties will look like this:

![](concepts/dbcon/database_connectivity_html_5d9306d.png)

\

In the bigger context, these details relate in the following way:

![](concepts/dbcon/database_connectivity_html_m31e0cce1.png)

\

9.  Now press OK on the Properties, and you are back in the main
    workspace.

10. You MUST close the blah.pkb file and reopen it. Annoying but
    required.

11. When you open it, it should be in the "system" schema. You can check
    this by pressing the debug button (seen below).

\

![](concepts/dbcon/database_connectivity_html_3bf6a3d1.png)

\

As you can see, the file blah.pkb is now in the system schema.

\

12. Now to execute the query/update. There are three techniques:

    1.  [Using the key press; place the cursor on the "SELECT \* FROM
        tab" line and press Ctrl-Alt-e. This should get the following
        result:]

![](concepts/dbcon/database_connectivity_html_3faf48e7.png)

\

2.  If this doesn't work, it is because your key presses don't work. You
    can always use the toolbar button:

![](concepts/dbcon/database_connectivity_html_6baa36f3.png)

\

Hopefully this will work if the key press doesn't.

3.  If this fails, you could try the right click method:

![](concepts/dbcon/database_connectivity_html_3f80bcb2.png)

\

Good luck, and happy db executing...
