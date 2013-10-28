Assets are files (images or fonts) referenced in stylesheets.

The specified urls should be relative to the stylesheet location. This means the assets should be stored near the stylesheets that require them.

When the assets are copied (or symlinked) to the release destination, the relative urls are preserved, so the necessary directory structure is automatically created and the assets are placed in folders that maintain the same relative location to the assembled release stylesheet.

However, if an `assetsTargetFolder` is specified for the build target, assets are stored in subfolders of the specified location and urls in the final stylesheet are rebased to that location.