The `Filesystem` module provides basic file I/O operations. Functions that can fail return an error string, an empty string means success.

## Import

```bridge
@Import(Filesystem)
```

---

## Functions

### `Filesystem::Touch(path string) string`

Creates an empty file at `path`. If the file already exists it is truncated. Returns an error string on failure.

```bridge
let err = Filesystem::Touch("output.txt")
if err != "" {
    Console::Printf("error: %s\n", err)
}
```

---

### `Filesystem::DeleteFile(path string) string`

Deletes the file at `path`. Returns an error string on failure.

```bridge
let err = Filesystem::DeleteFile("output.txt")
```

---

### `Filesystem::WriteFile(path string, data byte[], len int) string`

Writes `len` bytes from `data` to `path`, replacing any existing content. Returns an error string on failure.

```bridge
// write a byte buffer to disk
let err = Filesystem::WriteFile("out.bin", buf, bufLen)
```

---

### `Filesystem::ReadFile(path string) byte[]`

Reads all bytes from the file at `path` and returns them as a `byte[]`. Returns null if the file cannot be read.

```bridge
let data = Filesystem::ReadFile("input.txt")
if data == null {
    Console::Print("could not read file")
}
```

---

## Example

```bridge
@Import(Console)
@Import(Filesystem)

func Main() {
    let err = Filesystem::Touch("hello.txt")
    if err != "" {
        Console::Printf("touch failed: %s\n", err)
        return
    }

    let data = Filesystem::ReadFile("hello.txt")
    if data == null {
        Console::Print("read failed")
        return
    }

    Console::Print("file read successfully")

    err = Filesystem::DeleteFile("hello.txt")
    if err != "" {
        Console::Printf("delete failed: %s\n", err)
    }
}
```
