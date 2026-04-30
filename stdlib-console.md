The `Console` module provides functions for writing to and reading from standard I/O.

## Import

```bridge
@Import(Console)
```

---

## Functions

### `Console::Print(str string)`

Writes `str` followed by a newline to stdout.

```bridge
Console::Print("Hello, world!")
```

---

### `Console::Printf(format string, ...) int32`

Writes a formatted string to stdout using C-style format verbs. Returns the number of bytes written.

| Verb | Expected type          |
|------|------------------------|
| `%d` | integer                |
| `%f` | float                  |
| `%e` | float (scientific)     |
| `%g` | float (shortest form)  |
| `%s` | string                 |

```bridge
Console::Printf("x = %d, pi = %f\n", x, 3.14)
```

---

### `Console::Read() string`

Reads a single whitespace-delimited token from stdin and returns it as a string.

```bridge
let input = Console::Read()
Console::Printf("you typed: %s\n", input)
```

---

### `Console::Scanf(format string, ...) int32`

Reads from stdin and sets the provided variables following the provided format verbs.

```bridge
set a,b int
Console::Scanf("%d %d\n", $a, $b)
```

---

## Example

```bridge
@Import(Console)

func Main(args string[]) {
    Console::Print("Enter a number:")
    let n = Console::Read()
    Console::Printf("Got: %s\n", n)
}
```
