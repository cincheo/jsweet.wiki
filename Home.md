Welcome to the JSweet wiki!

## News for developers (project status/short term roadmap)

We are currently trying to release version 1.0.0. However during the release process, some issues were encountered with the candies versioning, which needs to be changed for long term support reasons. So, the 1.0.0 was released and cancelled right away (sorry about this). Version 1.0.0 will be properly announced when ready.

## Current sub-projects

- [JSweet examples](https://github.com/cincheo/jsweet-examples)
- [JSweet Threejs examples](https://github.com/cincheo/jsweet-examples-threejs)
- [JSweet + Node.js + Socket.IO example](https://github.com/lgrignon/jsweet-node-example)
- [Quick start project (template project)](https://github.com/cincheo/jsweet-quickstart)
- [Eclipse plugin](https://github.com/cincheo/jsweet-eclipse-plugin)
- [Maven plugin](https://github.com/lgrignon/jsweet-maven-plugin)
- [Gradle plugin](https://github.com/lgrignon/jsweet-gradle-plugin)

## Potential long-term sub-projects

This preliminary list of potential sub-projects needs to be discussed to see which ones would be the more interesting and how we could set them up (who, how, when). Feel free to add you own ideas.

- High perf transpiler: this transpiler would compile directly to JavaScript so that it generates code much faster.
- Java API Plugins: a way to declare plugins that would allow some Java APIs to be used. A configuration file will declare the plugin entry points (note that plugins could come as external JavaScript implementation - for instance a JavaScript API for java.util, or as internal transformations that don't require any runtime).
- Online transpiler: access an online transpiler to be able to transpile without having to install JSweet (JavaScript client written in JSweet).
- Integrate to OSGi's enRoute
- JSweet support for Gulpfile.js (WIP)
- Full java source map generation
- Support for JUnit (how to make it Eclipse compatible?)