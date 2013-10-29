Task targets, files and options may be specified according to the grunt [Configuring tasks](http://gruntjs.com/configuring-tasks) guide.

Do note, however, that destination targets are not set via the standard `dest` property; instead, the destinations for each file group are specified with the following properties:

### Extra file group properties

_View examples below to understand where they should be specified._

---
##### targetScript
Type `string`  
Required: `yes`

Target javascript file name.  
The javascript build output will be saved to this path.

---
##### targetCSS
Type `string`  
Required: `no`

Target CSS file name.  
The packaged stylesheets will be saved to this path.

---
##### assetsTargetFolder
Type `string`  
Required: `no`

Target folder path for publishing assets.  
Relative paths for the source files as specified in stylesheet asset urls are preserved on the output, so the required folder structure will be recreated on the output target.

If this property is specified, Urls on the exported stylesheets will be rebased to this folder.  
Otherwise, the assets will be stored relatively to folder of the `targetCSS` file.

---
##### forceInclude
Type: `string|Array.<string>`  
Required: `no`

A list of filenames or glob patterns that specify which javascript files should always be included in the build, even if they have no module declarations.

__Warning:__ the files must also be matched by `src` to be included.

> __Note:__ patterns without slashes will match against the basename of the path even if it contains slashes, eg. pattern `*.js` will match filepath `path/to/file.js`.

Usually, when a script file is found in the set of source files which doesn't contain a module declaration, that file is ignored.  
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

If you invoke the `angular-build-tool` task with no arguments, all targets will run.

To run a specific target, append `:target-name` to the task name, like this: `angular-build-tool:application`.

To specify additional arguments for the target, append `:option1-name:option2-name:etc` to the **target** name, like this: `angular-build-tool:application:debug`.

To specify additional arguments for all targets, append `::option1-name:option2-name:etc` to the **task** name, like this: `angular-build-tool::debug`.

Currently, the only available argument is:

---
##### debug
Type `boolean`  
Default `false`

The kind of build to be generated.  
When not specified (`false`), the tool builds a single optimized javascript file with all required source code in the correct loading order.  
When specified (`true`), the tool builds a script that loads all the required source files in the correct loading order.

---
### Options

You may specify options shared by all targets or set specific options for each target, or any combination of both.

---
##### main
Type `string`  
Optional: `no`

Main module name. Only this module and its dependencies will be exported.

---
##### moduleVar
Type `string`  
Default `'exports'`

Name of the variable representing the angular module being defined. This will be used inside self-invoked anonymous functions.

---
##### renameModuleRefs
Type `boolean`  
Default `false`

When <code>true</code>, angular module references passed as arguments to self-invoking functions will be renamed to <code>config.moduleVar</code>.

When <code>false</code>, if the module reference parameter has a name other than the one defined on <code>config.moduleVar</code>,
a warning will be issued and the task will stop, unless the `--force` option is specified.

---
##### symlinkAssets
Type `boolean`  
Default `false`

When `false`, required assets are copied to the assets target folder.

When `true`, symlinks are generated instead. This speeds up the build operation considerably, and also saves disk space.

If your operating system does not support symlinks, or if you want to archive or upload the build output, use `false`.

---
##### debug
Type `boolean`  
Default `false`

The kind of build to be generated.  
The use of this setting as an option is, probably, not what you want.  
Use the `debug` task argument instead (see above).

---
##### externalModules
Type `Array.<string>`  
Default: `null`

A list of module names to ignore when building.  

This allows the source code to contain references to modules not present in the build (ex. 3rd party libraries that are loaded independently).

If a module reference (for module access or for declaring a dependency) is found in the source code, which targets a module that is not declared anywhere in the build's source files, the build operation aborts when that module name is not present on this list.

---
## Usage Examples

### Basic Use

This is the minimal recommended setup.

```js
module.exports = function (grunt)
{
  grunt.initConfig ({

    'angular-build-tool': {
      options: {
        main: 'mainModuleName'
      },
      application: {
        src:          'src/**/*.js',
        targetScript: 'build/project.js'
      }
    }

  });
  
  grunt.loadNpmTasks ('grunt-angular-build-tool');
  
  grunt.registerTask ('release', ['angular-build-tool']);
  grunt.registerTask ('debug', ['angular-build-tool::debug']);

};
```

#### The recommended tasks alias

Those two alias tasks registered at the bottom are customizable shortcuts to your build process. They can be expanded with additional subtasks provided by other Grunt plugins.

To assemble a release build of your project, run the command:
`grunt release`

For a debug build, run the command:
`grunt debug`

> These alias are just a suggestion. You may configure your Grunt tasks in any way you want.

#### Integrating with other Grunt tasks

If you wish to minify/optimize your build files, you can add the respective tasks to the `release` task list, __after__ the `angular-build-tool` task.

If you wish to compile files from other languages to javascript (coffeescript, typescript, etc), they must be compiled prior to the build step, so you should add the respective tasks to the `release` task list __before__ the `angular-build-tool` task.

If you use CSS preprocessors, you may have to add the respective tasks to both the `release` and the `debug` task lists.

### A more sophisticated config

```js
module.exports = function (grunt)
{
  var conf = {
    projectName:    'ExampleProjectName',
    mainModuleName: 'ExampleMainModuleName',
    buildPath:      'build',
    srcPath:        'src'
  };

  // Project configuration.
  grunt.initConfig ({
    conf: conf,

    'angular-build-tool': {
      options:     {
        main: '<%= conf.mainModuleName %>'
      },
      application: {
        files: [
          {
            src:          '<%= conf.srcPath %>/<%= conf.projectName %>/**/*.js',
            targetScript: '<%= conf.buildPath %>/<%= conf.projectName %>.js',
            targetCSS:    '<%= conf.buildPath %>/<%= conf.projectName %>.css'
          },
          {
            src:          '<%= conf.srcPath %>/library1/**/*.js',
            targetScript: '<%= conf.buildPath %>/library1.js',
            targetCSS:    '<%= conf.buildPath %>/library1.css'
          }
        ]
      }
    }

  });
  
  grunt.loadNpmTasks ('grunt-angular-build-tool');
  
  grunt.registerTask ('release', ['angular-build-tool']);
  grunt.registerTask ('debug', ['angular-build-tool::debug']);

};
```

By using a `conf` object and template expressions `<%= %>`, you can reduce repetition and aggregate common settings on a same location, therefore making it easier to reconfigure large tasks with many settings.

The example above assumes:

- Your app's files reside on the folder `src/ExampleProjectName` (or on any subfolder of it).
- A standalone library `library1` should be built from `src/library1`.
- The output is saved on `build`.  

**Note:** these paths are all relative to the `Gruntfile.js` folder (i.e. your's projects root folder).

### A multiple target example

This last example splits the build process into multiple targets.

This allows you to build each target independently, or to build them all in sequence.

```js
module.exports = function (grunt)
{
  grunt.initConfig ({

    'angular-build-tool': {
      options: {
        main: 'mainModuleName'
      },
      application: {
        src:          'src/app/**/*.js',
        targetScript: 'build/project.js',
        targetCSS:    'build/project.css'
      },
      library1: {
        src:          'src/library1/**/*.js',
        targetScript: 'build/library1.js',
        targetCSS:    'build/library1.css'
      }
    }

  });
  
  grunt.loadNpmTasks ('grunt-angular-build-tool');
  
  grunt.registerTask ('release', ['angular-build-tool']);
  grunt.registerTask ('debug', ['angular-build-tool::debug']);

  grunt.registerTask ('release1', ['angular-build-tool:application', 'angular-build-library1']);
  grunt.registerTask ('debug1', ['angular-build-tool:application:debug', 'angular-build-library1:debug']);

  grunt.registerTask ('lib-release', ['angular-build-tool:library1']);
  grunt.registerTask ('lib-debug', ['angular-build-tool:library1:debug']);

};

```

In the example above, the tasks `release` and `release1` do the same, as do `debug` and `debug1`, they are just written in a different way.

But, while `release` builds all targets, `release1` builds just the specified ones.  
As for the `lib-release` task, only `library1` is built.

### Composite builds

It is possible to append the output of a build step to the output of another. That way, you can concatenate multiple libraries, for instance, to your main application file.

The main advantage of doing so, instead of using the `grunt-contrib-concat` plugin, is that it's simpler and faster this way and it avoids the creation of many temporary files.

All you have to do is to make the properties `targetScript` or `targetCSS` of more than one file group or task target to have the same filename.

Concatenation will be performed in the task precedence order.

> This is specially useful if you need to mix AngularJS based code with non-AngularJS code and assemble it all into a single release file.
