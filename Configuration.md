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
compileExtension: str  - The extension of source code files that need to be compiled. This can be omitted if the language does not need to be compiled.
compileCommand: str    - The command executed to compile programs
compileArguments: list - A list of arguments 