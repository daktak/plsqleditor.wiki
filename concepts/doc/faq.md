---
title: 'Toby\''s PL/SQL Editor FAQ'
---

Toby\'s PL/SQL Editor FAQ.

If someone has asked a question that is likely to be asked again, you
should be able to find it repeated (in a more generic fashion) here.\
Happy hunting.

**Questions**
-------------

-   [What happens if the files I use don\'t have the schema name as
    prefix?](#0.1)
-   [**What happens if the files I use don\'t have the schema name as
    prefix?**](0.2%3EHow%20do%20I%20get%20the%20F3%20lookup%20functionality%20to%20work?%3C/a%3E%20%3C/li%3E%0A%3C/ul%3E%0A%3Cp/%3E%0A%3Ch2%3E%3Cb%3EAnswers%3C/b%3E%3C/h2%3E%0A%3Cul%3E%0A%20%20%20%20%3Cli%3E%3Ca%20name=)\
    You can manually select a schema (by creating a new schema in the
    Schema Mapping Preferences Page).\
    In this new schema, you need to add all the directories (which are
    specified relative to the Project, i.e specify the full path minus
    the path to the directory - so C:/dev/MyProject/files/plsql becomes
    files/plsql) that you wish to use for that schema into a comma
    separated list in the Location field of the schema.\
    Once you have done this, it should allow you to map the schema to
    the files in that directory. **NEW FEATURE!** As of 0.4.0 you can
    right click in the editor of the open file you wish to set to a new
    schema and select the \<Change Schema for Package\> item from the
    popup menu. This will allow you to specify the name of the package
    (which you can change to whatever package name you want, although it
    will be defaulted to the name it believes is correct) and the
    schema. This will update the schema mappings to allow code loading
    and schema DML to be executed.
-   [**How do I get the F3 lookup functionality to work?**]{#0.2}\
    When your schema mappings are not instantiated (the first time you
    use the editor, or the first time you add new source to your editor
    via an external mechanism - cvs, copying etc) the F3 lookup will not
    work because it does not know about the files to which the code you
    are looking at is referring. You can fix this by forcing the editor
    to load the files, following the instructions below:
    1.  Ensure that your Database Connectivity Settings are correct,
        either on a per Project or global Level.
    2.  For each schema, the schema name.
    3.  For one package in each schema, the package name.

    \
    This should allow the \"F3\" functionality to work by updating the
    schema mappings.
