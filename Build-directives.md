The build tool recognizes special instructions encoded as comments.  
These allow the source files to provide additional information or to influence the build process.

The syntax for build-directives is:

```js
/*! restricted_javascript_code */
```

The javascript inside the special comment block `/*! */` is executed in an isolated scope, where some specific javascript functions are available. All variables or functions defined in the block are discarded after execution.

The exposed API contains the following functions:

function  | parameters | description
----------|------------|------------
`define`  | var, value | Assigns a value to a build variable.
`unset`   | var        | Clears the value of a build variable.
`isset`   | var        | Checks if a build variable has been defined.
`require` | path1,...  | Forces inclusion of the specified scripts or stylesheets.
`exclude` | path1,...  | Excludes the current file or the specified glob patterns from the build.

Of course, you can use logical constructs in your directives (`if`, `else`, etc.).

### Defining build variables externally

You may define build variables via the command line or via task options.

TODO: explain more.