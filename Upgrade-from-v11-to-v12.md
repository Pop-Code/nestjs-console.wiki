## nestjs-console v12

v12 is published as an ES module only, like NestJS 12 and commander 15. The API of v11 is unchanged; v12 also adds the features listed in the [changelog](https://github.com/Pop-Code/nestjs-console/blob/master/CHANGELOG.md) (prompts, typed options, parameter decorators, testing, shell completion...).

### CommonJS projects

Nothing changes: Node >= 22.12 (already required by v11) loads ES modules with `require()`, and TypeScript resolves the types with `"module": "commonjs"` or `"module": "nodenext"`.

```ts
// works in CommonJS and in ES modules
import { BootstrapConsole, ConsoleModule } from 'nestjs-console';
```

Node 22.12 to 22.x may print an `ExperimentalWarning` when a CommonJS project loads the package, it does not change the behavior.

### Deep imports

The package only exposes its main entry point. Replace the imports of internal files:

```ts
// before
import { ConsoleService } from 'nestjs-console/dist/service';
// after
import { ConsoleService } from 'nestjs-console';
```

### Jest

Jest does not load ES modules from CommonJS tests by default. This already applies to v11 with commander 15 (an ES module), and to NestJS 12.

Use one of these setups:

-   Run Jest with `node --experimental-vm-modules node_modules/jest/bin/jest.js` on Node >= 24.9, where Jest supports `require()` of ES modules
-   Or compile `nestjs-console` and `commander` to CommonJS in Jest (works on Node 22):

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

NestJS 12 itself cannot be compiled this way (it uses `import.meta`), use the first setup with NestJS 12.
