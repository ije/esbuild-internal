# esbuild-internal

Exports [esbuild](https://esbuild.github.io/) internal packages.

The source code is the same as esbuild, apart from [source-map-files.patch](./source-map-files.patch): a file in a `node_modules` directory can read a source map, and the sources of that map, only from that directory. Other files can use only inline source maps.
