Since v11.1.0, commands can ask questions in the terminal.

## Ask the missing values

Add `prompt` to an option or an argument: when it is not passed and the terminal is interactive, the value is asked.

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
```

-   `prompt: true` asks the description of the option or argument, a string is the question, `{ message, password: true }` hides the answer
-   Options with `choices` are asked with a list, options without value (`--notify`) with yes/no, a negated option (`--no-email`) asks if the negation is wanted
-   A value with a default value is asked with the default value as answer, a value passed on the command line or with an environment variable is not asked
-   The parser of the option or argument (`fn`) is applied to the answer
-   A prompted argument is optional on the command line (`[name]` in the help)
-   The options of a group are asked before its sub commands

When the terminal is not interactive (eg in a script or a CI), nothing is asked: a missing required option (`required: true`) or argument (`<name>`) fails like without prompt.

## Ask questions in a command

Inject the `PromptService`:

```ts
import { Command, Console, PromptService } from 'nestjs-console';

@Console()
export class DbCli {
    constructor(private readonly prompt: PromptService) {}

    @Command({ command: 'drop' })
    async drop() {
        if (!(await this.prompt.confirm('Drop the database?'))) {
            return;
        }
        const name = await this.prompt.input('Name of the database to confirm:', {
            validate: (answer) => answer === 'production' || 'Wrong name'
        });
        const env = await this.prompt.select('Environment?', ['staging', 'production']);
        const token = await this.prompt.password('Token?');
    }
}
```

| Method                                  | Returns                                                          |
| --------------------------------------- | ---------------------------------------------------------------- |
| `input(message, { default, validate })` | The text typed, `validate` returns true or the error to display   |
| `confirm(message, default = false)`     | true or false (y/yes, n/no)                                       |
| `password(message, { validate })`       | The text typed, not displayed                                    |
| `select(message, choices, { default })` | One of the choices, chosen by number or by value                 |
| `isInteractive()`                       | true if the input is a terminal                                  |

The questions are written to stderr, so the output of the command can be piped. When the input is not interactive, the methods throw a `PromptError`.

## Streams and tests

The bootstrap `prompt` option changes the streams: `{ input, output, interactive }`.

With `runCommand()`, pass the answers, one per question. The questions are returned in `prompts`:

```ts
const result = await runCommand(['create'], { module: AppModule, useDecorators: true, answers: ['john', '1', 'y', 'secret'] });
expect(result.prompts).toContain('Role?');
```
