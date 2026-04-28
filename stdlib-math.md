
The `Math` module provides common mathematical operations. All parameters and return values are `f64`.

## Import

```bridge
@Import(Math)
```

---

## Functions

### Arithmetic

| Function                          | Description               |
|-----------------------------------|---------------------------|
| `Math::Abs(x f64) f64`            | Absolute value            |
| `Math::Sqrt(x f64) f64`           | Square root               |
| `Math::Pow(base f64, exp f64) f64`| Exponentiation            |

### Rounding

| Function                    | Description                      |
|-----------------------------|----------------------------------|
| `Math::Floor(x f64) f64`    | Round down to nearest integer    |
| `Math::Ceil(x f64) f64`     | Round up to nearest integer      |
| `Math::Round(x f64) f64`    | Round to nearest integer         |

### Comparison

| Function                        | Description          |
|---------------------------------|----------------------|
| `Math::Min(a f64, b f64) f64`   | Smaller of two values|
| `Math::Max(a f64, b f64) f64`   | Larger of two values |

### Trigonometry

All angles are in radians.

| Function                  | Description |
|---------------------------|-------------|
| `Math::Sin(x f64) f64`    | Sine        |
| `Math::Cos(x f64) f64`    | Cosine      |
| `Math::Tan(x f64) f64`    | Tangent     |

### Logarithms

| Function                   | Description           |
|----------------------------|-----------------------|
| `Math::Log(x f64) f64`     | Natural logarithm     |
| `Math::Log2(x f64) f64`    | Base-2 logarithm      |
| `Math::Log10(x f64) f64`   | Base-10 logarithm     |

### Constants

| Function          | Value          |
|-------------------|----------------|
| `Math::Pi() f64`  | π ≈ 3.14159…  |
| `Math::E() f64`   | e ≈ 2.71828…  |

---

## Examples

```bridge
@Import(Math)
@Import(Console)

func Main() {
    // Circle area
    let r = 5.0
    let area = Math::Pi() * Math::Pow(r, 2.0)
    Console::Printf("Area: %f\n", area)

    // Hypotenuse
    let a = 3.0
    let b = 4.0
    let c = Math::Sqrt(Math::Pow(a, 2.0) + Math::Pow(b, 2.0))
    Console::Printf("Hypotenuse: %f\n", c)

    // Clamp a value between 0 and 1
    let v = 1.7
    let clamped = Math::Min(1.0, Math::Max(0.0, v))
    Console::Printf("Clamped: %f\n", clamped)
}
```
