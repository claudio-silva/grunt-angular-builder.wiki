This Grunt plugin:

1. Analyzes your AngularJS source code and "understands" the relationships between all your files.

- Accepts source code split into as many files as you want and spread over any directory structure you prefer.

- Assembles one javascript file (or just a few) for production with all code assembled in the correct loading order required by your module's dependencies.

- Generates ultra-fast debug builds that make your browser load the original source files in the correct order (no need to minify and concatenate files during debug).

- Allows you to debug the source code in the browser itself and see readable source code for any debug breakpoint or error location, with the correct original line numbers.

- Includes in your build _only_ the modules that your app actually needs and discards dead code.

- Automatically includes all stylesheets and assets required by each module.

- Can also include in the build non-AngularJS standalone scripts.

- Recognizes modules and libraries that are loaded independently and, therefore, are not part of the build.

- Not only builds complete applications but also build library projects, generating _readable_ redistributable source code files for them.

- Allows fine-tuning the build process with optional configuration files present on some source folders.

- Integrates easily with other Grunt plugins to expand your build process with minification, optimization, preprocessing and/or compilation steps.

---

-> Next: [Configuration examples](wiki/Configuration-examples) <-