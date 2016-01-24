Running PyCFramework
====================
PyCFramework is utilized through its interface, `runner.py`. All functionality for PyCFramework is split into different modules, which can be activated using the module's keyword. Currently, three modules exist: _package_, _test_, and _writers_. 


Package Module
--------------
A module to package programming competition cases in order to upload them to programming competition platforms, such as
HackerRank.

#### Interfacing ####
Interfaced via `./runner.py package <paths>`

##### Positional Arguments #####
A list of directories to save the packaged files into

##### Optional Arguments #####
`--config` - The location of the configuration file to use (Default: conf/packages.json)  
`--layout` - If more than one layout is specified in the configuration file, the name of the layout which is to be used.


Test Module
-----------
A module used to test writers' solutions against the correct cases.

##### Interfacing #####
Interfaced via `./runner.py test <writerNames>`

##### Positional Arguments #####
A list of writers whose solutions will be tested

##### Optional Arguments #####
`--showpass` - Shows cases that pass in the test output. Without this, only shows failing cases.  
[Global Flags](#Global-Flags) - Used to filter which solutions to test

Writers Module
--------------
A module used to manage solution writers

##### Interfacing #####
Interfaced via `./runner.py writers <subcommand>`

##### Positional Arguments #####
A subcommand and then arguments that will be relayed to that subcommand. Subcommands are as follows:  
`add`  - Used to create a writer. Takes either a list of writer firstnames as positionals or a single positional writer name and [Global Flags](#Global-Flags) for other information.  
`assign` - Used to reassign problems to all writers. Overwrites all previous assignments
`delete` - Deletes the writer provided via positionals without confirmation.  
`edit` - Used to change details about a writer. Takes the writer as a positional and the new details using [Global Flags](#Global-Flags). Overwrites all existing data.  
`import` - Imports writers from CSV files whose paths are provided via positional arguments. Formatting for CSV file follows: 
```
<writerFirstName>,<writerFullName>,<writerEmail>,"<language1>,<language2>"
```  
`list` - Used to list writers and their details. Takes a list of writers as positionals.  
`todo` - Used to show what solutions a writer has yet to write. Takes a list of writers as positionals.  


(Global-Flags)
--------------
These flags are global for all modules and are integrated within most modules to enhance their functionality. They are mostly useful for filtering operations.   
`--email` - Filter operation by list of emails  
`--language` - Filter operation by list of programming languages  
`--name` - Filter operation by list of full names  
`--problems` - Filter operation by list of problem numbers  
`--writer` - Filter operation by list of writer names (first names)  
`--verbose` - Provide verbose output

