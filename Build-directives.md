The build tool recognizes special instructions encoded as comments that allow the source files to provide additional information to, or to influence, the build process.

These provide a great deal of customization of the build process, such as: conditional inclusion/exclusion of files or source code fragments, code generation, and much more. 

They also allow the build process to be influenced by Grunt task options and command-line options.

The syntax for build-directives is:

```js
/*! restricted_javascript_code */
```
Take care to properly escape `*/` character sequences by typing `\*\/`, otherwise the block comment will end at those locations, causing build errors.

The javascript inside the special comment block `/*! */` is executed in an isolated scope, where some specific javascript functions are available. All variables or functions defined in the block are discarded after execution.

The exposed API contains the following functions:

function  | parameters | description
----------|------------|------------
`define`  | var, value | Assigns a value to a build variable.
`unset`   | var        | Clears the value of a build variable.
`isset`   | var        | Checks if a build variable has been defined.
`require` | path1,...  | Forces inclusion of the specified scripts or stylesheets.
`exclude` | path1,...  | Excludes the current file or the specified glob patterns from the build.
`begin`   |            | Marks the beginning of a conditional block of source code.
`end`     |            | Marks the end of a conditional block of source code.
`emit`    | sourceCode | Emits dynamically generated javascript source code.

Of course, you can use logical constructs in your directives (`if`, `else`, etc.).

### Defining build variables externally

You may define build variables via the command line or via task options.

TODO: explain more. This is being written. Please come back later.