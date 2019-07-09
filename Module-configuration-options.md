## Module Configuration Options

The nestjs-config-manager is a dynamic module, which means that you can pass it
an optional options object (of type
[`ConfigOptions`](#The-ConfigOptions-Interface)) when you *register* it.

The [`ConfigOptions` interface](#The-ConfigOptions-Interface))
is well documented and shown below.  We'll just mention
a few more details:

- The `envKey` is useful for both the `useEnv` and `useFunction` method, but is
ignored for the `useFile` method
- Choose **only one** of the `useFile`, `useEnv`, or `useFunction` methods.

### The useFunction option

The `useFunction` method takes a function with the following signature
>(rootFolder: string, environment: string) => string;

If using this method, you should supply a function that constructs the appropriate
**full file path** (an absolute file path, based on the `rootFolder` value,
including a filename).  For example:

```typescript
import { Module, Global } from '@nestjs/common';
import { ConfigManagerModule } from 'nestjs-config-manager';
import { ConfigService } from './config.service';

function configResolver(rootFolder, environment) {
  return `${rootFolder}/config/${environment}.env`;
}

@Global()
@Module({
  imports: [
    ConfigManagerModule.register({
      useFunction: configResolver,
    }),
  ],
  providers: [ConfigService],
  exports: [ConfigService],
})
export class ConfigModule {}
```

Using this mechanism, the `ConfigManagerModule` will look for different *`.env`*
files based on runtime information.  For example, if running inside a Docker
container with the `NODE_ENV` variable set to `production`, and the Docker
`WORKDIR` set to `/app`, the `ConfigManagerModule` will look for the file
>`/app/config/production.env`.

On the other hand, if the app is running in development and the project root
folder is `/home/john/myapp`, and `NODE_ENV` is set to `development`, it will
look for the file
>`/home/john/myapp/config/development.env`

With this mechanism, you can **both** preserve the relative location of the
env file (it's in the `/config` folder within the root folder) **and** dynamically
determine the name of the file (e.g., vary it from `development` to `production`).

This should allow you to manage deployment by simply switching out your *environment*
(e.g., possibly using a `.env` file in development, but external environment
variables in production).

Here's the `ConfigOptions` interface.  See the [tutorial](Tutorial) for working
examples of each method.

```typescript

### The ConfigOptions interface
interface ConfigOptions {
  /**
   * Name of the environment variable used to determine the current
   * `environment`.  Defaults to `NODE_ENV`.  For example, if `NODE_ENV` has
   * a current value of `production`, and you're using the `useEnv` method,
   * the ConfigManager will look for a file named `production.env`.
   *
   * The useFunction method passes the value of `environment` so that it may
   * be used in constructing a custom `.env` file name.
   *
   * Specify any valid environment variable, such as `MYENVIRONMENT`, to provide
   * an alternative source for deriving the current `environment` value.
   */
  envKey?: string;

  /**
   * Name a file to use explicitly for the `.env` file.  If specified,
   * the `useEnv` option is ignored
   */
  useFile?: string;

  /**
   * Use an environment variable to locate the `.env` file.
   */
  useEnv?: {
    /**
     * Name of the folder, relative to the project root directory, containing
     * the `.env` file.
     *
     * Defaults to the project root directory.
     */
    folder?: string;
  };

  /**
   * Provide a function that builds a full path to the `.env` file.
   *
   * @param rootFolder root folder
   * @param environment environment
   * @returns full path to `.env` file
   */
  useFunction?: (rootFolder: string, environment: string) => string;

  /**
   * Should the ConfigManager allow extra variables in the `.env` file?
   * Defaults to false.
   */
  allowExtras?: boolean;

  /**
   * How should the ConfigManager handle errors found during validation
   * (e.g., missing required env vars, env vars that fail validation, other
   * configuration errors such as `.env` file not found)?
   *
   * Options:
   * - 'exit' - application/process exits (default)
   * - 'throw' - throw `invalidConfigurationError` with
   *   properties `missingKeys` and `validatinError` identifying the validation
   *   failures.  Useful for running tests, as it's easier to trap than exit.
   * - 'continue' - application bootstrapping continues; configuration is invalid,
   *   so any application state that depends on a valid configuration may fail
   */
  onError?: string;

  /**
   * If false, throws/exits on missing `.env` file
   * If true, proceeds to load from just the external environment.
   *
   */
  allowMissingEnvFile?: boolean;
}

```

