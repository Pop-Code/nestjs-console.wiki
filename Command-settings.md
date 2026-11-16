# Command settings

The reference of the settings of the commands, the options and the arguments. They work with `@Command()`, `@Console()` and `ConsoleService.createCommand()`, and map to the [commander](https://github.com/tj/commander.js) features.

-   [Arguments](#arguments)
-   [Options](#options)
-   [Commands](#commands): [help](#help), [names](#names), [parsing](#parsing), [anything else](#anything-else)
-   [The root cli](#the-root-cli)
-   [Inherited settings](#inherited-settings)

## Arguments

Arguments are declared in `command` (`'copy <source> <destination>'`), or in `arguments` to add more settings. When both are used, `arguments` come after the ones of `command`.

| Setting        | Description                                                      |
| -------------- | ---------------------------------------------------------------- |
| `name`         | `<name>` (required), `[name]` (optional), `<names...>` (variadic) |
| `description`  | Displayed in the help                                            |
| `fn`           | Parse the value, eg `(value) => parseInt(value, 10)`             |
| `defaultValue` | The value when the argument is not passed                        |
| `choices`      | Only allow these values                                          |
| `prompt`       | Ask the value when it is missing, see [Prompts](Prompts)         |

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

```
$ my-cli deploy --help
Usage: my-cli deploy [options] <env> [instances]

Arguments:
  env          The environment (choices: "staging", "production")
  instances    The number of instances (default: 1)

$ my-cli deploy dev
error: command-argument value 'dev' is invalid for argument 'env'. Allowed choices are staging, production.
```

A commander `Argument` also works: `arguments: [new Argument('<env>').choices(['staging', 'production'])]`.

## Options

| Setting                   | Description                                                                   |
| ------------------------- | ----------------------------------------------------------------------------- |
| `flags`                   | eg `'-p, --port <port>'`, see [the syntax](Command-handler-signature#options) |
| `description`             | Displayed in the help                                                         |
| `fn`                      | Parse the value, eg `(value) => parseInt(value, 10)`                          |
| `defaultValue`            | The value when the option is not passed                                       |
| `defaultValueDescription` | Displayed in the help instead of the default value                            |
| `required`                | The option must be passed                                                     |
| `choices`                 | Only allow these values                                                       |
| `env`                     | Read the value from an environment variable when the option is not passed     |
| `conflicts`               | Options that cannot be used with this one                                     |
| `implies`                 | Values set on other options when this one is used, eg `{ logLevel: 'debug' }` |
| `preset`                  | The value when an optional value (`[value]`) is not passed                    |
| `hidden`                  | Hide the option from the help                                                 |
| `helpGroup`               | The heading of the group the option is listed in (commander >= 14)            |
| `prompt`                  | Ask the value when it is missing, see [Prompts](Prompts)                      |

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

```bash
my-cli serve                       # { port: 3000, logLevel: 'info' }
PORT=8080 my-cli serve --verbose   # { port: 8080, logLevel: 'debug', verbose: true }
my-cli serve --watch --production  # error: option '--watch' cannot be used with option '--production'
```

A commander `Option` also works: `options: [new Option('-p, --port <port>').env('PORT')]`.

## Commands

| Setting                    | Description                                                                         |
| -------------------------- | ----------------------------------------------------------------------------------- |
| `command`                  | The name and the arguments, eg `'copy <source> <destination>'`                      |
| `description`              | Displayed in the help                                                               |
| `summary`                  | A short description, displayed in the list of commands of the parent               |
| `usage`                    | Replace the usage line of the help                                                  |
| `alias`, `aliases`         | Other names of the command                                                          |
| `arguments`, `options`     | See above                                                                           |
| `hidden`                   | Hide the command from the help                                                      |
| `isDefault`                | Execute this command when the parent is called without a command                    |
| `helpGroup`                | The heading of the group the command is listed in (commander >= 14)                 |
| `helpText`                 | Texts added to the help: `{ beforeAll, before, after, afterAll }`                   |
| `showHelpAfterError`       | Display the help, or a message, after an error                                      |
| `showSuggestionAfterError` | Suggest similar commands and options after a typo (enabled by default)              |
| `allowUnknownOption`       | Accept options that are not declared                                                |
| `allowExcessArguments`     | Accept more arguments than declared (an error since commander 13)                   |
| `enablePositionalOptions`  | Only parse the options placed before the command                                    |
| `passThroughOptions`       | Pass the options placed after the arguments to the command (needs `enablePositionalOptions` on the parents) |
| `configure`                | A function that receives the commander command, for anything else                   |

### Help

```ts
@Console({ command: 'db', description: 'Database commands', showHelpAfterError: true })
export class DbCli {
    @Command({
        command: 'migrate',
        description: 'Run the migrations of the database, in order',
        summary: 'Run the migrations',
        helpText: { after: '\nExample:\n  my-cli db migrate --dry-run' },
        options: [{ flags: '--dry-run', description: 'Display the migrations without running them' }]
    })
    migrate() {}
}
```

```
$ my-cli db --help
Commands:
  migrate [options]  Run the migrations

$ my-cli db migrate --help
Usage: my-cli db migrate [options]

Run the migrations of the database, in order

Options:
  --dry-run   Display the migrations without running them
  -h, --help  display help for command

Example:
  my-cli db migrate --dry-run
```

### Names

```ts
@Console({ command: 'db' })
export class DbCli {
    // my-cli db migrate, my-cli db m, and my-cli db (the default command)
    @Command({ command: 'migrate', aliases: ['m'], isDefault: true })
    migrate() {}

    // works, but not listed in the help
    @Command({ command: 'reset', hidden: true })
    reset() {}
}
```

### Parsing

To pass the options of a command to another program (`my-cli exec ls -la`), enable the positional options on the root cli, and the pass through on the command:

```ts
new BootstrapConsole({ module: AppModule, useDecorators: true, cli: { enablePositionalOptions: true } }).run();
```

```ts
@Console()
export class ExecCli {
    @Command({ command: 'exec <cmd> [args...]', passThroughOptions: true })
    exec(cmd: string, args: string[]) {} // my-cli exec ls -la: cmd = 'ls', args = ['-la']
}
```

### Anything else

`configure` receives the commander `Command`, for the features without a setting:

```ts
@Command({
    command: 'reset',
    configure: (command) => command.addHelpText('before', 'Danger: this deletes all the data!\n')
})
reset() {}
```

## The root cli

Configure the root cli with the `cli` option of the bootstrap. It accepts the command settings above, and:

| Setting        | Description                                                                          |
| -------------- | ------------------------------------------------------------------------------------ |
| `name`         | The name displayed in the help (default: the name of the script)                     |
| `version`      | Add a `-V, --version` option, or `{ version, flags, description }`                   |
| `exitOverride` | Throw an error instead of exiting the process (always enabled by `run()`)            |
| `output`       | Where commander writes the help and the errors (`writeOut`, `writeErr`...)           |

```ts
new BootstrapConsole({
    module: AppModule,
    useDecorators: true,
    cli: {
        name: 'my-cli',
        version: '1.0.0',
        description: 'The cli of my application',
        options: [{ flags: '--verbose', description: 'Display more logs' }],
        showHelpAfterError: true
    }
}).run();
```

See [Bootstrap options](Bootstrap-options) for the other options of the bootstrap.

## Inherited settings

The settings of a command that change the behavior of commander (`exitOverride`, `output`, `showHelpAfterError`, `showSuggestionAfterError`, the help option...) are inherited by its sub commands, unless a sub command sets its own.
Set them once on the root cli to apply them to the whole cli.
