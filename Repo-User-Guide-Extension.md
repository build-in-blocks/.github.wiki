# General user guide for @build-in-blocks framework libraries

> [!NOTE]
> This guide is an extension of (and should be used alongside) the `docs.users/README.md` found in each of the **@build-in-blocks** framework's libraries listed below.

#

### Table: @build-in-blocks libraries

The table below shows a list of libraries that make up the **@build-in-blocks** framework. You have option to use them individually or together, depending on your typescript web project's needs. We recommend using them all together for your typescript web project, that way you can build production-ready typescript web apps (or web-based libraries) without your regular javascript/typescript web frameworks, with ease and speed:

|@build-in-blocks libraries|npm package links |GitHub repo links |
|:-- |:-- |:-- |
|@build-in-blocks/dev.build|[npm pkg - @build-in-blocks/dev.build](https://www.npmjs.com/package/@build-in-blocks/dev.build) | [GH repo - @build-in-blocks/dev.build](https://github.com/build-in-blocks/dev.build)|
|@build-in-blocks/dev.resources|[npm pkg - @build-in-blocks/dev.resources](https://www.npmjs.com/package/@build-in-blocks/dev.resources) | [GH repo - @build-in-blocks/dev.resources](https://github.com/build-in-blocks/dev.resources)|
|@build-in-blocks/dev.setup|[npm pkg - @build-in-blocks/dev.setup](https://www.npmjs.com/package/@build-in-blocks/dev.setup) | [GH repo - @build-in-blocks/dev.setup](https://github.com/build-in-blocks/dev.setup)|

#

### As `devDependency` or `dependency`?

**@build-in-blocks** framework libraries that have `dev.` in their name are only useful for local development, and should only be installed as a `devDependency` in your **web app**. If you are using a particular `dev.` package to build a **library** you wish to publish, and your library's end users will need to access that `dev.` packages' functionality or interface, in this case you will need to install it as a `dependency` instead.

