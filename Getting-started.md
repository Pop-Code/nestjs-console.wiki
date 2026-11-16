# Getting started

In 3 steps, we create a cli with a command `users list`:

```
src/
├── app.module.ts   # imports ConsoleModule (step 1)
├── users.cli.ts    # the commands (step 2)
├── users.service.ts
└── console.ts      # the entry point of the cli (step 3)
```

## 1. Import the ConsoleModule

Import `ConsoleModule` in the module that declares your commands. It provides the `ConsoleService` and the `PromptService`.

```ts
// app.module.ts
import { Module } from '@nestjs/common';
import { ConsoleModule } from 'nestjs-console';
import { UsersCli } from './users.cli';
import { UsersService } from './users.service';

@Module({
    imports: [ConsoleModule],
    providers: [UsersService, UsersCli]
})
export class AppModule {}
```

## 2. Write a command

A command is a method of a provider. Decorate the class with `@Console()` and the method with `@Command()`.
The class is a normal NestJS provider: it injects your services.

```ts
// users.cli.ts
import { Command, Console } from 'nestjs-console';
import { UsersService } from './users.service';

@Console({ command: 'users', description: 'Manage the users' })
export class UsersCli {
    constructor(private readonly users: UsersService) {}

    @Command({ command: 'list', description: 'List the users' })
    list() {
        for (const user of this.users.findAll()) {
            console.log(`${user.id}\t${user.name}`);
        }
    }
}
```

```ts
// users.service.ts
import { Injectable } from '@nestjs/common';

@Injectable()
export class UsersService {
    findAll() {
        return [
            { id: 1, name: 'john' },
            { id: 2, name: 'jane' }
        ];
    }
}
```

## 3. Create the entry point

The entry point is a second `main.ts`, for the cli. It creates the application without the HTTP server.

```ts
// console.ts
import { BootstrapConsole } from 'nestjs-console';
import { AppModule } from './app.module';

new BootstrapConsole({
    module: AppModule,
    useDecorators: true, // find the @Console and @Command decorators
    cli: { name: 'my-cli' }
}).run();
```

`run()` starts the application, executes the command, then closes the application (the `onModuleDestroy` hooks run, so the database connections are closed).

## Run it

Build your project and run the entry point:

```bash
$ npm run build
$ node dist/console.js users list
1	john
2	jane

$ node dist/console.js --help
Usage: my-cli [options] [command]

Options:
  -h, --help      display help for command

Commands:
  users           Manage the users
  help [command]  display help for command
```

The help is generated from the commands and their descriptions. `my-cli users --help` shows the commands of the group.

## Next steps

-   [Running the cli](how-to-execute-the-cli): npm scripts, development mode, install it as an executable
-   [Commands with decorators](Using-decorators): more about groups of commands
-   [Arguments and options](Command-handler-signature): read values from the command line
-   [Parameter decorators and enhancers](Parameter-decorators-and-enhancers): validate the values with pipes
-   [Testing](Testing): test your commands
