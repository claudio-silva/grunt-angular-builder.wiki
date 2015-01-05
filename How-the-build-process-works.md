This is a simplified description of the build process.  
It is meant to give you an overview of what the builder does so that you may understand a little better what is happening 'under the hood'.

### Main build functionality

This only describes javascript source code processing (as implemented by the `analyzeSourceCode`, `buildForeignScripts`, `makeDebugBuild` and `makeReleaseBuild` middlewares).  
Additional functionality is provided in parallel by other middleware modules (see below).

#### Common steps

1. Scan all files on the configured source folders.

2. Scan the source code for references to additional script files.

3. Map the dependency graph between the declared modules, starting from the configured main module.
    - This will determine which source files are relevant to the current build; all other source code will be ignored, except if included by other means.
    - Forcibly included/excluded modules are also added/removed to/from the graph (and/or their dependencies).

#### Debug-specific build steps

If running a debug build, the following step ensues:

1. Generate one single javascript output file that will insert `<script>` and `<link>` tags into the HTML document's HEAD section, which will load all the required javascript and CSS original source files, in the correct order.
    - These will be loaded before other `<script>` and `<link>` tags that may already exist in the document after the loader's `<script>` tag.

#### Release-specific build steps

If running a release build, the following steps ensue:

1. Output each module to the target javascript file, in the correct order determined by the dependency graph.
    - The source code for all files that contribute to a given module is extracted.
        - If it's already wrapped by a self-invoking function, the wrapper code is discarded.
        - If it's not wrapped, analyze it to detect code running on the javascript global scope that may change that scope's content and abort/warn if such code is found (_see why in [Writing build enabled code](Writing-build-enabled-code)_).
    - References to angular modules (variables or `angular.module` expressions) are refactored.
    - The transformed source code fragments are concatenated into a single block wrapped by a self-invoking function.  
    The generated code follows this pattern:  
      
            (function (module) {
              // all code fragments will be inserted here
            }) (angular.module('name', ['module1', 'module2', ...]));
          
2. Manual/forced script inclusions are prepended to the output.

> Note: the operations above are performed independently for each **target** or **file group** specified on the Gruntfile.

### Other build functionality

#### Assets Builder

- Scan all relevant stylesheets for references to external assets (images and fonts).
- Copy the required assets to the configured release target folder. Alternatively, symlinks may be generated instead of copying files, if so is configured.

#### Stylesheets, Templates and Scripts dependencies

- Scan all source code for **references** to stylesheets, templates and non-angular-based libraries.
- Export the file paths of all references that belong to modules that are actually included in the output.

See [Including stylesheets in the build](Including-stylesheets-in-the-build), [Including templates in the build](Including-templates-in-the-build) and [Including foreign scripts in the build](Including-foreign-scripts-in-the-build) to know more about **references**.

#### Dependencies override

This changes the build configuration to include additional modules not referenced in the source code and generates a synthetic main module definition.

#### Source paths export

The paths to all source code files, in the correct order determined by the dependency graph, are also exported for integration with other Grunt tasks.
