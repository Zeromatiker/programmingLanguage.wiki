Modules are a bit like classes (or better packages?) in Java.

A module can have sub-modules.

By default a module is private and can only be accessed from sister- and child-modules in the same file. To access it from the next higher level (sisters of parent-module or from other files if it is a root module) it has to be declared as `public`.

Each file is either a module, a collection of modules or a script:
* If a file is a module, it has to contain exactly one public module names after the file.
* If a file is a collection of modules, it has to contain at least one public module, and no module is allowed to have the same name as the file.
* If a file is a script, public modules are not allowed. Scripts can't be imported.

To access modules from other files, use the `import` keyword.