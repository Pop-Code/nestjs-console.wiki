# Prompts

Commands can ask questions in the terminal, in two ways:

-   [Ask the missing values](#ask-the-missing-values): add `prompt` to an option or an argument
-   [Ask questions in a command](#ask-questions-in-a-command): inject the `PromptService`

Nothing is asked when the terminal is not interactive (a script, a CI, a pipe), see [Non interactive terminals](#non-interactive-terminals).

## Ask the missing values

When an option or an argument with `prompt` is not passed, its value is asked:

```ts
@Command({
    command: 'create',
    arguments: [{ name: '<name>', description: 'The name of the user', prompt: true }],
    options: [
        { flags: '--role <role>', choices: ['admin', 'user'], defaultValue: 'user', prompt: 'Role?' },
        { flags: '--notify', description: 'Send an email?', prompt: true },
        { flags: '--password <password>', prompt: { message: 'Password?', password: true }, required: true }
    ]
})
create(name: string, options: { role: string; notify?: boolean; password: string }) {}
```

```
$ my-cli create
The name of the user john
Role?
  1) admin
  2) user
Answer: (user) 1
Send an email? (y/N) y
Password?

$ my-cli create john --role admin --password secret
Send an email? (y/N)
```

### The question

| `prompt`                              | The question                              |
| ------------------------------------- | ----------------------------------------- |
| `true`                                | the `description`, else the name (`--role`, `name`) |
| `'Role?'`                             | the string                                |
| `{ message: 'Password?', password: true }` | the message, the answer is hidden    |

### How the value is asked

| Option or argument                         | Asked with                                         |
| ------------------------------------------ | -------------------------------------------------- |
| with `choices`                             | a numbered list, answer with a number or a value   |
| without value (`--notify`)                 | yes/no                                             |
| negated (`--no-email`)                     | yes/no: do you want the negation?                  |
| with a value (`--name <name>`, `<name>`)   | a text                                             |
| variadic (`<tags...>`)                     | a text, the values separated by spaces             |

-   The default value is proposed as the answer (press enter to keep it)
-   The parser (`fn`) is applied to the answer
-   A value passed on the command line, or by an environment variable (`env`), is not asked
-   A prompted argument is optional on the command line: `[name]` in the help
-   The options of a group are asked before its commands

## Ask questions in a command

Inject the `PromptService` (provided by the `ConsoleModule`) in any provider:

```ts
import { Command, Console, PromptService } from 'nestjs-console';

@Console({ command: 'db' })
export class DbCli {
    constructor(private readonly prompt: PromptService) {}

    @Command({ command: 'drop' })
    async drop() {
        const env = await this.prompt.select('Environment?', ['staging', 'production']);
        if (!(await this.prompt.confirm(`Drop the database of ${env}?`))) {
            return;
        }
        await this.prompt.input('Type the name of the environment to confirm:', {
            validate: (answer) => answer === env || 'Wrong name'
        });
        const token = await this.prompt.password('Token?');
        // drop the database...
    }
}
```

```
$ my-cli db drop
Environment?
  1) staging
  2) production
Answer: 2
Drop the database of production? (y/N) y
Type the name of the environment to confirm: prod
Wrong name
Type the name of the environment to confirm: production
Token?
```

| Method                                  | Returns                                                            |
| --------------------------------------- | ------------------------------------------------------------------ |
| `input(message, { default, validate })` | The text typed. `validate` returns `true`, or the error to display |
| `confirm(message, default = false)`     | `true` or `false` (y, yes, n, no)                                  |
| `password(message, { validate })`       | The text typed, not displayed                                      |
| `select(message, choices, { default })` | One of the choices, chosen by number or by value                   |
| `isInteractive()`                       | `true` if questions can be asked                                   |

The question is asked again until `validate` returns `true`. Ctrl+C in a password cancels the command.

## Non interactive terminals

When the input is not a terminal (a script, a CI, `echo | my-cli`), nothing is asked:

-   A missing required value (`required: true`, `<name>`) fails like without prompt: `error: required option '--password <password>' not specified`
-   A missing optional value keeps its default value
-   The methods of the `PromptService` throw a `PromptError`. Check `isInteractive()` first to choose another behavior:

```ts
if (this.prompt.isInteractive() && !(await this.prompt.confirm('Continue?'))) {
    return;
}
```

## Streams and tests

The questions are written to **stderr**, so the output of the command can be piped (`my-cli users list | grep john` still asks the questions).

The bootstrap `prompt` option changes the streams, or forces the interactive mode:

```ts
new BootstrapConsole({
    module: AppModule,
    useDecorators: true,
    prompt: { input: process.stdin, output: process.stderr, interactive: true }
}).run();
```

In tests, pass the answers to `runCommand()`, one per question. The questions are returned in `prompts`:

```ts
const result = await runCommand(['create'], {
    module: AppModule,
    useDecorators: true,
    answers: ['john', '1', 'y', 'secret']
});
expect(result.prompts).toContain('Role?');
expect(result.data).toEqual(/* ... */);
```

See [Testing](Testing).
