# Installation

```bash
npm install nestjs-console
# or
yarn add nestjs-console
```

`commander` is installed with the package, you do not need to install it. Your project already has `@nestjs/common` and `@nestjs/core`.

## Requirements

| nestjs-console | NestJS (`@nestjs/common`, `@nestjs/core`) | commander (installed with it) | Node.js    |
| -------------- | ----------------------------------------- | ----------------------------- | ---------- |
| 12.x           | 9, 10, 11, 12                             | 11 to 15                      | >= 22.12.0 |
| 11.x           | 9, 10, 11, 12                             | 11 to 15                      | >= 22.12.0 |
| 10.x           | 9, 10, 11                                 | 11 to 13                      | >= 20.0.0  |

## CommonJS and ES modules

nestjs-console 12 is an ES module, like NestJS 12 and commander 15. It works in both kinds of projects:

-   **CommonJS projects** (the default of `nest new`): nothing to do. Node >= 22.12 loads ES modules with `require()`.
-   **ES module projects** (`"type": "module"`): import your own files with their `.js` extension, eg `import { AppModule } from './app.module.js'`.

The examples of this wiki use the CommonJS style (imports without extension).

Using Jest in a CommonJS project? Read [Jest](Upgrade-from-v11-to-v12#jest) first.

## TypeScript

Enable the decorators in `tsconfig.json` (already done by `nest new`):

```json
{
    "compilerOptions": {
        "experimentalDecorators": true,
        "emitDecoratorMetadata": true
    }
}
```

`emitDecoratorMetadata` is needed by the dependency injection of NestJS, and by [typed options](Typed-options).

Next: [Getting started](Getting-started)
