## Variables

```bridge
set x int         // declare with explicit type (zero-initialized)
let y = 9         // declare with inferred type
const z int = 9   // compile-time constant
```

Use `set` when you want to declare a variable with an explicit type. Use `let` to infer the type from the initializer. Constants declared with `const` cannot be reassigned.

## Types

### Primitive Types

| Type     | Description            |
|----------|------------------------|
| `int`    | Integer                |
| `float`  | Floating-point number  |
| `string` | UTF-8 string           |
| `bool`   | Boolean (`true`/`false`) |
| `byte`   | Single byte            |

### Nullable Types

Append `?` to any type to make it nullable:

```bridge
set x int?   // x can be null
```

### Array Types

Append `[]` to any type to declare an array:

```bridge
let arr = [1, 2, 3]   // inline integer array
set buf byte[]        // byte array
```

### Function Types

```bridge
set fn func(int, int) int
```

## Functions

```bridge
func Add(a int, b int) int {
    return a + b
}
```

Functions can return multiple values and be assigned to variables. Anonymous functions (closures) are supported:

```bridge
let double = func(x int) int {
    return x * 2
}
```

## Control Flow

### Conditionals

```bridge
if condition {
    ...
} else if other {
    ...
} else {
    ...
}
```

### Loops

```bridge
loop { ... }              // infinite loop, use break or escape to exit
times 5 { ... }           // repeat exactly N times
while condition { ... }   // repeat while condition is true
each x [1, 2, 3] { ... }  // iterate over array elements; x is a pointer to the current element
```

### Breaking Out of Loops

```bridge
break    // exit the innermost breakable loop
escape   // exit all enclosing breakable loops at once
```

### Switch

```bridge
switch value {
    case 1: ...
    case 2: ...
    default: ...
}
```

## Custom Objects

Objects are declared with `obj` and can hold fields and function values:

```bridge
obj Point {
    x int
    y int
    dist func(self) float
}
```

The special `self` type in a method signature refers to the enclosing object instance:

```bridge
func MakePoint(x int, y int) Point {
    set p Point
    p.x = x
    p.y = y
    p.dist = func(s self) float {
        return Math::Sqrt(float(s.x*s.x + s.y*s.y))
    }
    return p
}
```

## Closures

Functions capture variables from their enclosing scope:

```bridge
func MakeCounter() func() int {
    let count = 0
    return func() int {
        count += 1
        return count
    }
}
```

## typeof

```bridge
Console::Printf("%s\n", typeof x)   // prints the runtime type name of x
```

## Annotations

| Annotation        | Description                                        |
|-------------------|----------------------------------------------------|
| `@Import(Module)` | Import all exported symbols from a stdlib module   |
| `@Journaled()`    | Mark the following declaration as exported         |

## Operators

Standard arithmetic (`+`, `-`, `*`, `/`, `%`), comparison (`==`, `!=`, `<`, `>`, `<=`, `>=`), logical (`&&`, `||`, `!`), and increment/decrement (`++`, `--`) operators are supported. Compound assignment operators (`+=`, `-=`, `*=`, `/=`) are also available.

## Namespace Access

Module functions are called with the `::` operator:

```bridge
@Import(Console)

Console::Printf("%d\n", value)
Console::Print("hello")
```
