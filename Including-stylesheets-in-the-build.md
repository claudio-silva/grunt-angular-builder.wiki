To declare a dependency between your module and one or more CSS stylesheets, include one (or more) `require` build-directives into one (or more) of the javascript source files that comprise each module.

### Requiring stylesheets

#### A single stylesheet:
```js
/*! require ("stylesheet/path/and/filename.css") */
```

#### Multiple stylesheets
```js
/*! require ("path1/filename1.css", "../path2/filename2.css") */
```

#### Glob patterns
```js
/*! require ('path/\*\*\/\*.css') */
```
Notice the need to escape the `/*` characters, otherwise they would end the comment block and cause a build error.

### How it works

Whenever a module is included in a build, all `require` build-directives present in any of the files that comprise the module are processed and the required stylesheets are included in the build.

This means that each individual source file may specify its style requirements.

> Duplicate require directives are ignored, so each stylesheet is included only once.

The specified path should be a relative path (not starting with `/`), which will be relative to the file containing the directive.

---

-> Next: [Assets management](wiki/Assets-management) <-
