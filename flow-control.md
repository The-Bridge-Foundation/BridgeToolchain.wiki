## Conditionals

### if / else if / else

```bridge
if condition {
    ...
} else if other {
    ...
} else {
    ...
}
```

The `else` branch can omit braces when it contains a single statement:

```bridge
if x > 0
    Console::Print("positive")
```

---

## Loops

Bridge has four distinct loop constructs. All of them respond to `break` and `escape`.

### loop

Runs forever until `break` or `escape` is encountered.

```bridge
loop {
    Console::Print("tick")
    break
}
```

### times

Repeats a block exactly N times. N can be a literal or a variable.

```bridge
times 5 {
    Console::Print("hello")
}

let n = 10
times n {
    Console::Print("repeat")
}
```

### while

Repeats while a boolean condition holds.

```bridge
while x < 100 {
    x += 1
}
```

### each

Iterates over every element of an array. The loop variable is a **pointer** to the current element.

```bridge
each x [1, 2, 3] {
    Console::Printf("%d\n", $x)
}
```

You can also pass a variable name instead of an inline array:

```bridge
let arr = [10, 20, 30]
each x arr {
    Console::Printf("%d\n", $x)
}
```

---

## Breaking Out of Loops

### break

Exits the **innermost** breakable loop (`loop`, `times`, `while`, or `each`).

```bridge
loop {
    times 5 {
        break       // exits `times`, stays inside `loop`
    }
    Console::Print("still in loop")
    break           // exits `loop`
}
```

### escape

Exits **all** enclosing breakable loops at once, regardless of nesting depth.

```bridge
loop {
    while true {
        each x [0, 0, 0] {
            escape  // exits each, while, and loop in one step
        }
    }
}
Console::Print("after all loops")
```

---

## Switch

Matches a value against a list of cases. Falls through to `default` if no case matches.

```bridge
switch value {
    case 1:
        Console::Print("one")
    case 2:
        Console::Print("two")
    default:
        Console::Print("other")
}
```

Cases do not fall through to the next case automatically.

---

## Loop Nesting Example

```bridge
@Import(Console)

func Main() {
    loop {
        Console::Print("outer")
        times 3 {
            Console::Print("middle")
            while true {
                Console::Print("inner")
                each x [0, 0] {
                    Console::Print("each")
                    break           // exits each
                }
                escape              // exits while AND times AND loop
            }
        }
    }
    Console::Print("done")
}
```
