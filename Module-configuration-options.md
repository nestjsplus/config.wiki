## Module Configuration Options

The nestjs-config-manager is a dynamic module, which means that you can pass it
an optional options object (of type `ConfigOptions`) when you *register* it.
`ConfigOptions` is defined as follows:

```typescript
interface ConfigOptions {
  envKey?: string;
  useFile?: string;
  useEnv?: {
    folder?: string;
  };
  useFunction?: (rootFolder: string, environment: string) => string;
  allowExtras?: boolean;
  allowMissingEnvFile?: boolean;
}
```

### envKey option

The `envKey` option takes a string naming the environment variable that is used
to determine the current *environment*.

The term *environment* corresponds to the
conventional use of the environment variable `NODE_ENV` to designate whether a
particular runtime environment is something like `production` or `development`.
As mentioned, this is a convention, and developers often extend the set of
possible values to model other environments like `staging`, etc.

The default value for `envKey` is `NODE_ENV`, following the above convention.
However, you may choose any environment variable to model your runtime
environment.  For example, you may choose to use the environment variable
`ENVIRONMENT`, in which case you would:
- first, ensure that this value is set to the proper value (such as
`development`, `test` or `production`).
- register this with the `ConfigManagerModule` using the `useEnv` option.

Note that `envKey` is useful with either the `useEnv` or `useFunction` methods
of determining the location of the *`.env`* file, but is ignored for the
`useFile` method.

### Methods for determining location of the *env* file
There are three mutually exclusive options for determining the location of the
*`.env`* file.  Choose one of these.  For each, the concept of *root folder* is
important.  The `ConfigManagerModule` determines the root folder as either:
- the project root directory (this applies to running in development mode)
- the *current working directory* - if it cannot determine the project root
directory, it will use the current working directory (`process.cwd()`), which
is the directory where the `node` command was invoked.

#### useFile

With `useFile` you supply a path and filename relative to the *root* folder.
`envKey` is ignored.

### useEnv

With `useEnv`, the `ConfigManagerModule` uses the environment variable specified
in `envKey` (or `NODE_ENV` if `envKey`is omitted) to build the name of the
*`.env`* file.  It does so by prepending the value of the `envKey` with the
string `.env`.  For example, if the `envKey` is `NODE_ENV`, and its current
value is `production`, the filename portion of the *`.env`* file that it will
look for is
> production.env

`useEnv` has a sub-option (`folder`) that specifies the path, relative to the
*root path*, in which the `ConfigManagerModule` will look for the *`.env`* file.
If omitted, the *root path* folder will be used.

```typescript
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
### Working with ConfigOptions

A few more details about `ConfigOptios`:

- The `envKey` is useful for both the `useEnv` and `useFunction` methods, but is
ignored for the `useFile` method
- Choose **only one** of the `useFile`, `useEnv`, or `useFunction` methods.

### The useFunction method

The `useFunction` method takes a function with the following signature
>(rootFolder: string, environment: string) => string;

If using this method, you should supply a function that constructs and returns
the appropriate **full file path** (an absolute file path, based on the
`rootFolder` value, including a filename).  For example, take a look at the
`configResolver` function below:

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
>`/app/config/production.env`

On the other hand, if the app is running in development and the project root
folder is `/home/john/myapp`, and `NODE_ENV` is set to `development`, it will
look for the file
>`/home/john/myapp/config/development.env`

With this mechanism, you can **both** preserve the relative location of the
env file (it's in the `/config` sub-folder which in turn is is within the
*root folder*) **and** dynamically
determine the name of the file (e.g., vary it from `development` to `production`).
In other words, the function you supply delivers a mapping that supplies
the appropriate *`.env` file for each environment.

This, in conjunction with the [*cascade*](How-it-works#how-dotenv-helps),
should allow you to manage deployment by simply switching out your *environment*
(e.g., possibly using a `.env` file in development, but external environment
variables in production).