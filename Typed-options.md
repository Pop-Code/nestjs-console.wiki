Since v11.1.0, the options of a command can be declared on a class with the `@ConsoleOption()` decorator. The class gives the type of the options, and can be validated.

```ts
import { IsInt, Max } from 'class-validator';
import { Command, Console, ConsoleOption, Opt } from 'nestjs-console';

export class DeployOptions {
    @ConsoleOption({ description: 'The environment', choices: ['staging', 'production'], required: true })
    env: string; // --env <env>

    @ConsoleOption({ short: 'p', defaultValue: 80 })
    @IsInt()
    @Max(65535)
    port: number; // -p, --port <port>, parsed as a number

    @ConsoleOption({ description: 'Simulate the deployment' })
    dryRun?: boolean; // --dry-run

    @ConsoleOption()
    tags?: string[]; // --tags <tags...>
}

@Console()
export class DeployCli {
    @Command({ command: 'deploy' })
    deploy(@Opt() options: DeployOptions) {}

    // validated and transformed into a DeployOptions instance
    @Command({ command: 'deploy-safe' })
    deploySafe(@Opt(new ValidationPipe({ transform: true })) options: DeployOptions) {}
}
```

The options of the class are added to the commands that inject it with `@Opt()` (without a name).

-   The flags are the property name in kebab case: none for a `boolean`, a list for an array, else one value. Set `flags` to choose them, or `short` to add a short flag
-   A `number` property is parsed as a number (an error is displayed for another value)
-   `@ConsoleOption()` accepts all the [option settings](https://github.com/Pop-Code/nestjs-console/wiki/Command-settings#options) (`choices`, `env`, `prompt`...)
-   Options of the parent classes are included
-   An option declared in the `options` of the command, with the same name, replaces the one of the class

The types of the properties are read from the decorator metadata (`emitDecoratorMetadata`). Without it, set the `flags` of each option.

To use the options with `ConsoleService.createCommand`, use `getClassOptions()`:

```ts
this.consoleService.createCommand({ command: 'deploy', options: getClassOptions(DeployOptions) }, handler, cli);
```
