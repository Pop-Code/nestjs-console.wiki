# Running the cli

The cli is a Node script: build your project, then run the entry point (`dist/console.js` in these examples).

## npm scripts

```json
{
    "scripts": {
        "build": "nest build",
        "console": "node dist/console.js",
        "console:dev": "nest start --entryFile console --"
    }
}
```

```bash
# production: run the built code
npm run console -- users list
yarn console users list

# development: build and run with the Nest cli
npm run console:dev -- users list
```

`--` separates the arguments of npm from the arguments of your cli.

`nest start --entryFile console` builds the project and runs `dist/console.js`.
You can also run the sources with a TypeScript runner that emits the decorator metadata (needed by the dependency injection of NestJS), eg `ts-node`:

```bash
npx ts-node src/console.ts users list
```

Runners based on esbuild (`tsx`) do not emit the decorator metadata: the services are not injected in the constructors.

## Install it as an executable

To call `my-cli users list` instead of `node dist/console.js users list`:

1. Add a shebang as the first line of `src/console.ts`:

    ```ts
    #!/usr/bin/env node
    import { BootstrapConsole } from 'nestjs-console';
    ```

2. Declare the executable in `package.json`:

    ```json
    {
        "bin": { "my-cli": "dist/console.js" }
    }
    ```

3. Build, then link it (development) or install your package globally:

    ```bash
    npm run build
    npm link   # my-cli is now in your PATH
    my-cli --help
    ```

The name displayed in the help comes from `cli.name` (see [Bootstrap options](Bootstrap-options)). An executable is also needed for [shell completion](Shell-completion).

## Arguments

```bash
my-cli users show 1 --json      # a command, an argument and an option
my-cli --help                   # the help of the cli
my-cli users --help             # the help of a group
my-cli help users               # same thing
my-cli --version                # with cli.version set
```

## In production

Run the built code with Node, from the directory of your application (so your configuration files and `.env` are found):

```bash
NODE_ENV=production node dist/console.js users list
```

See [Recipes](Recipes#run-a-command-in-docker) for Docker and cron jobs, and [Errors, exit codes and output](Errors-and-exit-codes) to use the cli in scripts.
