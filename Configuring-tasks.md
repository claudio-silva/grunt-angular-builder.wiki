Task targets, files and options may be specified according to the grunt [Configuring tasks](http://gruntjs.com/configuring-tasks) guide.

### Options

You may specify options shared by all targets or set specific options for each target, or any combination of both.

---
##### main
Type `string`  
Optional: `no`

Main module name.  
Only this module and its dependencies will be exported.

---
##### moduleVar
Type `string`  
Default `'module'`

Name of the variable representing the angular module being defined.  
This will be used inside self-invoked anonymous functions.  
You may select another identifier if the default one causes a conflict with existing code.

---
##### rebaseDebugUrls
Type `{ match: RegExp|string, replaceWith: string }[]`  
Required: `no`

Transform the generated debug URLs of the source files. It's an array of regexp match and replace records.

---
##### stylesheetsConfigProperty
Type `string`  
Required: `no`  
Default: `'requiredStylesheets'`

The name of the Gruntfile config property to where the list of required stylesheet paths will be exported.  
These stylesheets are those required by javascript files included in the build via build-directives.

---
##### templatesConfigProperty
Type `string`  
Required: `no`  
Default: `'requiredTemplates'`

The name of the Gruntfile config property to where the list of required template paths  will be exported.  
These HTML templates are those required by javascript files included in the build via build-directives.

---
##### scriptsConfigProperty
Type `string`  
Required: `no`  
Default: `'requiredScripts'`

The name of the Gruntfile config property to where the list of required script paths will be exported.  
These scripts are all those that are actually required by your project, including forced includes.

---
##### renameModuleRefs
Type `boolean`  
Default `false`

When <code>true</code>, angular module references passed as arguments to self-invoking functions will be renamed to <code>config.moduleVar</code>.

When <code>false</code>, if the module reference parameter has a name other than the one defined on <code>config.moduleVar</code>, a warning will be issued and the task will stop, unless the `--force` option is specified.

---
##### symlinkAssets
Type `boolean`  
Default `true`

When `false`, required assets are copied to the assets target folder.

When `true`, symlinks are generated instead. This speeds up the build operation considerably, and also saves disk space.

If your operating system does not support symlinks, or if you want to archive or upload the build output, use `false`.

---
##### buildAssets
Type `boolean`  
Default `false`

Set to `true` to enable the assets builder.

---
##### assetsTargetDir
Type `string`  
Default `''`

Directory path that will be used as the reference point from where relative asset urls are calculated.  
This determines where assets are exported to.  
If you specify a relative path, it is resolved from the current filegroup's destination folder.

---
##### debug
Type `boolean`  
Default `false`

The kind of build to be generated.  
The use of this setting as an option is, probably, not what you want.  
Use the `debug` task argument instead (see above).

---
##### externalModules
Type `string|string[]`  
Default: `''`

A list of module names to ignore when building.  

This allows the source code to contain references to modules not present in the build (ex. 3rd party libraries that are loaded independently).

If a module reference (for module access or for declaring a dependency) is found in the source code, which targets a module that is not declared anywhere in the build's source files, the build operation aborts when that module name is not present on this list.

---
##### builtinModules
Type `string[]`  
Default: `['ng']`

A list of framework built-in modules (ex. 'ng') that will always be appended to the `externalModules` list when running tasks, so that references to them are ignored by the builder.

This is reserved for internal use, but could be overridden if you wish to completely replace the built-in behavior.

---
##### require
Type `string[]`  
Default: `[]`

A list of file paths to prepend to the build output.
This forces the inclusion of specific script files, independently of any source file scanning performed by Grunt.

---
##### indent
Type `string`  
Default: `'  '` (two spaces)

Indentation white space for one level.  
You may, for instance, configure it for tabs or additional spaces.

---
##### moduleFooter
Type `string`  
Default: `'\n\n\n'` (three empty lines)

This string will be appended to each module definition block.  
Use this to increase the readability of the generated script by visually separating each module from the previous one.

---
##### extensions
Type `string[]`  
Default: `null`

A list of external extension modules names to be loaded.  
Use this to load 3rd party extensions.

---
##### bundledExtensions
Type `string[]`  
Default: all bundled extensions.

Defines the list of extensions bundled with angular-builder.  
This is a list of extension modules names to be loaded.  
This is reserved for internal use, but could be overridden if you wish to completely replace the built-in behavior.

---
### Extra file group properties

> View the [Configuration Examples](Configuration-Examples) page to understand where they should be specified.

---
##### forceInclude
Type: `string|string[]`  
Required: `no`

A list of filenames or glob patterns that specify which javascript files should always be included in the build, even if they have no module declarations.

__Warning:__ the files must also be matched by `src` to be included.

> __Note:__ patterns without slashes will match against the basename of the path even if it contains slashes, eg. pattern `*.js` will match filepath `path/to/file.js`.

Usually, when a script file is found in the set of source files which doesn't contain a module declaration, it is ignored.  
But, if the file name and path matches a file name or glob pattern specified here, it will still be included.

Non-module files are output in the same order they were read, and <b>before</b> any module.

> You can append the current step's result script to another one that resulted from a previous build step.  
If you specify a target or file group exclusively for standalone script files and append the result to other built files, you will have more control on the order of the assembled files.

---
### Arguments

The build tool is a Grunt multi-task, so each property at the root level of the task configuration object is a target name.

You must, at least, define one target for the task. You may name it `'application'`, `'library'`, `'main'` or whatever you wish.

You may define additional targets to build other libraries or applications using the same Gruntfile. For instance, your application may require building additional libraries for it in a single build process.

> **Note:** I don't recommend using targets to differentiate release builds from debug builds. You should use the `debug` task argument for that (see below).  
> But if you still wish to do so, you may specify the `debug` property on an options object on each target.

If you invoke the `angular-builder` task with no arguments, all targets will run.

To run a specific target, append `:target-name` to the task name, like this: `angular-builder:application`.

To specify additional arguments for the target, append `:option1-name:option2-name:etc` to the **target** name, like this: `angular-builder:application:debug`.

To specify additional arguments for all targets, append `::option1-name:option2-name:etc` to the **task** name, like this: `angular-builder::debug`.

Currently, the only available argument is:

---
##### debug
Type `boolean`  
Default `false`

The kind of build to be generated.  
When not specified (`false`), the tool builds a single optimized javascript file with all required source code in the correct loading order.  
When specified (`true`), the tool builds a script that loads all the required source files in the correct loading order.

---
### Composite builds

It is possible to append the output of a build step to the output of another. That way, you can concatenate multiple libraries, for instance, to your main application file.

The main advantage of doing so, instead of using the `grunt-contrib-concat` plugin, is that it's simpler and faster this way and it avoids the creation of many temporary files.

All you have to do is to make the properties `targetScript` or `targetCSS` of more than one file group or task target to have the same filename.

Concatenation will be performed in the task precedence order.

> This is specially useful if you need to mix AngularJS based code with non-AngularJS code and assemble it all into a single release file.

---

Next: [Writing build enabled code](Writing-build-enabled-code)
