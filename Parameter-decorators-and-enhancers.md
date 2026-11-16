Since v12.0.0, decorated commands work like nest controllers: parameter decorators with pipes, guards, interceptors and exception filters.

## Parameter decorators

| Decorator                | Injects                                                                     |
| ------------------------ | --------------------------------------------------------------------------- |
| `@Arg('name', ...pipes)` | The argument `<name>` (an array for a variadic argument `<names...>`)        |
| `@Arg()`                 | All the arguments, as an object keyed by name                               |
| `@Opt('name', ...pipes)` | The option, camel cased like `command.opts()` (`--dry-run` is `dryRun`)      |
| `@Opt(...pipes)`         | All the options (`command.opts()`)                                          |
| `@Cmd()`                 | The commander command                                                       |

```ts
import { ParseIntPipe, ValidationPipe } from '@nestjs/common';
import { Arg, Cmd, Command, Console, Opt } from 'nestjs-console';

@Console({ command: 'users' })
export class UsersCli {
    @Command({ command: 'show <id>', options: [{ flags: '--with-posts' }] })
    show(@Arg('id', ParseIntPipe) id: number, @Opt('withPosts') withPosts: boolean | undefined) {}

    @Command({ command: 'create', options: [{ flags: '--name <name>' }, { flags: '--age <age>' }] })
    create(@Opt(new ValidationPipe({ transform: true })) options: CreateUserOptions) {}
}
```

Without parameter decorators, a handler receives the arguments, the options and the command (see [Command handler signature](https://github.com/Pop-Code/nestjs-console/wiki/Command-handler-signature)).

### Validation

Pipes receive the arguments with the type `param` and the options with the type `query`, so the `ValidationPipe` handles them like route params and query strings:

```ts
import { Type } from 'class-transformer';
import { IsInt, IsString, Max, Min } from 'class-validator';

export class CreateUserOptions {
    @IsString()
    name: string;

    @Type(() => Number)
    @IsInt()
    @Min(1)
    @Max(120)
    age: number;
}
```

With `transform: true`, `@Opt('port', new ValidationPipe({ transform: true })) port: number` also converts the value to a number.

### Custom decorators

Decorators made with `createParamDecorator` work. `ctx.getArgs()` returns the arguments of the command handler: `[...arguments, options, command]`.

```ts
export const CurrentDir = createParamDecorator(() => process.cwd());
```

## Guards, interceptors, pipes and exception filters

`@UseGuards()`, `@UseInterceptors()`, `@UsePipes()` and `@UseFilters()` work on the methods and on the class.
`ExecutionContext.getType()` and `ArgumentsHost.getType()` return `'console'` (`CONSOLE_CONTEXT_TYPE`).

```ts
import { CallHandler, CanActivate, ExecutionContext, Injectable, NestInterceptor } from '@nestjs/common';
import { CONSOLE_CONTEXT_TYPE, ConsoleContextType } from 'nestjs-console';
import { tap } from 'rxjs';

@Injectable()
export class ProductionGuard implements CanActivate {
    canActivate(context: ExecutionContext): boolean {
        return context.getType<ConsoleContextType>() !== CONSOLE_CONTEXT_TYPE || process.env.CONFIRM === 'yes';
    }
}

@Injectable()
export class TimingInterceptor implements NestInterceptor {
    intercept(context: ExecutionContext, next: CallHandler) {
        const start = Date.now();
        return next.handle().pipe(tap(() => console.error(`done in ${Date.now() - start}ms`)));
    }
}

@Console({ command: 'db' })
@UseInterceptors(TimingInterceptor)
export class DbCli {
    @Command({ command: 'drop' })
    @UseGuards(ProductionGuard)
    drop() {}
}
```

A guard that returns false throws a `ForbiddenException`. The value returned by an exception filter becomes the result of the command.

## When the execution context is used

A command runs in a nest execution context only when its method or its class uses a parameter decorator (`@Arg`, `@Opt`, `@Cmd`, a custom decorator) or an enhancer (`@UseGuards`, `@UseInterceptors`, `@UsePipes`, `@UseFilters`).
Other commands receive the arguments of commander, as before v12.0.0.

In an execution context, with NestJS >= 10, the global enhancers of the application (`APP_GUARD`, `APP_INTERCEPTOR`, `APP_PIPE`, `APP_FILTER` providers) also apply.
If a global enhancer is written for HTTP (eg an authentication guard), skip the other contexts:

```ts
canActivate(context: ExecutionContext) {
    if (context.getType() !== 'http') {
        return true;
    }
    // ...
}
```
