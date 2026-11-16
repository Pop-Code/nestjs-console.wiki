# Upgrade from v10 to v11

v11 adds support for **NestJS 12** and **commander 14 / 15**. The public API (`ConsoleModule`, `ConsoleService`, `BootstrapConsole`, `@Console`, `@Command`) is unchanged.

## Node.js >= 22.12.0 is required

NestJS 12 and commander 15 are published as ES modules only. nestjs-console is still built as CommonJS and loads them with Node's native `require(esm)`, which is available without a flag from Node 22.12. Node 20 is end-of-life and no longer supported.

```bash
npm install nestjs-console@^11 --save
# or
yarn add nestjs-console@^11
```

Your application can be either CommonJS or ESM: in both cases the same NestJS module instances are shared with nestjs-console.

## Testing your commands with Jest

If your project uses NestJS 12, Jest has to load ESM-only packages from CommonJS test files. Jest 30 supports this natively on **Node >= 24.9**, with the VM modules flag enabled:

```json
{
    "scripts": {
        "test": "node --experimental-vm-modules --no-warnings=ExperimentalWarning node_modules/jest/bin/jest.js"
    }
}
```

On Node 22, Jest cannot load NestJS 12 this way. Run your test suite on Node 24+ (or use Jest's full ESM mode).

## Still on NestJS 9, 10 or 11?

These versions are still accepted as peer dependencies, so you can upgrade nestjs-console without upgrading NestJS. Only the Node.js requirement changes.
