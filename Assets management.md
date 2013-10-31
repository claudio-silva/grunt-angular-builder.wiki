Assets are files (images or fonts) referenced in stylesheets.

> The build tools does not support assets referenced via HTML tags (like `<img>` or `<style>` tags, for instance). Always use `url()` references in external CSS stylesheet files to apply images or fonts to your app's interface.

All urls on stylesheets should be relative to the stylesheet location. This also implies the assets should be stored near the stylesheets that require them. _Do avoid absolute references!_

When the assets are copied (or symlinked) to the release destination, the relative urls are preserved, so the necessary directory structure is automatically created and the assets are placed in folders that maintain the same location relative to the assembled release stylesheet.

However, if an `assetsTargetFolder` is specified for the build target, assets are stored in subfolders of the specified location and urls in the final stylesheet are rebased to that location.

---

-> Next: [How the build process works](wiki/How-the-build-process-works) <-
