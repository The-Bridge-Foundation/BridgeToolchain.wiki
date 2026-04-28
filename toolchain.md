The Bridge toolchain consists of three components: the compiler (`bridgec`), the runtime (`bridger`), and the library (`bridgelib`).

## Building

Requires Go 1.25 and LLVM 19.

```sh
./build.sh
```

## Installing

```sh
./install.sh
```

Installs `bridgec` and `bridger` to `~/.bridge/bin/` and appends them to your `PATH` via your shell config. Also sets the `$BRIDGEPATH` environment variable used for package resolution.

## bridgec - Compiler

Compiles `.bridge` source files to `.bb` binary objects.

```
bridgec [flags] <source.bridge>
```

| Flag           | Description                          |
|----------------|--------------------------------------|
| `--version`    | Print version information            |
| `--versionjson`| Print version information as JSON    |
| `-q`           | Quiet mode (suppress compiler output)|
| `--dumpllvm`   | Print generated LLVM IR to stdout    |
| `--printast`   | Print all AST nodes to stdout        |

### Example

```sh
bridgec hello_world.bridge   # produces hello_world.bb
```

## bridger - Runtime / VM

Executes `.bb` binary objects produced by `bridgec`.

```
bridger [flags] <file.bb>
```

| Flag           | Description                                    |
|----------------|------------------------------------------------|
| `--version`    | Print version information                      |
| `--versionjson`| Print version information as JSON              |
| `-q`           | Quiet mode (suppress runtime output)           |
| `--maxmemory`  | Maximum number of memory pages the VM may allocate |

### Example

```sh
bridgec hello_world.bridge && bridger hello_world.bb
```

## bridgelib - VM and constants library

This is the library that powers `bridger`, handles the bb files, and holds the version constants