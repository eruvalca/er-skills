# Union types

```csharp
public record class Cat(string Name);
public record class Dog(string Name);

public union Pet(Cat, Dog);

Pet pet = new Dog("Rex");

string name = pet switch
{
    Cat c => c.Name,
    Dog d => d.Name,
};
```

## Declaration rules

- Case types can be classes, structs, interfaces, type parameters, nullable types, or unions.
- Value-type cases are boxed in the generated union struct.
- Generated unions implement `IUnion` and expose `Value`.
- A union body may contain methods, properties, operators, and interfaces, but not instance fields,
  auto-properties, or field-like events. It can't declare public single-parameter constructors.
  Other constructors must use a `this(...)` initializer that eventually calls a generated
  constructor.

Use a closed hierarchy instead when the cases share members or state and can form an inheritance
family. Use a union for unrelated or third-party types.

## Pattern behavior

| Pattern | What it tests |
| --- | --- |
| `Dog` or `Dog d` | Union contents |
| `Dog { ... }` | Contents type, then nested case pattern |
| `{ Name: ... }` | Union instance members or `Deconstruct` |
| `[...]` | Union instance count/indexer |
| `var` or `_` | Union instance |
| Constant, relational, or `null` | Union contents or nullable wrapper |

Do not write `x is TUnion`; it does not test whether the union has a value. Use `is not null`.
Untyped `{ }` matches a struct union instance even when `Value` is null.

## Exhaustiveness and null

Prefer an explicit `null` arm. It preserves newly added-case diagnostics:

```csharp
static string Describe(Pet? pet) => pet switch
{
    Dog d => d.Name,
    Cat c => c.Name,
    null => "no pet",
};
```

Avoid `_` for union switches because it can swallow a new case. `default(U)` can reach a switch
with null contents even if all case types are non-nullable.

## Conversions

- A case type implicitly converts to the union when it has a standard implicit conversion to a case.
- Union conversion is not chained with user conversions or another union conversion.
- Ambiguous source conversions produce an error.
- Explicit or lifted union conversions do not exist.
- For a nullable source such as `int?`, declare `int?` as a case rather than relying on `int`.

## Custom unions

Annotate a hand-written union with `UnionAttribute` and implement `IUnion`. Add one public
constructor or a public provider per case. With `TryGetValue` and `HasValue`, the compiler can
avoid boxing. All custom-union invariants must remain consistent:

- `Value` is null or a case-type instance.
- Creating from a case reports that case or null for null input.
- `HasValue` and `TryGetValue` agree with `Value`.
- Overlapping cases have creation and matching equivalence.
