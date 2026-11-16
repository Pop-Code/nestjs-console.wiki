# Errors, exit codes and output

## Exit codes

With `run()`, the process ends with:

| Exit code | When                                                                                             |
| --------- | ------------------------------------------------------------------------------------------------ |
| `0`       | The command succeeded, or `--help` / `--version` was displayed                                   |
| `1`       | The command threw an error, or rejected                                                          |
| commander's | An error of commander: unknown command, missing argument, invalid choice... (usually `1`)      |

`run()` sets `process.exitCode`, it does not call `process.exit()`: the application is closed first, then Node exits when nothing is running. Use the exit code in your scripts:

```bash
my-cli users import data.csv || echo "The import failed"
```

## Errors

Throw an error to make a command fail:

```ts
@Command({ command: 'show <id>' })
show(id: string) {
    const user = this.users.find(Number(id));
    if (!user) {
        throw new Error(`User ${id} not found`);
    }
    console.log(user.name);
}
```

```
$ my-cli users show 9
Error: User 9 not found
    at UsersCli.show (dist/users.cli.js:25:19)
    ...
$ echo $?
1
```

-   **Errors of your commands** are displayed with their stack on stderr.
-   **Errors of commander** (`error: unknown command 'nope'`, `error: missing required argument 'id'`) are displayed by commander, without stack. Add `showHelpAfterError: true` to the [settings](Command-settings#help) to also display the help.

### Display a clean message

To display a message without stack, catch the errors with an [exception filter](Parameter-decorators-and-enhancers#exception-filters):

```ts
import { ArgumentsHost, Catch, ExceptionFilter } from '@nestjs/common';

@Catch()
export class CliErrorFilter implements ExceptionFilter {
    catch(error: Error, host: ArgumentsHost) {
        console.error(`error: ${error.message}`);
        process.exitCode = 1;
        return { error: error.message }; // return a value: the error is handled
    }
}

@Console({ command: 'users' })
@UseFilters(CliErrorFilter)
export class UsersCli {}
```

```
$ my-cli users show 9
error: User 9 not found
```

A filter must return a truthy value (an object, `true`...): when it returns `undefined` (or `false`, `null` before NestJS 12), NestJS logs the error and throws it again. The value returned by the filter is the `data` of the command.

Or throw a commander error, displayed as is: `command.error('User not found', { exitCode: 2 })` (with `@Cmd() command`, or the last parameter of the handler).

## Output

Write the results of your commands to **stdout** (`console.log`, `process.stdout.write`), and the logs and messages to **stderr** (`console.error`). The output can then be piped:

```bash
my-cli users list --json | jq '.[].name'
```

The [prompts](Prompts) write their questions to stderr for the same reason.

The value returned by a command is not printed. It is returned by `run()` and `boot()` (`data`), and by `runCommand()` in [tests](Testing).

## Logs

Only the errors of NestJS are logged by default. To see the logs of the application (and your `Logger` calls), set the levels:

```ts
new BootstrapConsole({
    module: AppModule,
    useDecorators: true,
    contextOptions: { logger: ['error', 'warn', 'log'] }
}).run();
```

To choose from the command line, read an environment variable: `logger: process.env.DEBUG ? ['error', 'warn', 'log', 'debug'] : ['error']`.

## Without run()

`boot()` rejects with the error of the command, and lets commander exit the process on its own errors. See [Bootstrap options](Bootstrap-options#init-and-boot).
