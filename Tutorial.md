## Tutorial
>npm install nestjs-config-manager
npm install @hapi/joi

>nest g mo config

>nest g s config

```typescript
// src/config/config.module.ts
import { Module, Global } from '@nestjs/common';
import { ConfigService } from './config.service';
import { ConfigManagerModule } from 'nestjs-config-manager';

@Global()
@Module({
  imports: [
    ConfigManagerModule.register({
      useFile: 'config/development.env',
      allowExtras: true,
    }),
  ],
  providers: [ConfigService],
  exports: [ConfigService],
})
export class ConfigModule {}
```

```typescript
// src/config/config.service.ts
import { Injectable } from '@nestjs/common';
import { ConfigManager } from 'nestjs-config-manager';
import * as Joi from '@hapi/joi';

@Injectable()
export class ConfigService extends ConfigManager {
  provideConfigSpec() {
    return {
      DB_HOST: {
        validate: Joi.string(),
        default: 'localhost',
      },
      DB_PORT: {
        validate: Joi.number()
          .min(5000)
          .max(65535),
        default: 5432,
      },
      DB_USERNAME: {
        validate: Joi.string(),
        required: true,
      },
      DB_PASSWORD: {
        validate: Joi.string(),
        required: true,
      },
      DB_NAME: {
        validate: Joi.string(),
        required: true,
      },
    };
  }
}
```

```
// config/development.env
DB_USERNAME=john
DB_PASSWORD=mypassword
DB_NAME=mydb
EXTRA=some-extra-data
```

```typescript
// src/app.service.ts
import { Injectable } from '@nestjs/common';
import { ConfigService } from './config/config.service';

@Injectable()
export class AppService {
  private userName: string;

  constructor(private readonly configService: ConfigService) {
    this.userName = configService.get<string>('DB_USERNAME');
  }

  getHello(): string {
    console.log(this.configService.trace());
    return `Hello ${this.userName}`;
  }
}
```

add dockerfile
add .dockerignore

install cross-env

*for phusion only...*
create docker-bin and node.sh. notice about CRLF.

add package.json build scripts

note that when running the first time, it fails looking
for `development.env`

change settings:
```typescript
// src/cofnig/config.module.ts
// src/config/config.module.ts
import { Module, Global } from '@nestjs/common';
import { ConfigService } from './config.service';
import { ConfigManagerModule } from 'nestjs-config-manager';

@Global()
@Module({
  imports: [
    ConfigManagerModule.register({
      // useFile: 'config/development.env',
      useEnv: true,
      allowExtras: true,
    }),
  ],
  providers: [ConfigService],
  exports: [ConfigService],
})
export class ConfigModule {}
```

Need to rebuild docker image.
Run it.
Browse to localhost:3000

Does it still run locally?


