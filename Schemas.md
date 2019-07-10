
**NestjsConfigManager** is essentially a *schema-first* configuration module.
This means that in most use-cases, the configuration process revolves around
a *schema*.  A schema is a set of rules that govern:
- which environment variables are required
- for required environment variables, a set of `Joi` schema rules for validating
user-supplied values
- for optional environment variables, a default value

As described in the [Quick Start](https://github.com/johnbiundo/nestjs-config-manager#quick-start---read-this-first), you define your schema
in a sub-class derived from the `ConfigManager` class.  In that derived class,
you implement a required method called `provideConfigSpec`.  This method takes
no parameters, and returns a *schema*.

A *schema* is a simple JSON object made up of one key per environment variable
that you wish to validate, with each key having a value made up of a simple
object with two or three keys.  In other words, an entry for the *required*
environment variable `DB_HOST` would look like:

```typescript
DB_HOST: {
  validate: Joi.string(),
  required: true,
}
```

Where `validate` must be a valid
[joi schema](https://github.com/hapijs/joi/blob/v16.0.0-rc2/API.md),
and `required` is a boolean.

If `required` is `false`, you must provide a default value using the `default`
key.  For example:

```typescript
DB_PORT: {
  validate: Joi.number()
    .min(5000)
    .max(65535),
  required: false,
  default: 5432,
}
```

A complete *schema*, and the surrounding `provideConfigSpec()` method, might
look like:
```typescript
  provideConfigSpec() {
    return {
      DB_HOST: {
        validate: Joi.string(),
        required: true,
      },
      DB_USER: {
        validate: Joi.string(),
        required: true,
      },
      DB_PORT: {
        validate: Joi.number()
          .min(5000)
          .max(65535),
        required: false,
        default: 5432,
      },
      FIRST_NAME: {
        validate: Joi.string(),
        required: true,
      }
      PORT: {
        validate: Joi.number()
          .min(3000)
          .max(500),
        required: false,
        default: 3000,
      },
    };
  }
```

