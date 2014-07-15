### Features

This Grunt plugin:

1. Analyzes your AngularJS source code and "understands" module dependencies and the relationships between your files. No need for AMD or CommonJS loaders.

2. Accepts source code split into as many files as you want and spread over any directory structure you prefer.

3. Assembles one javascript file (or just a few) for production with all code assembled in the correct loading order required by your module's dependencies.

4. Builds fast in debug mode by generating a single script that loads the original source files in the correct order (no minified or concatenated files in debug builds).

5. Allows you to debug the source code in the browser itself and see readable source code for any debug breakpoint or error location, with the correct original line numbers.

6. Includes in the build _only_ the modules that your app actually needs (and their corresponding stylesheets and assets) and discards dead code (**tree-shaking**).

7. It can also include in the build scripts that are not based on AngularJS. It can even perform dependency resolution on those files so that your application's modules can *require* specific javascript libraries, and those libraries, in turn, can *require* other libraries. 

8. Allows application code to reference modules and libraries that are not part of the build and are loaded independently.

9. Not only builds complete applications but also builds library projects, generating _readable_ redistributable source code files for them.

10. Integrates easily with other Grunt plugins to expand your build process with minification, optimization, preprocessing and/or compilation steps.

11. It has its own internal plugins (called 'middleware'). All the bundled functionality is provided by **10 internal middleware modules**. You can also **easily** write your own extensions to augment angular-builder's capabilities (or even replace them).

