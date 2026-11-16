# Recipes

-   [Share the modules of your HTTP application](#share-the-modules-of-your-http-application)
-   [A root module for the cli](#a-root-module-for-the-cli)
-   [Print JSON](#print-json)
-   [Confirm a dangerous command](#confirm-a-dangerous-command)
-   [Display the progress of a long task](#display-the-progress-of-a-long-task)
-   [Use the configuration](#use-the-configuration)
-   [Run a command in Docker](#run-a-command-in-docker)
-   [Run a command on a schedule](#run-a-command-on-a-schedule)

## Share the modules of your HTTP application

The cli and the HTTP server are two entry points of the same application. They use the same modules and services:

```
src/
├── app.module.ts   # imports ConsoleModule and UsersModule
├── main.ts         # the HTTP server: NestFactory.create(AppModule).listen(3000)
├── console.ts      # the cli: new BootstrapConsole({ module: AppModule }).run()
└── users/
    ├── users.module.ts
    ├── users.service.ts
    ├── users.controller.ts   # used by the HTTP server
    └── users.cli.ts          # used by the cli
```

```ts
// users/users.module.ts
@Module({
    imports: [ConsoleModule],
    providers: [UsersService, UsersCli],
    controllers: [UsersController]
})
export class UsersModule {}
```

The controllers are ignored by the cli (no HTTP server is created), and the `@Console` classes are ignored by the HTTP server.

## A root module for the cli

Some modules should not start in the cli: scheduled jobs, queue workers, websockets... Create a root module for the cli, without them:

```ts
// console.module.ts
@Module({
    imports: [ConfigModule.forRoot(), DatabaseModule, UsersModule, ConsoleModule]
    // no ScheduleModule, no worker module
})
export class ConsoleAppModule {}
```

```ts
// console.ts
new BootstrapConsole({ module: ConsoleAppModule, useDecorators: true }).run();
```

## Print JSON

Add a `--json` option, so scripts can read the output:

```ts
@Command({ command: 'list', options: [{ flags: '--json', description: 'Print as JSON' }] })
list(options: { json?: boolean }) {
    const users = this.users.findAll();
    if (options.json) {
        console.log(JSON.stringify(users));
    } else {
        console.table(users);
    }
    return users;
}
```

```bash
my-cli users list --json | jq -r '.[].name'
```

Write everything else (logs, progress, questions) to stderr, so stdout only contains the JSON. See [Output](Errors-and-exit-codes#output).

## Confirm a dangerous command

Ask in a terminal, and accept a `--yes` flag for the scripts:

```ts
@Console({ command: 'db' })
export class DbCli {
    constructor(private readonly prompt: PromptService) {}

    @Command({ command: 'reset', options: [{ flags: '-y, --yes', description: 'Do not ask for confirmation' }] })
    async reset(options: { yes?: boolean }) {
        if (!options.yes) {
            if (!this.prompt.isInteractive()) {
                throw new Error('Use --yes to confirm in a non interactive terminal');
            }
            if (!(await this.prompt.confirm('Delete all the data?'))) {
                return;
            }
        }
        // reset the database...
    }
}
```

## Display the progress of a long task

Write the progress to stderr, and only in a terminal:

```ts
@Command({ command: 'import <file>' })
async import(file: string) {
    const rows = await this.reader.read(file);
    for (const [index, row] of rows.entries()) {
        await this.users.import(row);
        if (process.stderr.isTTY) {
            process.stderr.write(`\rImported ${index + 1}/${rows.length}`);
        }
    }
    process.stderr.write('\n');
}
```

## Use the configuration

The cli starts your modules, so `ConfigModule`, the database modules and your services work like in the HTTP server.
The `.env` files are read from the current directory: run the cli from the root of your project.

```ts
@Console({ command: 'config' })
export class ConfigCli {
    constructor(private readonly config: ConfigService) {}

    @Command({ command: 'get <key>' })
    get(key: string) {
        console.log(this.config.get(key));
    }
}
```

An option can also read an environment variable: `{ flags: '--database-url <url>', env: 'DATABASE_URL' }`.

## Run a command in Docker

Use the image of your application, and run the cli instead of the server:

```bash
docker run --rm my-app node dist/console.js db migrate

# docker compose
docker compose run --rm api node dist/console.js db migrate
```

In Kubernetes, run it in a `Job`, or in an `initContainer` to migrate before the server starts:

```yaml
initContainers:
    - name: migrate
      image: my-app
      command: ['node', 'dist/console.js', 'db', 'migrate']
```

The exit code is used by Docker and Kubernetes: a failed command fails the job.

## Run a command on a schedule

Run the cli from cron (or a Kubernetes `CronJob`):

```
# every night at 3:00
0 3 * * * cd /app && node dist/console.js users cleanup >> /var/log/cleanup.log 2>&1
```

Each run starts the application, runs the command, and closes the application: nothing keeps running between two runs.
