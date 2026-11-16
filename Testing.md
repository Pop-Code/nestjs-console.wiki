Since v12.0.0, `runCommand()` executes a command in a new application and returns its result. The application is closed after the command and the process never exits.

```ts
import { runCommand } from 'nestjs-console';

it('shows a user', async () => {
    const result = await runCommand(['users', 'show', '42'], { module: AppModule, useDecorators: true });

    expect(result.exitCode).toBe(0);
    expect(result.data).toEqual({ id: 42 });
});

it('fails for an unknown user', async () => {
    const { exitCode, error, stderr } = await runCommand(['users', 'show', 'abc'], { module: AppModule, useDecorators: true });

    expect(exitCode).toBe(1);
    expect(error).toBeInstanceOf(BadRequestException);
});
```

The result contains:

-   `data`: the value returned by the command handler
-   `error`: the error thrown by the command, or the commander error (unknown command, missing argument, help displayed...)
-   `exitCode`: 0, the exit code of commander, or 1
-   `stdout` and `stderr`: what commander wrote (help, version, errors). What the command writes with `console.log` is not captured, use `jest.spyOn(console, 'log')`
-   `prompts`: the questions asked, when `answers` are passed (see [Prompts](https://github.com/Pop-Code/nestjs-console/wiki/Prompts#streams-and-tests))

## Override providers

Use `create` to build the application with a `TestingModule`:

```ts
import { Test } from '@nestjs/testing';

const result = await runCommand(['users', 'show', '42'], {
    useDecorators: true,
    create: () =>
        Test.createTestingModule({ imports: [AppModule] })
            .overrideProvider(UsersService)
            .useValue({ find: async (id: number) => ({ id }) })
            .compile()
});
```
