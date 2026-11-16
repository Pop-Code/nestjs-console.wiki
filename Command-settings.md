Since v12.0.0, commands (`@Command`, `@Console` and `ConsoleService.createCommand`) support the settings of [commander](https://github.com/tj/commander.js).

## Arguments

Arguments are declared in the `command` (`'copy <source> <destination>'`), or with `arguments` to add a description, a parser, a default value or choices.
Both can be used, `arguments` are added after the ones of `command`.

```ts
@Command({
    command: 'deploy',
    arguments: [
        { name: '<env>', description: 'The environment', choices: ['staging', 'production'] },
        { name: '[instances]', description: 'The number of instances', fn: (v) => parseInt(v, 10), defaultValue: 1 }
    ]
})
deploy(env: string, instances: number) {}
```

Arguments also accept `prompt`, see [Prompts](https://github.com/Pop-Code/nestjs-console/wiki/Prompts).

A commander `Argument` can be used instead: `new Argument('<env>').choices(['staging', 'production'])`.

## Options

| Setting                   | Description                                                                    |
| ------------------------- | ------------------------------------------------------------------------------ |
| `flags`                   | eg `'-p, --port <port>'`                                                       |
| `description`             | Displayed in the help                                                          |
| `fn`                      | Parse the value, eg `(value) => parseInt(value, 10)`                           |
| `defaultValue`            | The default value                                                              |
| `defaultValueDescription` | Displayed in the help instead of the default value                             |
| `required`                | The option must be passed                                                      |
| `choices`                 | Only allow these values                                                        |
| `env`                     | Read the value from an environment variable when the option is not passed      |
| `conflicts`               | Options that cannot be used with this one                                      |
| `implies`                 | Values set on other options when this one is used, eg `{ logLevel: 'debug' }`   |
| `preset`                  | The value when the option is passed without its optional value (`[value]`)     |
| `hidden`                  | Hide the option from the help                                                  |
| `helpGroup`               | The heading of the group the option is listed in (commander >= 14)             |
| `prompt`                  | Ask the value when it is missing, see [Prompts](https://github.com/Pop-Code/nestjs-console/wiki/Prompts) |

```ts
@Command({
    command: 'serve',
    options: [
        { flags: '-p, --port <port>', fn: (v) => parseInt(v, 10), defaultValue: 3000, env: 'PORT' },
        { flags: '--log-level <level>', choices: ['debug', 'info', 'error'], defaultValue: 'info' },
        { flags: '--verbose', implies: { logLevel: 'debug' } },
        { flags: '--watch', conflicts: 'production' },
        { flags: '--production' }
    ]
})
serve(options: { port: number; logLevel: string; verbose?: boolean; watch?: boolean; production?: boolean }) {}
```

A commander `Option` can be used instead: `new Option('-p, --port <port>').env('PORT')`.

## Commands

| Setting                    | Description                                                                                           |
| -------------------------- | ----------------------------------------------------------------------------------------------------- |
| `command`                  | The name and the arguments, eg `'copy <source> <destination>'`                                        |
| `description`              | Displayed in the help                                                                                 |
| `summary`                  | A short description, displayed in the list of commands of the parent                                  |
| `usage`                    | Replace the usage displayed in the help                                                               |
| `alias`, `aliases`         | Other names of the command                                                                            |
| `arguments`, `options`     | See above                                                                                             |
| `hidden`                   | Hide the command from the help                                                                        |
| `isDefault`                | Execute this command when the parent is called without a sub command                                  |
| `helpGroup`                | The heading of the group the command is listed in (commander >= 14)                                   |
| `helpText`                 | Texts added to the help, eg `{ after: '\nExample: my-cli deploy staging' }` (`beforeAll`, `before`, `after`, `afterAll`) |
| `allowUnknownOption`       | Accept options that are not declared                                                                  |
| `allowExcessArguments`     | Accept more arguments than declared (an error since commander 13)                                     |
| `enablePositionalOptions`  | Only parse the options placed before the sub command                                                  |
| `passThroughOptions`       | Pass the options placed after the arguments to the command (all the parents must use `enablePositionalOptions`) |
| `showHelpAfterError`       | Display the help, or a message, after an error                                                        |
| `showSuggestionAfterError` | Suggest similar commands and options after an error (enabled by default)                              |
| `configure`                | A function that receives the commander command, for anything else                                     |

```ts
@Console({ command: 'db', description: 'Database commands', showHelpAfterError: true })
export class DbCli {
    @Command({ command: 'migrate', isDefault: true, helpText: { after: '\nExample: my-cli db migrate --dry-run' } })
    migrate() {}

    @Command({ command: 'reset', hidden: true, configure: (command) => command.addHelpText('before', 'Danger!') })
    reset() {}
}
```

## The root cli

The root cli is configured with the `cli` option of the bootstrap: `name`, `version`, `description`, global `options`, the help settings above, `exitOverride` and `output` (the commander output configuration).

The settings of a command (`exitOverride()`, `configureOutput()`, `showHelpAfterError()`, the help option...) are inherited by its sub commands, unless a sub command sets its own.
