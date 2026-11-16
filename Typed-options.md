# Typed options

Declare the options of a command on a class with `@ConsoleOption()`. The class gives the type of the options, generates their flags, and can be validated.

## Example

```ts
import { ValidationPipe } from '@nestjs/common';
import { IsInt, Max } from 'class-validator';
import { Command, Console, ConsoleOption, Opt } from 'nestjs-console';

export class DeployOptions {
    @ConsoleOption({ description: 'The environment', choices: ['staging', 'production'], required: true })
    env: string;

    @ConsoleOption({ short: 'p', description: 'The port', defaultValue: 80 })
    @IsInt()
    @Max(65535)
    port: number;

    @ConsoleOption({ description: 'Simulate the deployment' })
    dryRun?: boolean;

    @ConsoleOption({ description: 'The tags of the release' })
    tags?: string[];
}

@Console()
export class DeployCli {
    @Command({ command: 'deploy' })
    deploy(@Opt() options: DeployOptions) {
        console.log(options);
    }
}
```

The options of the class are added to the commands that inject it with `@Opt()` (without a name):

```
$ my-cli deploy --help
Usage: my-cli deploy [options]

Options:
  --env <env>        The environment (choices: "staging", "production")
  -p, --port <port>  The port (default: 80)
  --dry-run          Simulate the deployment
  --tags <tags...>   The tags of the release
  -h, --help         display help for command

$ my-cli deploy --env staging -p 8080 --dry-run --tags v1 latest
{ port: 8080, env: 'staging', dryRun: true, tags: [ 'v1', 'latest' ] }
```

## How the flags are created

| Property             | Flags                  | Value                             |
| -------------------- | ---------------------- | --------------------------------- |
| `dryRun?: boolean`   | `--dry-run`            | `true` when passed                |
| `env: string`        | `--env <env>`          | the string                        |
| `port: number`       | `--port <port>`        | parsed as a number (an error is displayed for another value) |
| `tags?: string[]`    | `--tags <tags...>`     | an array                          |

-   The long flag is the property name in kebab case
-   `short: 'p'` adds a short flag (`-p, --port <port>`)
-   `flags: '--log-level [level]'` replaces the generated flags

The types are read from the decorator metadata: enable `emitDecoratorMetadata` in `tsconfig.json`. Without it, set the `flags` of each option.

## Settings

`@ConsoleOption()` accepts all the [option settings](Command-settings#options): `description`, `defaultValue`, `required`, `choices`, `env`, `conflicts`, `implies`, `fn`, `prompt`...

```ts
export class ServeOptions {
    @ConsoleOption({ env: 'PORT', defaultValue: 3000 })
    port: number;

    @ConsoleOption({ choices: ['debug', 'info', 'error'], defaultValue: 'info', prompt: true })
    logLevel: string;
}
```

## Validate the options

With the `ValidationPipe`, the options become an instance of the class, validated with `class-validator`:

```ts
@Command({ command: 'deploy' })
deploy(@Opt(new ValidationPipe({ transform: true })) options: DeployOptions) {
    // options instanceof DeployOptions, options.port <= 65535
}
```

See [Display the validation errors](Parameter-decorators-and-enhancers#display-the-validation-errors) to display the messages.

## Share options between commands

Options of the parent classes are included:

```ts
export class CommonOptions {
    @ConsoleOption({ description: 'Display more logs' })
    verbose?: boolean;
}

export class DeployOptions extends CommonOptions {
    @ConsoleOption({ required: true })
    env: string;
}
// --verbose and --env <env>
```

An option declared in the `options` of the command replaces the option of the class with the same name:

```ts
@Command({ command: 'deploy-staging', options: [{ flags: '--env <env>', defaultValue: 'staging' }] })
deployStaging(@Opt() options: DeployOptions) {} // --env is not required here
```

## With the ConsoleService

`getClassOptions()` returns the options of a class:

```ts
import { getClassOptions } from 'nestjs-console';

this.consoleService.createCommand({ command: 'deploy', options: getClassOptions(DeployOptions) }, this.deploy, cli);
```
