# Bootstrap options

`BootstrapConsole` creates the NestJS application and runs the cli.

```ts
import { BootstrapConsole } from 'nestjs-console';

new BootstrapConsole({
    module: AppModule,
    useDecorators: true
}).run();
```

## Options

| Option           | Description                                                                                                      |
| ---------------- | ---------------------------------------------------------------------------------------------------------------- |
| `module`         | The root module of the application (required)                                                                    |
| `useDecorators`  | Find the `@Console` and `@Command` decorators (default: `false`)                                                  |
| `includeModules` | Only find the decorators in these modules (default: all the modules)                                              |
| `contextOptions` | The options of `NestFactory.createApplicationContext()`, eg `logger`, `abortOnError`                             |
| `cli`            | The root cli: `name`, `version`, `description`, global `options`... see [Command settings](Command-settings#the-root-cli) |
| `completion`     | Add the `completion` command, see [Shell completion](Shell-completion)                                           |
| `prompt`         | The streams of the prompts `{ input, output, interactive }`, see [Prompts](Prompts#streams-and-tests)             |

### Logs of NestJS

By default only the errors of NestJS are logged (`logger: ['error']`), so the logs of the application start (`InstanceLoader`, ...) do not pollute the output of your commands.

```ts
new BootstrapConsole({
    module: AppModule,
    useDecorators: true,
    contextOptions: {
        logger: ['error', 'warn', 'log'] // or false to disable them, or a custom logger
    }
}).run();
```

### A dynamic root module

`module` must be a module class. If your root module is dynamic (`AppModule.forRoot()`), wrap it:

```ts
@Module({ imports: [AppModule.forRoot({ cli: true })] })
class ConsoleAppModule {}

new BootstrapConsole({ module: ConsoleAppModule, useDecorators: true }).run();
```

## Methods

### run(argv?, parseOptions?)

The simplest way to run the cli. It:

1. creates and initializes the application (`onModuleInit`, `onApplicationBootstrap`)
2. executes the command
3. displays the error and sets `process.exitCode` if the command fails, see [Errors and exit codes](Errors-and-exit-codes)
4. always closes the application (`onModuleDestroy`, `onApplicationShutdown`)

It returns `{ data, command }`, or `undefined` if the command failed. `data` is the value returned by the command.

```ts
const result = await new BootstrapConsole({ module: AppModule, useDecorators: true }).run();
```

By default the arguments are `process.argv`. To pass other arguments:

```ts
await bootstrap.run(['users', 'list'], { from: 'user' });
```

### init() and boot()

For full control, call the steps yourself:

```ts
const bootstrap = new BootstrapConsole({ module: AppModule, useDecorators: true });

const app = await bootstrap.init(); // create the application and register the commands
try {
    await app.init(); // run the onModuleInit hooks
    const { data } = await bootstrap.boot(); // execute the command
} catch (e) {
    console.error(e);
    process.exitCode = 1;
} finally {
    await app.close();
}
```

| Method                       | Description                                                                       |
| ---------------------------- | --------------------------------------------------------------------------------- |
| `init()`                     | Create the application, configure the cli, register the commands. Returns the app |
| `boot(argv?, parseOptions?)` | Execute the command. Resolves with `{ data, command }`, rejects with the error    |
| `getService()`               | The `ConsoleService`                                                              |
| `getOptions()`               | The options of the bootstrap                                                      |

Unlike `run()`, `boot()` lets commander exit the process on its errors (unknown command, `--help`...). Set `cli: { exitOverride: true }` to get an error instead.

## A custom bootstrap

`BootstrapConsole` creates an application context, without HTTP server. To create another kind of application, extend `AbstractBootstrapConsole` and implement `create()`.

Eg if your module needs the HTTP adapter (it is created, but does not listen):

```ts
import { INestApplication } from '@nestjs/common';
import { NestFactory } from '@nestjs/core';
import { AbstractBootstrapConsole, CommonBootstrapConsoleOptions } from 'nestjs-console';

export class BootstrapHttpConsole extends AbstractBootstrapConsole<INestApplication, CommonBootstrapConsoleOptions> {
    create(): Promise<INestApplication> {
        return NestFactory.create(this.options.module, this.options.contextOptions);
    }
}

new BootstrapHttpConsole({ module: AppModule, useDecorators: true }).run();
```

For tests, `runCommand()` accepts a `create` function to use a `TestingModule`, see [Testing](Testing#override-providers).
