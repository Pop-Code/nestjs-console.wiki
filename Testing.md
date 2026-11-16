# Testing

`runCommand(argv, options)` executes a command in a new application, and returns what happened. The application is closed after the command, and the process never exits, even on errors.

```ts
import { runCommand } from 'nestjs-console';
import { AppModule } from '../src/app.module';

describe('users show', () => {
    it('returns the user', async () => {
        const result = await runCommand(['users', 'show', '1'], { module: AppModule, useDecorators: true });

        expect(result.exitCode).toBe(0);
        expect(result.data).toEqual({ id: 1, name: 'john' });
    });
});
```

`argv` contains only the user arguments (what you type after `my-cli`). `options` accepts all the [bootstrap options](Bootstrap-options), plus `create` and `answers`.

## The result

| Property   | Content                                                                                       |
| ---------- | --------------------------------------------------------------------------------------------- |
| `data`     | The value returned by the command                                                             |
| `error`    | The error thrown by the command, or the commander error (unknown command, missing argument...) |
| `exitCode` | `0`, the exit code of commander, or `1`                                                       |
| `stdout`   | What commander wrote: the help, the version                                                   |
| `stderr`   | What commander wrote: the errors                                                              |
| `prompts`  | The questions asked, when `answers` are passed                                                |

Return the result of your command from the handler to test it with `data`.

## Test the errors

```ts
it('fails for an unknown user', async () => {
    const { exitCode, error } = await runCommand(['users', 'show', '9'], { module: AppModule, useDecorators: true });

    expect(exitCode).toBe(1);
    expect(error).toEqual(new Error('User 9 not found'));
});

it('requires the id', async () => {
    const { exitCode, stderr } = await runCommand(['users', 'show'], { module: AppModule, useDecorators: true });

    expect(exitCode).toBe(1);
    expect(stderr).toContain(`error: missing required argument 'id'`);
});

it('displays the help', async () => {
    const { stdout } = await runCommand(['users', '--help'], { module: AppModule, useDecorators: true });

    expect(stdout).toContain('Manage the users');
});
```

## Test what the command prints

`stdout` and `stderr` only contain what commander writes. What your command writes with `console.log` is not captured: spy on it.

```ts
it('lists the users', async () => {
    const log = jest.spyOn(console, 'log').mockImplementation(() => undefined);

    await runCommand(['users', 'list'], { module: AppModule, useDecorators: true });

    expect(log).toHaveBeenCalledWith('1\tjohn');
    log.mockRestore();
});
```

## Override providers

Use `create` to build the application with a `TestingModule`, eg to replace a service by a mock:

```ts
import { Test } from '@nestjs/testing';

it('uses a mock', async () => {
    const result = await runCommand(['users', 'show', '42'], {
        useDecorators: true,
        create: () =>
            Test.createTestingModule({ imports: [AppModule] })
                .overrideProvider(UsersService)
                .useValue({ find: (id: number) => ({ id, name: 'mock' }) })
                .compile()
    });

    expect(result.data).toEqual({ id: 42, name: 'mock' });
});
```

## Test the prompts

Pass the answers, one per question:

```ts
it('asks the name', async () => {
    const result = await runCommand(['users', 'create'], {
        module: AppModule,
        useDecorators: true,
        answers: ['john']
    });

    expect(result.prompts).toContain('The name of the user');
    expect(result.data.name).toBe('john');
});
```

Without `answers`, the terminal is not interactive: nothing is asked, like in a CI. See [Prompts](Prompts).

## Jest setup

In a CommonJS project, Jest needs a setup to load ES modules (nestjs-console 12, commander 15, NestJS 12): see [Jest](Upgrade-from-v11-to-v12#jest).
