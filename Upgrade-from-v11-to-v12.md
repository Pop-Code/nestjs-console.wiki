# Upgrade from v11 to v12

v12 is published as an ES module only, like NestJS 12 and commander 15. The API of v11 is unchanged; v12 also adds the features listed in the [changelog](https://github.com/Pop-Code/nestjs-console/blob/master/CHANGELOG.md) (prompts, typed options, parameter decorators, testing, shell completion...).

## CommonJS projects

Nothing changes: Node >= 22.12 (already required by v11) loads ES modules with `require()`, and TypeScript resolves the types with `"module": "commonjs"` or `"module": "nodenext"`.

```ts
// works in CommonJS and in ES modules
import { BootstrapConsole, ConsoleModule } from 'nestjs-console';
```

Node 22.12 to 22.x may print an `ExperimentalWarning` when a CommonJS project loads the package, it does not change the behavior.

## Deep imports

The package only exposes its main entry point. Replace the imports of internal files:

```ts
// before
import { ConsoleService } from 'nestjs-console/dist/service';
// after
import { ConsoleService } from 'nestjs-console';
```

## Jest

Jest does not load ES modules from CommonJS tests by default. This already applies to v11 with commander 15 (an ES module), and to NestJS 12.

Use one of these setups:

### Node >= 24.9: run Jest with the VM modules

```json
{
    "scripts": {
        "test": "node --experimental-vm-modules node_modules/jest/bin/jest.js"
    }
}
```

Jest can then `require()` ES modules. This works with NestJS 12.

### Node 22 with NestJS 9 to 11: compile the ES modules for Jest

Compile `nestjs-console` and `commander` to CommonJS with ts-jest:

```js
// jest.config.js
module.exports = {
    transform: {
        '^.+\\.ts$': 'ts-jest',
        '^.+/node_modules/(nestjs-console|commander)/.+\\.js$': ['ts-jest', { tsconfig: { allowJs: true } }]
    },
    transformIgnorePatterns: ['/node_modules/(?!(nestjs-console|commander)/)']
};
```

NestJS 12 cannot be compiled this way (it uses `import.meta`): with NestJS 12, use the first setup.

## New in v12

-   [Prompts](Prompts): ask the missing values, `PromptService`
-   [Typed options](Typed-options): `@ConsoleOption()`
-   [Parameter decorators and enhancers](Parameter-decorators-and-enhancers): `@Arg`, `@Opt`, `@Cmd`, pipes, guards, interceptors, filters
-   [Command settings](Command-settings): choices, env, aliases, help texts...
-   [Bootstrap options](Bootstrap-options): `run()`, the `cli` option
-   [Testing](Testing): `runCommand()`
-   [Shell completion](Shell-completion)
-   Bug fixes, see the [changelog](https://github.com/Pop-Code/nestjs-console/blob/master/CHANGELOG.md)
