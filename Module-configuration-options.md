<h3>Table of Contents</h3>

  * [Options overview](#Options-overview)
  * [envKey option](#envkey-option)
  * [Methods for determining location of the <em>env</em> file](#methods-for-determining-location-of-the-env-file)
    * [useFile](#usefile)
    * [useEnv](#useenv)
    * [useFunction](#usefunction)
  * [Other module configuration options](#other-module-configuration-options)
    * [allowExtras](#allowextras)
    * [onError](#onerror)
    * [allowMissingEnvFile](#allowmissingenvfile)

### Options overview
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

#### useEnv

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

#### useFunction

The `useFunction` method takes a function with the following signature
> (rootFolder: string, environment: string) => string;

If using this method, you must supply a function that constructs and returns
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
the appropriate *`.env`* file for each environment.

This, in conjunction with the [*cascade*](How-it-works#how-dotenv-helps),
should allow you to manage deployment by simply switching out your *environment*
(e.g., possibly using a `.env` file in development, but external environment
variables in production).

### Other module configuration options

#### allowExtras
This optional boolean field determines whether the `ConfigManagerModule`
will allow *extra* variables (those not defined in the [schema](Schema))
in the *`.env`* file.
Defaults to false.  When true, will take the *exit action*
(see [onError](onError) below) if the *`.env`* file has variables **not**
declared in the schema.

This can be useful during rapid prototyping when you just want to quickly add
a new environment variable.  Note that, because there is no schema, the
*extra* variables will not be validated.

#### onError
This optional string field determines what happens when the
`ConfigManagerModule` encounters an error. You want to consider this carefully.
The default action is `exit`, which causes the process to exit (`process.exit(0)`).
This is the default because normally, if you have an invalid configuration,
the application is in an unknown state. Since typically you assume an application
is configured correctly, you probably want to avoid being in this unknown state.

You may also choose one of two other alternatives:
- `throw` - instead of exiting, your config service will throw an
`InvalidConfigurationError` error. This can be useful when running unit tests,
as it's easier to test for exceptions than process exits.  If the
configuration service fails due to failed variable [validations](Schemas#validation),
the `InvalidConfigurationError` will have two properties (`missingKeys` and
`validationErrors`) that you can inspect to determine the nature of the failure.
- `continue` - instead of exiting or throwing, the application will continue,
ignoring any configuration errors.  This mode is not recommended except for
testing/prototyping.

#### allowMissingEnvFile

If false (the default), the configuration service will take the *exit action*
if there is no *`.env`* file found.

If true, the configuration service will simply proceed to load using just the
external environment.

For example, if your policy is to **not** use *`.env`* files in production,
but only use external environment variables, you should set this option to
true.

In development, failure to resolve a *`.env`* file might be considered an error.