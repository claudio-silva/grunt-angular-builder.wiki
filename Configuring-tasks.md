Task targets, files and options may be specified according to the grunt [Configuring tasks](http://gruntjs.com/configuring-tasks) guide.

## Options

Options are organised into functional groups that are named after the corresponding middleware plugin.

- The common options are specified directly on the options object;
- Options for each middleware are specified inside a sub-object on a property named after the middleware's name.

Example:

```js
module.exports = function (grunt)
{
  grunt.initConfig ({
    'angular-builder': {
      options: {
        mainModule: 'main',
        releaseBuild: {
          moduleVar: 'module',
          renameModuleRefs: true
        },
        debugBuild: {
          rebaseDebugUrls: [
            { match: /^client\//, replaceWith: '' },
            { match: /^tmp\//, replaceWith: 'js/' }
          ]
        }
      }
  });
};
```

> You may specify options shared by all task targets or set specific options for each task target, or any combination of both.

---
### Common options

These options configure Angular Builder's main program.

---
##### buildMode
Type `string`  
Default: `''`

When set to either `'debug'` or `'release'`, it overrides both the `debugBuild.enabled` and the `releaseBuild.enabled` options.

---
##### mainModule
Type `string`  
Optional: `no`

Main module name.  
Only this module and its dependencies will be exported.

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
##### excludedModules
Type `string[]`  
Default: `[]`

A list of modules to be excluded from the build.

Unlike `externalModules`, which excludes each module and all of its dependencies, this option only excludes the specified module from the output, not its dependencies.

One typical use for this is to exclude the main module from one or more build tasks.

---
##### require
Type `string[]`  
Default: `[]`

A list of file paths to prepend to the build output.

This forces the inclusion of specific script files, independently of any source file scanning performed by Grunt.

---
##### externalMiddleware
Type `Array.<{load: string, before: ?string, after: ?string}>|null`  
Default: `null`

Allows loading third-party middleware into the middleware stack.

> This is a task-level option. Do not specify it at target-level.

This option allows the definition of a list of external middleware modules to load and for each one, to specify where to place it on the middleware stack.  
Each element in the list defines a module name (with the `load` property) and one of the following properties: `before`, `after` or `over`.The property name selects the insertion position on the middleware stack for the loaded one.

> Internal middlewares are loaded into the middleware stack before the external middlewares.

---
##### internalMiddleware
Type `string[]`  
Default: all bundled middleware.

Defines the list of middleware bundled with angular-builder.

> This is a task-level option. Do not specify it at target-level.

This option sets a list of modules names to load and assemble into a middleware stack in the specified order.

This is reserved for internal use, but could be overridden if you wish to replace some or all of the built-in behavior. Usually, though, you should use the `externalMiddleware` option.

> WARNING: the order of middleware listed here is important! If you change it, the build process may fail!

---
### BuildAssets middleware

Exports the assets required by the application's modules.

Config. property: `assets`

---
##### assets.enabled
Type `boolean`  
Default `false`

Set to `true` to enable the assets builder.

---
##### assets.symlink
Type `boolean`  
Default `true`

When `false`, required assets are copied to the assets target folder.

When `true`, symlinks are generated instead. This speeds up the build operation considerably, and also saves disk space.

If your operating system does not support symlinks, or if you want to archive or upload the build output, use `false`.

---
##### assets.targetDir
Type `string`  
Default `''`

Directory path that will be used as the reference point from where relative asset urls are calculated.  
This determines where assets are exported to.  
If you specify a relative path, it is resolved from the current filegroup's destination folder.

---
### ExportRequiredStylesheets middleware

Exports to Grunt's global configuration the paths of all stylesheets required by the application, in the order defined by the modules' dependency graph.

Config. property: `requiredStylesheets`

---
##### requiredStylesheets.exportToConfigProperty
Type `string`  
Required: `no`  
Default: `'requiredStylesheets'`

The name of the Gruntfile config property to where the list of required stylesheet paths will be exported.  
These stylesheets are those required by javascript files included in the build via build-directives.

---
### ExportRequiredTemplates middleware

Exports to Grunt's global configuration the paths of all templates required by the application, in the order defined by the modules' dependency graph.

Config. property: `requiredTemplates`

---
##### requiredTemplates.exportToConfigProperty
Type `string`  
Required: `no`  
Default: `'requiredTemplates'`

The name of the Gruntfile config property to where the list of required template paths will be exported.  
These HTML templates are those required by javascript files included in the build via build-directives.

---
### ExportSourcePaths middleware

Exports to Grunt's global configuration the paths of all script files that are required by the application, in the order defined by the modules' dependency graph.

Config. property: `sourcePaths`

---
##### sourcePaths.exportToConfigProperty
Type `string`  
Required: `no`  
Default: `'requiredScripts'`

The name of the Gruntfile config property to where the list of required script paths will be exported.  
These scripts are all those that are actually required by your project, including forced includes and files included via build-directives.

---
### MakeDebugBuild middleware

Generates a script file that inserts SCRIPT tags to the head of the html document, which will load the original source scripts in the correct order. This is used on debug builds.

Config. property: `debugBuild`

---
##### debugBuild.enabled
Type `boolean`  
Default `false`

Enables the Debug Builder.

When false, no debug build will be generated.  
When true, the builder generates a set of &lt;script> tags to include all the required source files in the correct loading order.

> The use of this setting as an option is, probably, not what you want.  
> Use the `debug` task argument instead, as it allows using the same task target for both release and debug builds.  
> If you use this setting, you must also set `releaseBuild.enabled` to the opposite value.

---
##### debugBuild.rebaseDebugUrls
Type `{ match: RegExp|string, replaceWith: string }[]`  
Required: `no`

Transform the generated debug URLs of the source files. It's an array of regexp match and replace records.

---
### MakeReleaseBuild middleware

Saves all script files required by the specified module into a single output file, in the correct loading order. This is used on release builds.

Config. property: `releaseBuild`

---
##### releaseBuild.enabled
Type `boolean`  
Default `false`

Enables the Release Builder.

When false, no release build will be generated.
When true, the builder generates a single optimized javascript file with all required source code in the correct loading order.

> The use of this setting as an option is, probably, not what you want.  
> Use the `debug` task argument instead, as it allows using the same task target for both release and debug builds.  
> If you use this setting, you must also set `debugBuild.enabled` to the opposite value.

---
##### releaseBuild.moduleVar
Type `string`  
Default `'module'`

Name of the variable representing the angular module being defined.  
This will be used inside self-invoked anonymous functions.  
You may select another identifier if the default one causes a conflict with existing code.

---
##### releaseBuild.renameModuleRefs
Type `boolean`  
Default `false`

When `true`, angular module references passed as arguments to self-invoking functions will be renamed to `config.moduleVar`.

When `false`, if the module reference parameter has a name other than the one defined on `config.moduleVar`, a warning will be issued and the task will stop, unless the `--force` option is specified.

---
##### releaseBuild.indent
Type `string`  
Default: `'  '` (two spaces)

Indentation white space for one level.  
You may, for instance, configure it for tabs or additional spaces.

---
##### releaseBuild.moduleFooter
Type `string`  
Default: `'\n\n\n'` (three empty lines)

This string will be appended to each module definition block.  
Use this to increase the readability of the generated script by visually separating each module from the previous one.

---
##### releaseBuild.outputModuleNames
Type `boolean`  
Default: `false`

When true, for each module being output, a comment with the module's name is prepended to it.

---
##### releaseBuild.outputFileNames
Type `boolean`  
Default: `false`

When true, for each file being output, a comment with the file's name is prepended to it.

---
### OverrideDependencies middleware

Allows the setting of the main module's dependencies via Grunt configuration options and synthetizes that module's declaration javascript code.

Config. property: `overrideDependencies`

---
##### overrideDependencies.dependencies
Type `string[]`  
Default: `[]`

A list of modules to be included in the build.  
This allows a task to synthesize the main module's dependencies.  
This is useful for building large applications that can have multiple alternative builds determined by the user's profile or other criteria.

This list will be set as the main module's list of required modules.  
If it's empty, this functionality will be disabled and the build will be performed as usual.  
If it's not empty, a synthetic main module definition will be generated for both the release and the debug builds. You must **not** declare the main module in your application or, if you do, you must exclude the file that declares it from the task's source files set.  
The reason for this is that the generated main module declaration would collide with the one on the source code.  
You may still declare services, directives, etc. for the main module, using the `angular.module('name')` syntax, but you must not call the `module` method with more than one argument.

> Note that, to be included in the output, the modules on this list must have their source files located somewhere on the task's source paths.

---
## Extra file group properties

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

__Beware!__

To include third-party libraries (ex: the angular framework itself) in the build output file, it is not advisable to do it this way, for Angular Builder may still not include the code, as you might expect. If the library defines one or more angular modules, the file might be excluded from the build if the "tree shaking" algorithm determines that those modules are not **explicitly** required by your application.

I recommend you use `forceInclude` only when you have non-angular javascript scripts that are part of your own application (i.e. any application code not integrated into an angular module); do not use if for third-party libraries.

To load third-party libraries, the recommended way is to:
 - load those libraries via separate script tags on your html file, or
 - use the `grunt-contrib-concat` plugin to prepend the library files to the build output.

---
## Arguments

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
## Multi-step builds

It is possible to append the output of a build step to the output of another. That way, for instance, you can concatenate multiple angular-based libraries to your main application file.

The main advantage of doing so, instead of using the `grunt-contrib-concat` plugin, is that it's simpler and faster this way and it avoids the creation of many temporary files.

All you have to do is to make the `dest` properties of more than one of the Gruntfile's file groups / task targets to have the same filename.

Concatenation will be performed in task precedence order.

> ### WARNING
> Because Angular Builder always appends to the destination file (if it already exists), it is imperative that you **delete any output files from the previous build when starting a new one**!.

> You can use `grunt-contri-clean` as the first task on your build process to clear the output directory.
