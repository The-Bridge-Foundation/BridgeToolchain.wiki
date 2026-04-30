The `FFI` module lets Bridge programs call functions from native shared libraries (`.so`, `.dylib`, `.dll`) at runtime.

> **Platform note:** FFI uses `dlopen`/`dlsym` on Unix (Linux, macOS, FreeBSD). Windows support is yet to come.

## Import

```bridge
@Import(FFI)
```

---

## Functions

### `FFI::Load(path string) any`

Opens a shared library at `path`. Returns an opaque library handle, or `0` on failure.

```bridge
let lib = FFI::Load("./mylib.dylib")
```

---

### `FFI::Lookup(lib any, symbol string) any`

Looks up a symbol by name in an open library handle. Returns an opaque function handle, or `0` on failure.

```bridge
let fn = FFI::Lookup(lib, "add")
```

---

### `FFI::Call(fn any, args int64[]) int64`

Calls a native function with the given `int64` arguments. Returns the result as `int64`.

- All parameters must be passed as `int64`
- Maximum 8 arguments (as per CDecl specifications)
- Return value is always `int64`

```bridge
set parameters int64[] = [2, 3]
let result = FFI::Call(fn, parameters)
```

---

### `FFI::Close(lib any)`

Closes an open library handle and frees its resources.

```bridge
FFI::Close(lib)
```

---

## Full Example

Calling a C function `int64_t add(int64_t a, int64_t b)` from a shared library:

```bridge
@Import(FFI)
@Import(Console)

func Main() {
    let lib = FFI::Load("./mylib.dylib")
    let add = FFI::Lookup(lib, "add")
    set parameters int64[] = [2, 3]
    let res = FFI::Call(add, parameters)
    Console::Printf("%d\n", res)
    FFI::Close(lib)
}
```

Corresponding C source:

```c
#include <stdint.h>
int64_t add(int64_t a, int64_t b) { return a + b; }
```

---

## Limitations

- Only `int64` parameters and return values are supported. Floats, pointers, and structs require manual bit-casting.
- Maximum 8 arguments per call.
- No type checking at compile time.
