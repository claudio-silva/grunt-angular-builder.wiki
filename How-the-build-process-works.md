These are the steps the build tool performs:

#### Common steps

1. Scan all files on the configured source folders.

2. Map the dependency graph between the declared modules, starting from the configured main module.
    - This will determine which source files are relevant to the current build; all other files will be ignored.

3. If a CSS target is configured, trace the stylesheet dependencies too.

#### Debug-specific build steps

If running a debug build, the following step ensues:

1. Generate one single javascript output file that will insert `<script>` and `<link>` tags into the HTML document's HEAD section, which will load all the required javascript and css original source files, in the correct order.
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
      
            (function (exports) {
              // all code fragments will be inserted here
            }) (angular.module('name', ['module1', 'module2', ...]));
          
- Scan all relevant stylesheets for references to external assets (images and fonts).
- Copy the required assets to the configured release target folder. Alternatively, symlinks may be generated insted of copying files, if so is configured.

- Rebase urls on the stylesheets to the target assets folder.

- Output each required source stylesheet to the target CSS file, in the same order as the javascript code.

> Note: the operations above are performed independently for each **target** or **file group** specified on the Gruntfile.
