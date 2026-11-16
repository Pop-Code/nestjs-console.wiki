# Commands with the ConsoleService

The `ConsoleService` creates commands from code. Use it when the commands are only known at runtime (eg one command per plugin or per entity), or when you prefer to declare them without decorators.

Both ways can be used in the same cli.

## Example

We create the commands `list <directory>`, `new file <name>` and `new directory <name>`:

```
my-cli
├── list <directory>
└── new
    ├── file <name>
    └── directory <name>
```

```ts
import { Injectable } from '@nestjs/common';
import { ConsoleService } from 'nestjs-console';

@Injectable()
export class FilesService {
    constructor(private readonly consoleService: ConsoleService) {
        const cli = this.consoleService.getRootCli();

        // my-cli list <directory>
        this.consoleService.createCommand(
            { command: 'list <directory>', description: 'List a directory' },
            this.list,
            cli
        );

        // my-cli new: a group of commands
        const group = this.consoleService.createGroupCommand({ command: 'new', description: 'Create an item' }, cli);

        // my-cli new file <name>
        this.consoleService.createCommand({ command: 'file <name>', description: 'Create a file' }, this.createFile, group);

        // my-cli new directory <name>
        this.consoleService.createCommand(
            { command: 'directory <name>', description: 'Create a directory' },
            this.createDirectory,
            group
        );
    }

    // arrow functions keep "this"
    list = (directory: string) => {
        console.log(`Listing ${directory}`);
    };

    createFile = (name: string) => {
        console.log(`Creating the file ${name}`);
    };

    createDirectory = (name: string) => {
        console.log(`Creating the directory ${name}`);
    };
}
```

The service must be a provider of a module that imports `ConsoleModule`.

## Methods

| Method                                         | Description                                                                         |
| ---------------------------------------------- | ----------------------------------------------------------------------------------- |
| `getRootCli()`                                 | The root command of the cli (a commander `Command`)                                 |
| `getCli(name?)`                                | A group by its full name (`'db.seed'`), or the root cli without name                |
| `createCommand(settings, handler, parent)`     | Create a command. Returns the commander `Command`                                   |
| `createGroupCommand(settings, parent)`         | Create a group of commands. Returns the commander `Command`                         |
| `createOption(definition)`, `createArgument()` | Create a commander `Option` or `Argument` from the [settings](Command-settings)     |
| `getContainer()`                               | The NestJS application, eg to get a provider with `getContainer().get(MyService)`   |
| `getPrompt()`                                  | The [PromptService](Prompts#ask-questions-in-a-command)                             |

`settings` accepts all the [command settings](Command-settings) (`options`, `arguments`, `aliases`...).

## Handlers

The handler receives the same values as a decorated method: the arguments, the options and the commander command (see [Arguments and options](Command-handler-signature)).

Use an arrow function or `bind(this)` so `this` is your service:

```ts
this.consoleService.createCommand({ command: 'list' }, this.list.bind(this), cli);
```

[Parameter decorators and enhancers](Parameter-decorators-and-enhancers) only work with decorated commands.

## Commands created at runtime

```ts
@Injectable()
export class EntitiesCli {
    constructor(consoleService: ConsoleService, entities: EntitiesRegistry) {
        const group = consoleService.createGroupCommand({ command: 'export' }, consoleService.getRootCli());
        for (const entity of entities.all()) {
            consoleService.createCommand(
                { command: entity.name, description: `Export the ${entity.name}` },
                () => entity.export(),
                group
            );
        }
    }
}
```

Next: [Arguments and options](Command-handler-signature)
