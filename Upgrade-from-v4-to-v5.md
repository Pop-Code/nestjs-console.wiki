# Upgrade from v4 to v5

## Updated signature

### @Console
Signature of _@Console_ decorator has been updated. _ConsoleOptions_ has been replaced by _CreateCommandOptions_, you simply have to change property _name_ by _command_.

```ts
@Console({name: "myCommand"})
```
To
```ts
@Console({command: "myCommand"})
```

### @Command handler
Command handler signature has changed. Options are now passed to the handler. See [the command handler signature for more details](https://github.com/Pop-Code/nestjs-console/wiki/Command-handler-signature#what-the-handler-receives). 

```ts
handler(arg: any, command: commander.Command){}
```
To
```ts
handler(arg: any, options: any, command: commander.Command){}
```

### Commander version bump to ^7.2.0
Commander@< 7.2.0 is not any more supported. Please upgrade to latest version 
```bash
npm install commander@^7.2.0 --save
``` 
or using yarn
```bash
yarn add commander@^7.2.0
``` 

### Remove unused helper
The helper formatResponse has been removed
