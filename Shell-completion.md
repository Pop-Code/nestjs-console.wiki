Since v12.0.0, the cli can complete the commands, the options and the choices in bash, zsh and fish.

```ts
new BootstrapConsole({
    module: AppModule,
    useDecorators: true,
    completion: true,
    cli: { name: 'my-cli' }
}).run();
```

The `completion` option adds a `completion [shell]` command that prints the script of the shell (the current shell by default).
Completion needs an executable in the `PATH`, eg the `bin` of your package (`"bin": { "my-cli": "dist/console.js" }` with a `#!/usr/bin/env node` first line) installed with `npm link` or `npm install -g`.
The name of the root cli is used, set it with `cli.name`, or set `completion: { programName: 'my-cli' }`.

```bash
# bash, in ~/.bashrc
source <(my-cli completion bash)

# zsh, in ~/.zshrc after compinit
source <(my-cli completion zsh)

# fish
my-cli completion fish > ~/.config/fish/completions/my-cli.fish
```

The command can be renamed: `completion: { command: 'shell-completion' }`.

## How it works

On each `<tab>`, the shell calls the hidden command `my-cli __complete -- <words>`, which prints the completions of the last word:
the sub commands, the options (after `-`), and the choices of the options and the arguments.

The application is created for each completion, like for any command. Avoid writing to stdout when the application starts (stderr is ignored), and keep the start fast: connect to databases in the commands, or lazily, rather than in `onModuleInit`.
