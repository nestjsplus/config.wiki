## Tutorial
>npm install nestjs-config-manager
npm install joi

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
    }),
  ],
  providers: [ConfigService],
  exports: [ConfigService],
})
export class ConfigModule {}
```

```
// config/development.env
DB_USERNAME=john
DB_PASSWORD=mypassword
DB_NAME=mydb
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
    return `Hello ${this.userName}`;
  }
}
```
