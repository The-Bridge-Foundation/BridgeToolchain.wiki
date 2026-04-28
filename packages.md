# Packages

Bridge supports user-defined packages that can be shared and reused across projects.

## Creating a Package

1. Write your Bridge source file and mark exported symbols with `@Journaled()`:

```bridge
@Journaled()
func Bar(a int, b int) int {
    return a + b
}
```

2. Compile to a `.bb` binary object:

```sh
bridgec mypackage.bridge
```

3. Create a `spec.json` alongside the `.bb` file describing the package's exports (name, function signatures, etc.).
```json
{
  "name": "Foo",
  "funcs": [
    { "name": "Bar", "params": ["int64", "int64"], "return": "int64" }
  ]
}
```

4. Place the directory containing `mypackage.bb` and `spec.json` into `$BRIDGEPATH/packages/(pkgname)/(semver)/`, exempli gratia `$BRIDGEPATH/packages/Foo/v1.0.0/`.

## Using a Package

Once a package is installed in `$BRIDGEPATH/packages/`, import it by name:

```bridge
@Import(Foo)

func Main() {
    let result = Foo::Bar(1, 2)
}
```

## BRIDGEPATH

The `$BRIDGEPATH` environment variable is set automatically by the install script. It points to the root directory where Bridge looks for packages. You can override it in your shell config to use a custom location.

```sh
export BRIDGEPATH=~/.bridge
```

Packages should be placed under `$BRIDGEPATH/packages/<PackageName>/`.

## Notable Annotations

| Annotation        | Purpose                                          |
|-------------------|--------------------------------------------------|
| `@Journaled()`    | Export a symbol so it is visible to importers    |
| `@Import(Name)`   | Bring all exported symbols of a module into scope|

Only top-level `func` and `obj` declarations can be annotated with `@Journaled()`.
