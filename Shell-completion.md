# Shell completion

The cli can complete the commands, the options and their choices in **bash**, **zsh** and **fish**:

```
$ my-cli us<tab>
$ my-cli users <tab>
list  show
$ my-cli deploy --env <tab>
staging  production
```

## Setup

1. Enable the `completion` option, and give a name to the cli:

    ```ts
    new BootstrapConsole({
        module: AppModule,
        useDecorators: true,
        completion: true,
        cli: { name: 'my-cli' }
    }).run();
    ```

    This adds a `completion [shell]` command, that prints the completion script of the shell.

2. Install the cli as an executable in the `PATH`, named like `cli.name`: see [Install it as an executable](how-to-execute-the-cli#install-it-as-an-executable).

3. Load the script in your shell:

    ```bash
    # bash: add to ~/.bashrc
    source <(my-cli completion bash)

    # zsh: add to ~/.zshrc, after compinit
    source <(my-cli completion zsh)

    # fish: run once
    my-cli completion fish > ~/.config/fish/completions/my-cli.fish
    ```

    Open a new terminal to use it. Without shell, `my-cli completion` prints the script of the current shell.

## What is completed

-   The commands and the groups (hidden commands are not completed)
-   The options, after `-`
-   The values of the options and of the arguments that have `choices`
-   Files, for the other values (bash and zsh)

## Settings

```ts
completion: {
    command: 'shell-completion', // the name of the command (default: 'completion')
    programName: 'my-cli' // the name of the executable (default: cli.name)
}
```

## How it works

On each `<tab>`, the shell runs the hidden command `my-cli __complete -- <words>`, which prints the completions of the last word.

The application is started for each completion, like for any command. To keep the completion fast and clean:

-   Do not write to stdout when the application starts (stderr is ignored)
-   Keep the start fast: connect to the databases in the commands, or lazily, rather than in `onModuleInit`

To build your own integration, `getCompletions(cli, words)` returns the completions, and `getCompletionScript(shell, programName)` returns a script.
