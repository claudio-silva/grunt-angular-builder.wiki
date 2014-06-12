---
### Building 3rd party libraries

You should have in mind that some third-party libraries are not "build friendly". It would be a major challenge for Angular Builder to support all the myriad ways code can be structured by other people.

On the Wiki you'll find a page about writing "Build-enabled code".
As long as you follow those rules, your application or library will build just fine.

We have been successfully building our applications with Angular Builder. It definitely works and it works quite well.

But, mainly, we use the builder for building our own applications' code (and our own libraries).

Do note that **it's your own application code and your own libraries that benefit the most from the build process.** The main advantage lies in the way the building process allows you to structure and simplify your code.
 
Libraries that were written without Angular Builder could not make use of all the advantages it provides. So, as they are already built by some other means, you may as well just include them as they are.

So, for third-party libraries, if they are structured in a way that is **not** builder-compatible, I recommend that you concatenate and/or minify the pre-built files that came bundled with those libraries and load them independently.

But if they are compatible, it may be useful to include them in the angular-build; that way, you will be able to include only some parts of those libraries, discard dead code, auto-find which modules are actually used on your project and simplify the build process.

**The bottom line is:** you don't have to include each and every third-party library in your angular-build process. Do it if you need it, if the libraries are compatible and if it makes sense. Otherwise, keep the building-thing to your own code and libraries. The rest, just load it separately.

Having said this, rest assured that **it is possible** to build some of the most common Angular libraries out there.

#### Compatibility with the standard Angular.js libraries

An automated test is provided for building the standard Angular.js libraries that are optional parts of the framework.

The libraries below were tested and they build successfully:

- ngAnimate
- ngCookies
- ngResource
- ngRoute
- ngSanitize
- ngTouch
- ngLocale (the locale specific files, ex. `angular-locale_en-iso`)

`angular-mocks` is not compatible, but you shouldn't include it in a production/debug build, anyway.

---

Next: [Configuration examples](Configuration-examples)