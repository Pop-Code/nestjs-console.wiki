<img src="https://raw.githubusercontent.com/Pop-Code/nestjs-console/master/assets/banner.png" alt="nestjs-console: NestJS × CLI, command-line tools for your NestJS application" width="100%" />

**nestjs-console** turns a [NestJS](https://nestjs.com) application into a command line interface, built on [commander](https://github.com/tj/commander.js).
Your commands are NestJS providers: they inject your services, and can use pipes, guards, interceptors and exception filters.

```ts
@Console({ command: 'users' })
export class UsersCli {
    constructor(private readonly users: UsersService) {}

    @Command({ command: 'show <id>', description: 'Show a user' })
    show(@Arg('id', ParseIntPipe) id: number) {
        console.log(this.users.find(id));
    }
}
```

```bash
$ my-cli users show 1
{ id: 1, name: 'john' }
```

## Start here

1. [Installation](Install-from-npm): install the package, the supported versions
2. [Getting started](Getting-started): your first command in 3 steps
3. [Running the cli](how-to-execute-the-cli): run it in development, in production, and as an executable

## Writing commands

| Page | What you will find |
| ---- | ------------------ |
| [Commands with decorators](Using-decorators) | `@Console` and `@Command`, groups of commands (`my-cli users list`) |
| [Commands with the ConsoleService](Using-the-ConsoleService) | Create commands from code, at runtime |
| [Arguments and options](Command-handler-signature) | Required, optional and variadic values, global options, what the handler receives |
| [Command settings](Command-settings) | Reference of every setting: choices, env variables, aliases, help... |

## NestJS features

| Page | What you will find |
| ---- | ------------------ |
| [Parameter decorators and enhancers](Parameter-decorators-and-enhancers) | `@Arg`, `@Opt`, `@Cmd`, validation with pipes, guards, interceptors, filters |
| [Typed options](Typed-options) | Declare the options of a command on a class with `@ConsoleOption` |
| [Prompts](Prompts) | Ask the missing values, ask questions in a command |

## Tools

| Page | What you will find |
| ---- | ------------------ |
| [Testing](Testing) | Test your commands with `runCommand()` |
| [Shell completion](Shell-completion) | Complete the commands and options in bash, zsh and fish |

## Guides

| Page | What you will find |
| ---- | ------------------ |
| [Bootstrap options](Bootstrap-options) | Every option of `BootstrapConsole`, `run()`, `init()` and `boot()`, custom bootstraps |
| [Errors, exit codes and output](Errors-and-exit-codes) | How errors are displayed, exit codes, logs, printing results |
| [Recipes](Recipes) | Share the module of your HTTP app, JSON output, confirmations, Docker... |
| [Troubleshooting](Troubleshooting) | Common errors and how to fix them |

## Upgrading

-   [From v11 to v12](Upgrade-from-v11-to-v12) (ES module, Jest)
-   [From v10 to v11](Upgrade-from-v10-to-v11)
-   [From v4 to v5](Upgrade-from-v4-to-v5)

## Links

-   [API reference](https://pop-code.github.io/nestjs-console)
-   [Changelog](https://github.com/Pop-Code/nestjs-console/blob/master/CHANGELOG.md)
-   [npm](https://www.npmjs.com/package/nestjs-console)
-   [Report an issue](https://github.com/Pop-Code/nestjs-console/issues)
