# AGENTS.md

## Cursor Cloud specific instructions

### Overview

`xxdz` is a single-file Node.js CLI tool (`index.js`) that produces hexdumps, similar to the Unix `xxd` utility. It has two dependencies: `commander` (CLI parsing) and `printj` (printf-style formatting).

### Node.js Version

Works with Node.js v10+ (tested on v10.24.1 and v22.22.0).

### Running the CLI

```bash
nvm use 10
echo "test data" | node index.js        # stdin hexdump (default)
node index.js <file>                     # file hexdump
echo "test" | node index.js -i           # C include style
echo "test" | node index.js -j           # JS array style
node index.js --help                     # show usage
```

### Lint / Test / Build

There are no lint, test, or build scripts configured in `package.json`. The project has no `scripts` section. No test framework is installed.

### Package Manager

Yarn (classic v1) is used — `yarn.lock` is present. Run `yarn install` to install dependencies.
