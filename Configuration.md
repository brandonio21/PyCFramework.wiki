Configuring PyCFramework
========================

PyCFramework was built to be a general-purpose programming competition management system. Thus, PyCFramework is flexible to changes, which can be specified in its configuration files. There are two main configuration files: `languages.json` and `definitions.json`. This wiki page contains information for editing both.

Variables
---------
PyCFramework supports variable substitution in configuration files, allowing the user to tune PyCFramework to their needs. All variables can be viewed in `variables.json`. Variables should not be added or removed from `variables.json`. In order to reference a variable in another configuration file, use the curly brace syntax found in `variables.json`. For instance, in order to tell `languages.json` to compile a certain file without its extension, you would use _{fileNameWoExtension}_ in the compileArguments field.

Languages.json
--------------
This file is used to add, remove, or edit languages that the programming competition supports. By default, PyCFramework supports C++, Java, and Python3 - All of which are defined in the `languages.json` configuration file. In order to add a language, use the existing language definitions as a template. The following fields are available:

```
language: str          - The readable name of the language
compileExtension: str  - The extension of source code files that need to be compiled. 
                             This can be omitted if the language does not need to be compiled.
compileCommand: str    - The command executed to compile programs. This can be omitted if the language does not need
                             to be compiled.
compileArguments: list - A list of arguments taken by the compileCommand. Usually includes the path of the source
                             code file and compiler flags. This can be omitted if the language does not need to be
                             compiled.
runExtension: str      - The extension of source code files that can be run directly.
runCommand: str        - The command executed to run the program
runArguments: list     - A list of arguments taken by the runCommand. Sometimes includes the path of the executable 
                             or pointers to third-party libraries.
```

Packages.json
-------------
This configuration file contains information for the packaging of cases for your programming competition. This packaging can be used to import problems into programming competition platforms such as HackerRrank. By default, a HackerRank packaging configuration is provided. The packages configuration file is split into top-level "layouts" which contain "types" and "compression" settings. The default HackerRank "layout" may be used as a template for any other layout which you wish to develop. Note that the cases inside the cases list for a given type reference the naming schemes defined in Definitions.json. The following Variables are available in the type naming field:
```
{input_output} - A string indicating whether this file contains input or output. The string is literally "input" or "output"
{caseType}     - A string containing the case type. This is a direct relation to the field in Definitions.json
{number}       - The case number
```

Definitions.json
----------------
This configuration file contains all information related to the customization of the competition the user is managing. Most configuration options relate to naming or thresholds for PyCFramework. Entries should not be added or removed from `definitions.json`. A full explanation is omitted here, as field names are self-explanatory.