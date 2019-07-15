## Features

* Simply [install, configure, set up a `dotenv` file and go](https://github.com/johnbiundo/nestjs-config-manager#quick-start---read-this-first)
* Based on good ole [`dotenv`](https://github.com/motdotla/dotenv) (not a fork/extension)
* [Docker-friendly](https://github.com/johnbiundo/nestjs-config-manager/wiki/Tutorial#Dockerize-the-basic-app): e.g., use `.env` files in dev/test, environment variables in production, or any combination
* [@hapi/joi](https://github.com/hapijs/joi)-based validation of environment variables
* [Completely dynamic and customizable](Module-configuration-options#methods-for-determining-location-of-the-env-file)
determination of the name/location of your `.env` file
  * means: no code changes to handle unique configs per environment
* Default values (i.e., optional environment variables with default values)
* Type-safe (e.g., `configMgr.get<number>('PORT')` returns a number (no more `parseInt()`)
* Easy to layer your own config service on top of the Configuration Manager to provide features like
  * typeORM or database module `getConfiguration()` methods returning arbitrarily nested config objects
  * name spacing (e.g., `configMgr.get('DB.PASSWORD'))`
* Nest dynamic module enables easy configuration, including
[full async registration](Module-configuration-options#Asynchronous-registration)
* Nest dynamic module allows easy override for testing
* [Trace](Api#trace-method) how an environment variable was resolved (i.e., came from external environment, `.env` file or as a default value) to help debug tricky problems between dev, test, production
* [Choice to allow or prohibit](Module-configuration-options#allowextras) **extra** environment variables (e.g., allow/reject `.env` file with variables not matching schema) so you can be permissive in development, strict in production
* [Choice to handle](Module-configuration-options#onerror) configuration errors by
  * shut down the app (`process.exit()`)
  * throw an exception
    * exception has detailed validation errors for easy testing
  * continue, disregarding configuration errors
* Uses system logger (i.e., respects overrides)
* Uses [`debug`](https://github.com/visionmedia/debug) to [let you see inside the module](Debug-switches) at runtime
* [Obsessively documented](https://github.com/johnbiundo/nestjs-config-manager/wiki)