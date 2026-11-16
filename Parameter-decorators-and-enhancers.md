# Parameter decorators and enhancers

Decorated commands work like NestJS controllers:

-   [Parameter decorators](#parameter-decorators): `@Arg()`, `@Opt()`, `@Cmd()`, and your custom decorators
-   [Validation](#validation) with pipes (`ParseIntPipe`, `ValidationPipe`...)
-   [Guards](#guards), [interceptors](#interceptors) and [exception filters](#exception-filters)
-   [Global enhancers](#global-enhancers) (`APP_GUARD`...)

These features work with `@Command()` methods, not with the commands created by the `ConsoleService`.

## Parameter decorators

| Decorator                | Injects                                                                    |
| ------------------------ | -------------------------------------------------------------------------- |
| `@Arg('name', ...pipes)` | The argument `<name>` (an array for a variadic argument `<names...>`)      |
| `@Arg(...pipes)`         | All the arguments, as an object keyed by name                              |
| `@Opt('name', ...pipes)` | One option, by its camel case name (`--with-posts` is `withPosts`)         |
| `@Opt(...pipes)`         | All the options of the command                                             |
| `@Cmd()`                 | The commander command                                                      |

```ts
import { ParseIntPipe } from '@nestjs/common';
import { Command as CommanderCommand } from 'commander';
import { Arg, Cmd, Command, Console, Opt } from 'nestjs-console';

@Console({ command: 'users' })
export class UsersCli {
    @Command({ command: 'show <id>', options: [{ flags: '--with-posts' }] })
    show(
        @Arg('id', ParseIntPipe) id: number,
        @Opt('withPosts') withPosts: boolean | undefined,
        @Cmd() command: CommanderCommand
    ) {
        console.log({ id, withPosts, name: command.name() });
    }

    @Command({ command: 'copy <from> [to]', options: [{ flags: '-f, --force' }] })
    copy(@Arg() args: { from: string; to?: string }, @Opt() options: { force?: boolean }) {}
}
```

```bash
$ my-cli users show 42 --with-posts
{ id: 42, withPosts: true, name: 'show' }

$ my-cli users show abc
BadRequestException: Validation failed (numeric string is expected)
```

The parameters can be in any order. Without parameter decorators, a method receives the arguments, the options and the command, see [Arguments and options](Command-handler-signature).

### Custom decorators

Decorators made with `createParamDecorator` work. `ctx.getArgs()` returns `[...arguments, options, command]`:

```ts
import { createParamDecorator, ExecutionContext } from '@nestjs/common';

// the options of the command and of all its parents
export const AllOptions = createParamDecorator((data: unknown, ctx: ExecutionContext) => {
    const args = ctx.getArgs();
    return args[args.length - 1].optsWithGlobals();
});

@Command({ command: 'sync' })
sync(@AllOptions() options: { verbose?: boolean }) {}
```

## Validation

Pipes receive the arguments with the type `param` and the options with the type `query`: they work like for route params and query strings.

Validate all the options with a class and the `ValidationPipe` (`class-validator` and `class-transformer` must be installed):

```ts
import { ValidationPipe } from '@nestjs/common';
import { Type } from 'class-transformer';
import { IsInt, IsString, Max, Min } from 'class-validator';

export class CreateUserOptions {
    @IsString()
    name: string;

    @Type(() => Number) // the values of the command line are strings
    @IsInt()
    @Min(1)
    @Max(120)
    age: number;
}

@Console({ command: 'users' })
export class UsersCli {
    @Command({ command: 'create', options: [{ flags: '--name <name>' }, { flags: '--age <age>' }] })
    create(@Opt(new ValidationPipe({ transform: true })) options: CreateUserOptions) {
        // options is a CreateUserOptions, age is a number
    }
}
```

Declare the options on the class itself with [typed options](Typed-options), instead of repeating them in `@Command`.

To apply a pipe to all the parameters of a class or a method, use `@UsePipes(new ValidationPipe({ transform: true }))`.

### Display the validation errors

A failed validation throws a `BadRequestException`, displayed with its stack. To display the messages, add a filter:

```ts
import { BadRequestException, Catch, ExceptionFilter } from '@nestjs/common';

@Catch(BadRequestException)
export class ValidationErrorFilter implements ExceptionFilter {
    catch(exception: BadRequestException) {
        const { message } = exception.getResponse() as { message: string | string[] };
        const errors = [message].flat();
        for (const error of errors) {
            console.error(`error: ${error}`);
        }
        process.exitCode = 1;
        return { errors };
    }
}

@Console({ command: 'users' })
@UseFilters(ValidationErrorFilter)
export class UsersCli {}
```

```bash
$ my-cli users create --name john --age 200
error: age must not be greater than 120
```

## Guards

A guard decides if the command runs. When it returns false, a `ForbiddenException` is thrown.

```ts
import { CanActivate, Injectable, UseGuards } from '@nestjs/common';

@Injectable()
export class ConfirmGuard implements CanActivate {
    canActivate(): boolean {
        return process.env.CONFIRM === 'yes';
    }
}

@Console({ command: 'db' })
export class DbCli {
    @Command({ command: 'drop' })
    @UseGuards(ConfirmGuard)
    drop() {}
}
```

```bash
$ my-cli db drop
ForbiddenException: Forbidden resource
$ CONFIRM=yes my-cli db drop
```

To ask for a confirmation in the terminal, see [Prompts](Prompts#ask-questions-in-a-command).

## Interceptors

An interceptor runs code before and after the command, and can change its result:

```ts
import { CallHandler, ExecutionContext, Injectable, NestInterceptor, UseInterceptors } from '@nestjs/common';
import { tap } from 'rxjs';

@Injectable()
export class TimingInterceptor implements NestInterceptor {
    intercept(context: ExecutionContext, next: CallHandler) {
        const start = Date.now();
        return next.handle().pipe(tap(() => console.error(`done in ${Date.now() - start}ms`)));
    }
}

@Console({ command: 'users' })
@UseInterceptors(TimingInterceptor) // all the commands of the class
export class UsersCli {}
```

## Exception filters

A filter catches the errors of the commands. The value it returns is the result of the command.
It must return a truthy value: when it returns `undefined` (or `false`, `null` before NestJS 12), the error is logged by NestJS and thrown again.

See [the validation errors](#display-the-validation-errors) above, and [Errors, exit codes and output](Errors-and-exit-codes#display-a-clean-message) for a filter that catches all the errors.

## The execution context

In guards, interceptors, filters and custom decorators, `context.getType()` returns `'console'` (`CONSOLE_CONTEXT_TYPE`), and `context.getArgs()` returns `[...arguments, options, command]`.

```ts
import { CONSOLE_CONTEXT_TYPE, ConsoleContextType } from 'nestjs-console';

if (context.getType<ConsoleContextType>() === CONSOLE_CONTEXT_TYPE) {
    const args = context.getArgs();
    const command = args[args.length - 1]; // the commander command
}
```

A command runs in an execution context only when its method or its class uses a parameter decorator or an enhancer (`@UseGuards`, `@UseInterceptors`, `@UsePipes`, `@UseFilters`). The other commands are called directly, with the arguments of commander.

## Global enhancers

With NestJS >= 10, the global enhancers of the application (`APP_GUARD`, `APP_INTERCEPTOR`, `APP_PIPE`, `APP_FILTER` providers) also apply to the commands that run in an execution context.

If a global enhancer is written for HTTP, eg an authentication guard, skip the other contexts:

```ts
@Injectable()
export class AuthGuard implements CanActivate {
    canActivate(context: ExecutionContext) {
        if (context.getType() !== 'http') {
            return true; // commands, microservices...
        }
        // check the request
    }
}
```

`app.useGlobalGuards()` and the other `app.useGlobal*()` methods are called in `main.ts`, so they do not apply to the cli.
