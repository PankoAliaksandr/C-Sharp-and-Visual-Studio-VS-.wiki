## Getting the Latest Version (mornings)
Working as a team it's very important to have reliable and easy version control tool.
Some teams use git, but in VS there is build-in functionality for that purpose.

![VS Source Control](https://github.com/PankoAliaksandr/Knowledge-DataBase-Hard-Skills/blob/master/SourceControlInVS.png)

Before any commit you need to make sure that there are no conflicts. For this reason first of all you need to get the latest version:

![Get latest version](https://github.com/PankoAliaksandr/Knowledge-DataBase-Hard-Skills/blob/master/GetLatestVersion.png)

Now you need to check if any conflicts exist. For this reason you need Team Explorer window:

![Team Explorer](https://github.com/PankoAliaksandr/Knowledge-DataBase-Hard-Skills/blob/master/TeamExplorer.png)

You need to compare with latest version to make sure there are no conflicts. When everyting is ok, just press check-in!

![Check in](https://github.com/PankoAliaksandr/Knowledge-DataBase-Hard-Skills/blob/master/Check-inChanges.png)

## Include SQL files changes
The porblem with SQL is that the functions, for example, are updated on a server just by executing, however to update a file physically one need to:
1. Open a folder with the file (version control is synchronized with a folder set on a developer PC)
2. Open the .sql file in an editor
3. Modify
4. Execute to update the server
5. Save file to update the version control

Just in case: C:\Development_TFS\SQL\ThomsonReutersKnowledgeDirectImport SQLs\Database Objects


# Task List
A task list is a very useful feature in VS. To use it just use comments "todo" in a code and then you can easily find all the task via: **View -> Task List**

# Collapce All
To improve readability of a large piece of code collapce it: **Edit -> Outlining -> Toggle All outlining**

# Change Assembly version
When you realease a new version of a product it is important to mention this fact. This is done using an Assembly information. To update the version:
1. Right click on a project (not a solution) 
2. Properties
3. Assembly Information
4. Update Assembly version
Note: Assembly version should be changed only with a big new release. File version exists to track smaller development changes. With change of the assembly version all developers must update all the referenses, change of the file version does not require any update of referenses.

# Add somenew file to version management
1. Open source control explorer
2. Naviagate to the corresponding folder (where the file is stored)
3. With right click choose  add items to folder

![add new](https://github.com/PankoAliaksandr/C-Sharp-and-Visual-Studio-VS-/blob/master/add_file_to_VM.png)



