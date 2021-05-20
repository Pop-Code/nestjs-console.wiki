## Signature

```ts
(...commandArguments[]; options: object, commandInstance: commander.Command) => Promise<any> | any
```

Your handler will receive all command arguments, the options of the current command.  
The last argument is the command instance from commander.

## How to define global options

Global options (or parent command options) are declared on one of the parent command.

```ts
Interface GlobalOptions {
    globalOption?: any
}

Interface Options {
    option1?: any
    option2: any
}
```

### Example using _ConsoleService_
```ts
@Injectable()
class MyService {
    constructor(private readonly consoleService: ConsoleService){
        const cli = this.consoleService.createGroupCommand({
            description: 'A complete command handler',
            command: 'myCommandWithArgumentsAndOptions <arg1> <arg2>',
            options: [
                {
                    flags: '-g, --globalOption <value>',
                    required: false
                }
            ]
        });
        this.consoleService.createCommand({
                command: 'myCommandWithArgumentsAndOptions <arg1> <arg2>',
                options: [
                    {
                        flags: '-o1, --option1 <o1Value>',
                        required: false
                    },
                    {
                        flags: '-o2, --option2 <o1Value>',
                        required: true
                    }
                ]
            }, 
            this.commandHandler, // you can also pass an object {instance: this, methodName: 'commandHandler'}
            cli
        );
    }

    commandHandler(arg1: string, arg2: string, options: Options, command: commander.Command): void {
        // read command arguments
        console.log(arg1, arg2);
        
        // read the command options
        console.log(options); // or using the command instance command.opts()

        // read the global options from the parent (group command options)
        const parentOptions = command.parent?.opts();

        // you can retrieve parent options of any parent in the stack
        const parentOptions = command.parent?.parent?.parent?.opts();

    }
}
```

### Example using _@decorators_

```ts
@Console({
    command: "cli",
    options: [
        {
            flags: '-g, --globalOption <value>',
            required: false
        }
    ]
})
class MyService {
    @Command({
        command: 'myCommandWithArgumentsAndOptions <arg1> <arg2>',
        options: [
            {
                flags: '-o1, --option1 <o1Value>',
                required: false
            },
            {
                flags: '-o2, --option2 <o1Value>',
                required: true
            }
        ]
    })
    commandHandler(arg1: string, arg2: string, options: Options, command: commander.Command): void {
        // read command arguments
        console.log(arg1, arg2);
        
        // read the command options
        console.log(options); // or using the command instance command.opts()

        // read the global options from the parent (group command options)
        const parentOptions = command.parent?.opts();

        // you can retrieve parent options of any parent in the stack
        const parentOptions = command.parent?.parent?.parent?.opts();

    }
}
```

