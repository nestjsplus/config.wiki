## API

The public API for the `ConfigManager`, which is inherited by the *ConfigService*
(name it whatever you want) that you implement, has only two methods.

### Get method

The `ConfigManager` builds a hash of the environment variables it parses,
cascades and validates.  This (private to the `ConfigManager`) hash ends
up looking something like this:
```typescript
  {
    'DB_HOST': 'localhost',
    'DB_USER': 'devdbuser',
    'DB_PASS': 'devdbpass',
    'DB_PORT': 3278
  }
```

The `ConfigManager` (and therefore your *ConfigService*) provides a type-safe
`get<T>()` method to get a value from the hash. Use it like this:

```typescript
import { Injectable } from '@nestjs/common';
import { ConfigService } from './modules/config/config.service';

@Injectable()
export class AppService {
  private readonly DB_HOST: string;
  private readonly DB_USER: string;
  private readonly DB_PASS: string;
  private readonly DB_PORT: number;
  constructor(private readonly configService: ConfigService) {
    this.DB_HOST = configService.get<string>('DB_HOST');
    this.DB_USER = configService.get<string>('DB_USER');
    this.DB_PASS = configService.get<string>('DB_PASS');
    this.DB_PORT = configService.get<number>('DB_PORT');
  }
}
```

### Adding custom getters

You may want to add custom methods to your *ConfigService* to make it easier to
integrate with other parts of your application.

#### Using the **NestjsConfigManager** with Nest Dynamic Modules

As a convenience, you may want to provide methods that return composed objects
representing configuration options for services like *database services* and other
dynamically configured modules.

For example, consider this example of **TypeORM** module registration from the
[Nest documentation](https://docs.nestjs.com/techniques/database#async-configuration):
```typescript
TypeOrmModule.forRootAsync({
  imports: [ConfigModule],
  useFactory: async (configService: ConfigService) => ({
    type: 'mysql',
    host: configService.getString('HOST'),
    port: configService.getString('PORT'),
    username: configService.getString('USERNAME'),
    password: configService.getString('PASSWORD'),
    database: configService.getString('DATABASE'),
    entities: [__dirname + '/**/*.entity{.ts,.js}'],
    synchronize: true,
  }),
  inject: [ConfigService],
});
```

Alternatively, you could implement a `getTypeOrmConfig()` method in your *ConfigService*
(shown below), and simplify the module registration to:

```typescript
TypeOrmModule.forRootAsync({
  imports: [ConfigModule],
  useFactory: async (configService: ConfigService) =>
    configService.getTypeOrmConfig(),
  inject: [ConfigService],
});
```

Your *ConfigService* to implement this would look like:
```typescript
// src/config/config.service.ts
import { Injectable } from '@nestjs/common';
import { ConfigManager } from 'nestjs-config-manager';
import * as Joi from 'joi';

@Injectable()
export class ConfigService extends ConfigManager {
  provideConfigSpec() {
    return {
      DB_HOST: {
        validate: Joi.string(),
        required: false,
        default: 'localhost',
      },
      DB_PORT: {
        validate: Joi.number()
          .min(5000)
          .max(65535),
        required: false,
        default: 5432,
      },
      DB_USERNAME: {
        validate: Joi.string(),
        required: true,
      },
      DB_PASSWORD: {
        validate: Joi.string(),
        required: true,
      }
      DB_NAME: {
        validate: Joi.string(),
        required: true,
      },
    };
  }

  getTypeOrmConfig() {
    return {
      type: 'mysql',
      host: this.get('DB_HOST'),
      port: this.get('DB_PORT),
      username: this.get('DB_USERNAME'),
      password: this.get('DB_PASSWORD'),
      database: this.get('DB_NAME'),
      entities: [__dirname + '/**/*.entity{.ts,.js}'],
      synchronize: true,
    }
  }
}
```

#### Namespaced environment variables

You can also create a namespaced API to your environment variables.
```typescript
// src/config/config.service.ts
import { Injectable } from '@nestjs/common';
import { ConfigManager } from 'nestjs-config-manager';
import * as Joi from 'joi';

@Injectable()
export class ConfigService extends ConfigManager {
  provideConfigSpec() {
    return {
      DB_HOST: {
        validate: Joi.string(),
        required: false,
        default: 'localhost',
      },
      DB_PORT: {
        validate: Joi.number()
          .min(5000)
          .max(65535),
        required: false,
        default: 5432,
      },
      DB_USERNAME: {
        validate: Joi.string(),
        required: true,
      },
      DB_PASSWORD: {
        validate: Joi.string(),
        required: true,
      }
      DB_NAME: {
        validate: Joi.string(),
        required: true,
      },
    };
  }

  getDB() {
    return {
      HOST: this.get('DB_HOST'),
      PORT: this.get('DB_PORT),
      USERNAME: this.get('DB_USERNAME'),
      PASSWORD: this.get('DB_PASSWORD'),
      DATABASE: this.get('DB_NAME'),
    }
  }
}
```
To use this, you could write:

```typescript
  const DB = configService.getDB();
  console.log(`DB Name = ${DB.DATABASE}`);
  // alternatively
  console.log(`DB NAME = ${getDB().DATABASE}`);
```

### Trace method