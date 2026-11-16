# Troubleshooting

-   [My command is not in the help](#my-command-is-not-in-the-help)
-   [ConsoleService not found](#consoleservice-not-found)
-   [My services are undefined in the commands](#my-services-are-undefined-in-the-commands)
-   [The process does not exit](#the-process-does-not-exit)
-   [I do not see the logs of NestJS](#i-do-not-see-the-logs-of-nestjs)
-   [error: too many arguments](#error-too-many-arguments)
-   [Jest: Must use import to load ES Module](#jest-must-use-import-to-load-es-module)
-   [Cannot find module 'nestjs-console/dist/...'](#cannot-find-module-nestjs-consoledist)
-   [ExperimentalWarning: CommonJS module is loading ES Module](#experimentalwarning-commonjs-module-is-loading-es-module)
-   [Other errors](#other-errors)

## My command is not in the help

Check that:

1. the bootstrap has `useDecorators: true`
2. the class has `@Console()` and the method `@Command()`
3. the class is in the `providers` of a module, and that module is imported by the root module of the bootstrap
4. the module is in `includeModules`, if you use this option

## ConsoleService not found

```
Error: ConsoleService not found: import ConsoleModule in the module "AppModule"
```

Import `ConsoleModule` in the `imports` of a module of the application, see [Getting started](Getting-started#1-import-the-consolemodule).

## My services are undefined in the commands

Or `Nest can't resolve dependencies of the UsersCli (?)`.

The dependency injection of NestJS needs the decorator metadata:

-   enable `emitDecoratorMetadata` and `experimentalDecorators` in `tsconfig.json`
-   build with `tsc`, `nest build`, `ts-node` or SWC. `tsx` and esbuild do not emit the decorator metadata
-   import the classes, not only their types (`import type { UsersService }` removes the metadata)

## The process does not exit

The process exits when nothing is running anymore. Something is still open: a database connection, a timer, a queue client...

-   Use `run()`: it closes the application after the command, see [Bootstrap options](Bootstrap-options#runargv-parseoptions)
-   With `boot()`, call `app.close()` after the command
-   Close your clients in `onModuleDestroy()` (the NestJS modules of TypeORM, Prisma, Mongoose... already do)

## I do not see the logs of NestJS

Only the errors are logged by default. Set `contextOptions: { logger: ['error', 'warn', 'log'] }`, see [Logs](Errors-and-exit-codes#logs).

## error: too many arguments

```
error: too many arguments for 'list'. Expected 0 arguments but got 1: foo.
```

Since commander 13, extra arguments are an error. Declare the arguments (`list [filter]`), or set `allowExcessArguments: true` on the command.

## Jest: Must use import to load ES Module

Or `SyntaxError: Cannot use import statement outside a module`.

nestjs-console 12, commander 15 and NestJS 12 are ES modules. In a CommonJS project, Jest needs a setup to load them, see [Jest](Upgrade-from-v11-to-v12#jest).

## Cannot find module 'nestjs-console/dist/...'

Since v12, only the main entry point can be imported: `import { ConsoleService } from 'nestjs-console'`.

## ExperimentalWarning: CommonJS module is loading ES Module

Node 22 prints this warning when a CommonJS project loads an ES module. It does not change the behavior, and Node 24 does not print it.
To hide it: `node --disable-warning=ExperimentalWarning dist/console.js`.

## Other errors

| Error                                                    | Fix                                                                         |
| -------------------------------------------------------- | --------------------------------------------------------------------------- |
| `Sub commands cannot be applied to command with explicit args` | A group cannot have arguments: `@Console({ command: 'users' })`, not `'users <id>'` |
| `The command "show" has no argument "userId"`            | The name in `@Arg('userId')` must match the argument of the command (`show <userId>`) |
| `The helpGroup setting requires commander >= 14`         | Upgrade commander, or remove `helpGroup`                                    |
| `The console is not initialized, call init() before boot()` | Call `await bootstrap.init()` first, or use `run()`                     |
| `ForbiddenException: Forbidden resource`                 | A guard returned false, see [Guards](Parameter-decorators-and-enhancers#guards) |
| `BadRequestException: Bad Request Exception`             | A validation failed, see [Display the validation errors](Parameter-decorators-and-enhancers#display-the-validation-errors) |

Still stuck? [Open an issue](https://github.com/Pop-Code/nestjs-console/issues) with your versions of nestjs-console, NestJS, commander and Node.
