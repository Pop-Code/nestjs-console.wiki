# Arguments and options

## What the handler receives

A command handler receives, in this order:

1. one parameter per **argument** of the command
2. the **options** of the command (an object)
3. the commander **command** (to read the global options, the help...)

```ts
@Command({
    command: 'copy <source> <destination>',
    options: [{ flags: '-f, --force', description: 'Overwrite the destination' }]
})
copy(source: string, destination: string, options: { force?: boolean }, command: commander.Command) {}
```

```bash
my-cli copy a.txt b.txt --force
# source = 'a.txt', destination = 'b.txt', options = { force: true }
```

The value returned by the handler (or by its promise) is the `data` returned by `run()` and `boot()`.

Prefer named parameters? Use `@Arg('source')`, `@Opt('force')` and `@Cmd()`, see [Parameter decorators](Parameter-decorators-and-enhancers).

## Arguments

| Syntax         | Meaning                                   | Value                       |
| -------------- | ----------------------------------------- | --------------------------- |
| `<name>`       | required                                  | a string                    |
| `[name]`       | optional                                  | a string or `undefined`     |
| `<names...>`   | one or more, must be the last argument    | an array of strings         |
| `[names...]`   | zero or more, must be the last argument   | an array (empty when none)  |

```ts
@Command({ command: 'deploy <service> [version] [regions...]' })
deploy(service: string, version: string | undefined, regions: string[]) {}
```

```bash
my-cli deploy api                # service = 'api', version = undefined, regions = []
my-cli deploy api 1.2 eu us      # service = 'api', version = '1.2', regions = ['eu', 'us']
my-cli deploy                    # error: missing required argument 'service'
```

Add a description, a parser, a default value or choices with the `arguments` setting, see [Command settings](Command-settings#arguments).

## Options

An option is declared with its `flags`: a short flag, a long flag, and its value.

| Flags                       | Usage                      | Value                                       |
| --------------------------- | -------------------------- | ------------------------------------------- |
| `-f, --force`               | `--force` or `-f`          | `true`, or `undefined` when not passed      |
| `--no-color`                | `--no-color`               | `color` is `true` by default, `false` when passed |
| `-p, --port <port>`         | `--port 80` or `-p 80`     | a string, the value is required             |
| `-l, --log [level]`         | `--log` or `--log debug`   | `true` without value, else the string       |
| `-t, --tags <tags...>`      | `--tags a b c`             | an array of strings                         |

The name of the value is the long flag in camel case: `--dry-run` is `options.dryRun`.

By default an option is not required. Set `required: true` to require it:

```ts
@Command({
    command: 'serve',
    options: [
        { flags: '-p, --port <port>', description: 'The port', defaultValue: '3000' },
        { flags: '-H, --host <host>', description: 'The host', required: true },
        { flags: '--dry-run', description: 'Do not start the server' }
    ]
})
serve(options: { port: string; host: string; dryRun?: boolean }) {}
```

```bash
my-cli serve -H localhost             # { port: '3000', host: 'localhost' }
my-cli serve -H localhost -p 8080     # { port: '8080', host: 'localhost' }
my-cli serve                          # error: required option '-H, --host <host>' not specified
```

Values are strings. To get a number, parse it with `fn` (`fn: (value) => parseInt(value, 10)`), use a [pipe](Parameter-decorators-and-enhancers), or a [typed option](Typed-options).
See [Command settings](Command-settings#options) for the other settings (`choices`, `env`, `conflicts`...).

## Global options

Options declared on a group are available for all its commands. They are passed before or after the command:

```ts
@Console({
    command: 'deploy',
    options: [{ flags: '-e, --env <env>', description: 'The environment', defaultValue: 'staging' }]
})
export class DeployCli {
    @Command({ command: 'run <service>', options: [{ flags: '-f, --force' }] })
    run(service: string, options: { force?: boolean }, command: commander.Command) {
        const { env } = command.parent!.opts(); // the options of the group
        const all = command.optsWithGlobals(); // { force, env, and the options of the root cli }
    }
}
```

```bash
my-cli deploy -e production run api --force
my-cli deploy run api --force -e production
```

### Options of the whole cli

Declare the options of the root cli with the `cli` option of the bootstrap:

```ts
new BootstrapConsole({
    module: AppModule,
    useDecorators: true,
    cli: {
        options: [{ flags: '--verbose', description: 'Display more logs' }]
    }
}).run();
```

```ts
@Command({ command: 'sync' })
sync(options: object, command: commander.Command) {
    const { verbose } = command.optsWithGlobals();
}
```

```bash
my-cli --verbose sync
my-cli sync --verbose
```

You can also add them from code: `consoleService.getRootCli().option('--verbose')`.

Next: [Command settings](Command-settings)
