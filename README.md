# esbuild-internal

Exports [esbuild](https://esbuild.github.io/) internal packages.

The source code is the same as esbuild, apart from [no-fs-source-map.patch](./no-fs-source-map.patch): esbuild does not read source maps or their sources from the file system. Inline source maps still work.
