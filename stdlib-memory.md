
The `Memory` module provides low-level access to the Bridge VM's linear memory. Use it when you need manual allocation, raw byte manipulation, or interoperability with pointer-based data structures.

## Import

```bridge
@Import(Memory)
```

---

## Functions

### `Memory::Alloc(size int64) any`

Allocates `size` bytes of memory and returns a pointer to the start of the allocation. Returns `0` (null) if allocation fails.

```bridge
let ptr = Memory::Alloc(64)
```

---

### `Memory::Free(ptr any)`

Frees a pointer previously returned by `Memory::Alloc`. Freeing a null pointer or a pointer not returned by `Alloc` is undefined behavior.

```bridge
Memory::Free(ptr)
```

---

### `Memory::Copy(dst any, src any, size int64)`

Copies `size` bytes from `src` to `dst`. Regions must not overlap.

```bridge
Memory::Copy(dst, src, 32)
```

---

### `Memory::Set(ptr any, val byte, size int64)`

Fills `size` bytes starting at `ptr` with the byte value `val`. Equivalent to C's `memset`.

```bridge
Memory::Set(ptr, 0, 64)   // zero out 64 bytes
```

---

### `Memory::Size() int64`

Returns the total current size of the VM's linear memory in bytes.

```bridge
let total = Memory::Size()
Console::Printf("VM memory: %d bytes\n", total)
```

---

### `Memory::Len(ptr any) int64`

Reads the 8-byte little-endian length prefix stored at `ptr`. Bridge heap-allocated buffers (e.g. those returned by `Filesystem::ReadFile`) are prefixed with their length in this format.

```bridge
let data = Filesystem::ReadFile("file.bin")
let n = Memory::Len(data)
Console::Printf("file is %d bytes\n", n)
```

---

### `Memory::StrLen(str string) int64`

Returns the number of bytes in a null-terminated string, not counting the null terminator.

```bridge
let n = Memory::StrLen("hello")   // 5
```