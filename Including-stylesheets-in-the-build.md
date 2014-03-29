### Why stylesheets processing is included in the builder?

1. So that you can include in your build only the stylesheets that are **actually** required by your application (i.e. stylesheets from unused modules are not included).

2. So that stylesheets are assembled in the correct order in which they are required. This may be important because of CSS overriden styles.

### Requiring stylesheets

To declare a dependency between your module and one or more CSS stylesheets, include one (or more) `stylesheet` build-directives in the javascript source files of your project.

#### A single stylesheet:
```js
//# stylesheet ("stylesheet/path/and/filename.css")
```

> You can use any extension you want for your templates (ex: .css, .less, .scss, .styl).

#### Multiple stylesheets
```js
//# stylesheet ("path1/filename1.css", "../path2/filename2.css")
```

#### Glob patterns
```js
//# stylesheet ('path/**/*.css')
```

### How it works

Whenever a module is included in a build, all `stylesheet` build-directives present in any of the files that comprise the module are processed and the required stylesheet paths are recorded.

This means that each individual source file may specify its style requirements.

> Duplicate require directives are ignored, so each stylesheet is included only once.

The specified path should be a relative path (not starting with `/`); it will be relative to the file containing the directive.

### Handling the required stylesheets

All required stylesheet paths are recorded in an array on the Gruntfile's configuration. The property on which it will be saved can defined in the task options and defaults to `'angularStylesheets'`.

The configuration property can then be used by other Grunt tasks, which can do whatever you want with the required stylesheets (ex: concatenated them, compile LESS/SASS/Stylus, etc).

> The list of stylesheets is sorted by the order in which they are required and takes into consideration the interconnected dependencies of your source code.

> Stylesheets that are required by scripts that are not included in the build (i.e. not part of the dependency graph of your application) will be ignored.

### Examples

See [Configuration Examples](Configuration-Examples).

---

Next: - [Including templates in the build](wiki/Including-templates-in-the-build)
