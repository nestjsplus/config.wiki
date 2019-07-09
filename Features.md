## Features

* Simply [install, configure, set up a `dotenv` file and go](https://github.com/johnbiundo/nestjs-config-manager#quick-start---read-this-first)
* Based on good ole [`dotenv`](https://github.com/motdotla/dotenv) (not a fork/extension)
* [Docker-friendly](Docker): e.g., use `.env` files in dev/test, environment variables in production, or any combination
* [@hapi/joi](https://github.com/hapijs/joi)-based validation of environment variables
* Completely dynamic and customizable determination of the name/location of your `.env` file
  * means: no code changes to handle unique configs per environment
* Default values (i.e., optional environment variables with default values)
* Type-safe (e.g., `configMgr.get<number>('PORT')` returns a number (no more `parseInt()`)
* Easy to layer your own config service on top of the Configuration Manager to provide features like
  * typeORM or database module `getConfiguration()` methods returning arbitrarily nested config objects
  * name spacing (e.g., `configMgr.get('DB.PASSWORD'))`
* Nest Dynamic module enables easy configuration
* Nest Dynamic module allows easy override for testing
* Trace how an environment variable was resolved (external environment, `.env` file or default) to help debug tricky problems between dev, test, production
* Choice to allow or prohibit **extra** environment variables (e.g., allow/reject `.env` file with variables not matching schema)
* Choice to handle configuration errors by
  * shut down the app (`process.exit`)
  * throw an exception
    * exception has detailed validation errors for easy testing
  * continue on configuration errors
* Uses system logger (i.e., respects overrides)
* Uses [`debug`](https://github.com/visionmedia/debug) to let you see inside the module at runtime
* [Obsessively documented](https://github.com/johnbiundo/nestjs-config-manager/wiki)
* Defined as a `Global` Nest module for default import into any module