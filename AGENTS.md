# AGENTS.md

## Cursor Cloud specific instructions

### Overview

`xxdz` is a single-file Node.js CLI tool (`index.js`) that produces hexdumps, similar to the Unix `xxd` utility. It has two dependencies: `commander` (CLI parsing) and `printj` (printf-style formatting).

### Node.js Version Requirement

**This project requires Node.js v10** (v10.24.1 recommended). Later Node versions (v12+) fail at module load time due to a `break` statement at line 644 that V8's eager parser rejects as `SyntaxError: Illegal break statement`. Node 10 uses lazy function compilation and only hits this error at runtime in the `-p` mode code path.

Use `nvm use 10` before running the tool. The default nvm alias is set to 10.

### Running the CLI

```bash
nvm use 10
echo "test data" | node index.js        # stdin hexdump (default)
node index.js <file>                     # file hexdump
echo "test" | node index.js -i           # C include style
echo "test" | node index.js -j           # JS array style
node index.js --help                     # show usage
```

### Known Issues

- The `-p` (postscript plain hex) mode crashes at runtime with `SyntaxError: Illegal break statement` — this is a pre-existing source code bug, not an environment issue.

### Lint / Test / Build

There are no lint, test, or build scripts configured in `package.json`. The project has no `scripts` section. No test framework is installed.

### Package Manager

Yarn (classic v1) is used — `yarn.lock` is present. Run `yarn install` to install dependencies.
