# General user guide for @build-in-blocks framework libraries

> [!NOTE]
> This guide is an extension of (and should be used alongside) the `docs.users/README.md` found inside (the GitHub repo of) each of the **@build-in-blocks** framework libraries listed below.

#

### What's Build in Blocks?
For now, **Build in Blocks** is a vanilla javascript/typescript web application development framework. There's more to come i.e. it will use the dynamic data from your app to intuitively deliver highly performant and accessible applications, saving engineers and R&D teams significant time and drastically reducing the high costs associated with app maintenance and upgrades. Also working towards a structured environment that eliminates expensive "trial-and-error" loops that drive up AI token usage costs. Not anti-AI, just that by default it's goal is to be powerful and to offer enhanced capabilities needed to keep your app constantly ready for change, with or without AI.
<!--
**Build in Blocks** is a framework consisting of a group of libraries with in-built intelligence that tracks the state of your app's code resources (web, mobile, desktop). It uses this dynamic data to intuitively deliver highly performant and accessible applications, saving engineers and R&D teams significant time and drastically reducing the high costs associated with app maintenance and upgrades. Its structured environment also eliminates expensive "trial-and-error" loops that drive up AI token usage costs. Not anti-AI, just that by default it's goal is to be powerful and to offer enhanced capabilities needed to keep your app constantly ready for change, with or without AI.
-->

#

### Table: @build-in-blocks framework libraries

The table below shows a list of libraries that make up the **@build-in-blocks** framework. You have option to use them individually or together, depending on your typescript project's needs. We recommend using them all together for your typescript project, that way you can build production-ready typescript apps without your regular javascript/typescript (web, mobile, desktop) frameworks, with ease and speed:

|@build-in-blocks libraries |Description |GitHub repo links |NPM package links |
|:-- |:-- |:-- |:-- |
|@build-in-blocks/dev.build |Production and development webpack bundler build setup |[GH repo - @build-in-blocks/dev.build](https://github.com/build-in-blocks/dev.build) |[npm pkg - @build-in-blocks/dev.build](https://www.npmjs.com/package/@build-in-blocks/dev.build) |
|@build-in-blocks/dev.setup |Typescript development environment & CI/CD setup |[GH repo - @build-in-blocks/dev.setup](https://github.com/build-in-blocks/dev.setup) |[npm pkg - @build-in-blocks/dev.setup](https://www.npmjs.com/package/@build-in-blocks/dev.setup) |
|@build-in-blocks/dev.resources |Shared blocks framework TS code development library |[GH repo - @build-in-blocks/dev.resources](https://github.com/build-in-blocks/dev.resources) |[npm pkg - @build-in-blocks/dev.resources](https://www.npmjs.com/package/@build-in-blocks/dev.resources) |
|@build-in-blocks/dom.autoquery |Intuitive accessibility-oriented DOM manipulation library |[GH repo - @build-in-blocks/dom.autoquery](https://github.com/build-in-blocks/dom.autoquery) |[npm pkg - @build-in-blocks/dom.autoquery](https://www.npmjs.com/package/@build-in-blocks/dom.autoquery) |

> [!NOTE]
> More **@build-in-blocks** framework libraries will be added to this table, once they've been published. You can follow the development, sprint and release planning here: https://github.com/orgs/build-in-blocks/projects/2/views/6
>
> You are welcome to propose what could be included in a subsequent sprint or release. If you'd like that, please open a new ticket at: https://github.com/build-in-blocks/product-issue-reports/issues
>
> If you'd like to contribute to code, documentation etc. to **@build-in-blocks** framework, visit the `docs.contributors/README.md` found inside the GitHub repo of the **@build-in-blocks** framework library that you are interested in contributing to.

#

### As `devDependency` or `dependency`?

**@build-in-blocks** framework libraries that have `dev.` in their name are only useful for local development, and should only be installed as a `devDependency` in your **web app**. If you are using a particular `dev.` package to build a **library** you wish to publish, and your library's end users will need to access that `dev.` packages' functionality or interface, in this case you will need to install it as a `dependency` instead.

#

### Why use `--save-exact` flag when installing?

**@build-in-blocks** framework libraries use semver versioning system i.e. `vX.X.X`, but even though it's just a bug fix we release, it's possible that it may cause breaking changes in **Windows OS** (Note: **Mac OS** and **Linux** usually don't have such issues). If you fall into the category of users that are likely to have such issues, using `--save-exact` can be helpful to prevent issues in the apps that you build using **@build-in-blocks** framework libraries.

#

### Table: Complete & stable feature set

> [!TIP]
> The "complete feature set" table below groups well tested **@build-in-blocks** framework libraries, that you can use together to build your apps and/or libraries. The exact versions specified here are guaranteed to work on all 3 OS: `Mac`, `Linux` and `Windows`.

> [!NOTE]
> Regardless of the Operating System (OS) that you are using, installing **@build-in-blocks** framework libraries with `--save-exact` flag applies here. 

|Framework version |@build-in-blocks Libraries included |Compatible `Typescript` version|Supported `Node.js` versions |
|:-- |:-- |:-- |:-- |
|**@build-in-blocks** `0.1` (MVP) | Development ongoing. Info will be added here as soon as it is available. | Development ongoing. Info will be added here as soon as it is available. |Development ongoing. Info will be added here as soon as it is available. |
|**@build-in-blocks** `0.0` (MVP) |<ol><li>@build-in-blocks/**dev.build** `v1.0.5`</li> <li>@build-in-blocks/**dev.setup** `v1.0.5`</li> <li>@build-in-blocks/**dev.resources** `v1.0.4`</li></ol> |`typescript@^5.9.3` |Node.js `v20.x`, `v22.x`, `v24.x` and `v25.x` |

#

### Table: Typescript compatibility and usage

> [!NOTE]
> If **@build-in-blocks/dev.build** is present, then you DON'T need to install typescript into your web project (this library already does that internally, relative to your web project). You only need this table if you are using any **@build-in-blocks** framework libraries in your typescript web project, without **@build-in-blocks/dev.build** present.

|Typescript version | Usage in or with @build-in-blocks libraries|
|:-- |:-- |
|`typescript@^5.9.3`| <p>This `typescript` version is already included in this **@build-in-blocks** library. No need to install `typescript` in your web project, if this **@build-in-blocks** library is present: </p> <ul><li>@build-in-blocks/**dev.build** `v1.0.0` - `latest`</li></ul> <p>You'll need to install this `typescript` version in your web project if it uses any, some, or all of the **@build-in-blocks** libraries below, but @build-in-blocks/**dev.build** is not present:</p> <ul><li>@build-in-blocks/**dev.resources** `v1.0.0` - `latest`</li><li>@build-in-blocks/**dev.setup** `v1.0.0` - `latest`</li></ul>|





