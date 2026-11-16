# Commands with decorators

Decorate a provider with `@Console()` and its methods with `@Command()`. When the bootstrap has `useDecorators: true`, the providers are scanned and each `@Command` method becomes a command.

The class must be a provider of a module of your application (in `providers`), like any NestJS service.

## Commands at the root

`@Console()` without a name registers the commands at the root of the cli:

```ts
import { Command, Console } from 'nestjs-console';

@Console()
export class AppCli {
    @Command({ command: 'hello <name>', description: 'Say hello' })
    hello(name: string) {
        console.log(`Hello ${name}`);
    }

    @Command({ command: 'sync', description: 'Synchronize the data' })
    async sync() {
        // a command can be async, the cli waits for it
        await this.syncService.run();
    }
}
```

```bash
$ my-cli hello john
Hello john
$ my-cli sync
```

## Groups of commands

Give a name to `@Console()` to group its commands under a parent command (like `git remote add`):

```ts
@Console({ command: 'users', description: 'Manage the users' })
export class UsersCli {
    @Command({ command: 'list', description: 'List the users' })
    list() {}

    @Command({ command: 'show <id>', description: 'Show a user' })
    show(id: string) {}
}
```

```bash
$ my-cli users --help
Usage: my-cli users [options] [command]

Manage the users

Options:
  -h, --help      display help for command

Commands:
  list            List the users
  show <id>       Show a user
  help [command]  display help for command
```

A group cannot have arguments (`users <id>`), only options. Its options are [global options](Command-handler-signature#global-options) for its commands.

## Split a group in several classes

Classes with the same `command` add their commands to the same group:

```ts
@Console({ command: 'users', description: 'Manage the users' })
export class UsersCli {
    @Command({ command: 'list' })
    list() {}
}

@Console({ command: 'users' })
export class UsersImportCli {
    @Command({ command: 'import <file>' })
    import(file: string) {}
}
```

`my-cli users list` and `my-cli users import data.csv` are both available. Set the `description` and the other settings of the group on one of the classes.

## Nested groups

Separate the names with a dot to create a group in a group:

```ts
@Console({ command: 'db', description: 'Database commands' })
export class DbCli {
    @Command({ command: 'migrate' })
    migrate() {}
}

@Console({ command: 'db.seed', description: 'Fill the database' })
export class DbSeedCli {
    @Command({ command: 'users' })
    users() {}

    @Command({ command: 'products' })
    products() {}
}
```

```bash
$ my-cli db migrate
$ my-cli db seed users
$ my-cli db seed products
```

The parent groups are created when they are not declared (here `db` would be created even without `DbCli`).

## Inheritance

Commands of parent classes are registered too. Use it to share commands between groups:

```ts
abstract class CrudCli {
    @Command({ command: 'list' })
    list() {}
}

@Console({ command: 'users' })
export class UsersCli extends CrudCli {}

@Console({ command: 'products' })
export class ProductsCli extends CrudCli {}
```

## Scan only some modules

By default all the modules of the application are scanned. To scan only some of them, use `includeModules`:

```ts
new BootstrapConsole({
    module: AppModule,
    useDecorators: true,
    includeModules: [UsersModule, DbModule]
}).run();
```

## Next

-   [Arguments and options](Command-handler-signature): what the method receives
-   [Command settings](Command-settings): aliases, hidden commands, default command, help texts...
-   [Commands with the ConsoleService](Using-the-ConsoleService): create commands from code
