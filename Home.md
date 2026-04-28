**Bridge** is a general-purpose, strongly-typed compiled language designed to be easily embedded in other programs. It targets its own VM and follows a C-like syntax to keep code readable.

---

## Get Started

**[Installing the toolchain](toolchain)**
Build from source and use the install script

```sh
./build.sh
./install.sh
```

Then compile and run your first program:

```sh
bridgec hello.bridge && bridger hello.bb
```

```bridge
@Import(Console)

func Main(args string[]) {
    Console::Print("Hello, world!")
}
```

---

## Documentation

### Language

| Page | Description |
|------|-------------|
| [Language Reference](language-reference) | Types, variables, functions, objects, closures, annotations |
| [Flow Control](flow-control) | if/else, loop, times, while, each, break, escape, switch |
| [Packages](packages) | Creating, installing, and importing packages |

### Toolchain

| Page | Description |
|------|-------------|
| [Toolchain](toolchain) | `bridgec` and `bridger` CLI flags, build & install |

### Standard Library

| Module | Description |
|--------|-------------|
| [Console](stdlib-console) | Print to stdout, read from stdin |
| [Math](stdlib-math) | Math package |
| [Filesystem](stdlib-filesystem) | Read, write, and delete files |
| [Memory](stdlib-memory) | Low-level VM memory access |
