## Create a cli endpoint

Create a file at root next to your entry point named console.ts  
Import your app module or any module you want to be loaded. Usually this is your main nestjs module.

```ts
// console.ts - example of entrypoint
import { BootstrapConsole } from 'nestjs-console';
import { MyModule } from './module';

new BootstrapConsole({
    module: MyModule,
    useDecorators: true
}).run();
```

`run()` (since v11.1.0) creates the application, executes the command and always closes the application, so the `onModuleDestroy` and `onApplicationShutdown` hooks run (database connections are closed...).
If the command fails, the error is printed and `process.exitCode` is set to 1 (or to the exit code of commander, eg for an unknown command). The process is not killed.

You can configure the root cli with the `cli` option:

```ts
new BootstrapConsole({
    module: MyModule,
    useDecorators: true,
    cli: {
        name: 'my-cli',
        description: 'The cli of my application',
        version: '1.0.0',
        options: [{ flags: '--verbose', description: 'Display more logs' }]
    }
}).run();
```

### Without run()

To control each step, init the application and boot the cli yourself:

```ts
const bootstrap = new BootstrapConsole({
    module: MyModule,
    useDecorators: true
});
bootstrap.init().then(async (app) => {
    try {
        await app.init();
        await bootstrap.boot();
        await app.close();
    } catch (e) {
        console.error(e);
        await app.close();
        process.exit(1);
    }
});
```

## Import the ConsoleModule in your main module

```ts
// module.ts - your module
import { Module } from '@nestjs/common';
import { ConsoleModule } from 'nestjs-console';
import { MyService } from './service';

@Module({
    imports: [
        ConsoleModule // import the ConsoleModule
    ],
    providers: [MyService],
    exports: [MyService]
})
export class MyModule {}
```

You can now inject the _ConsoleService_ inside any nestjs providers, controllers... You can also use the _@Console_ and _@Command_ decorators to register commands
  

* [Using the ConsoleService provider](https://github.com/Pop-Code/nestjs-console/wiki/Using-the-ConsoleService)
* [Using @decorators](https://github.com/Pop-Code/nestjs-console/wiki/Using-decorators)
