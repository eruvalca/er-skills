# Spans and lambda parameters

## Implicit span conversions

C# 14 defines first-class conversions involving one-dimensional arrays, `Span<T>`, and
`ReadOnlySpan<T>`:

- `E[]` to `Span<E>`
- `E[]` to `ReadOnlySpan<U>` for identity or covariance-compatible element conversion
- `Span<E>` to `ReadOnlySpan<U>` for identity or covariance-compatible conversion
- `ReadOnlySpan<E>` to `ReadOnlySpan<U>` for identity or covariance-compatible conversion
- `string` to `ReadOnlySpan<char>`

The conversions also apply to extension receivers and generic inference. They are not considered
for method-group conversions.

Because more overloads become applicable, upgrade probes must include competing:

- array and span overloads,
- enumerable and span overloads,
- `Span<T>` and `ReadOnlySpan<T>` overloads,
- generic collection and generic span overloads.

Do not resolve ambiguity by adding an arbitrary cast. Make the intended receiver and mutability
explicit, usually with `AsSpan()` for mutating operations or by selecting `ReadOnlySpan<T>` for
read-only operations.

When C# 14 or newer is combined with a target older than .NET 10 and a `System.Memory` reference,
`array.Reverse()` can bind to the span extension and reverse in place instead of binding to
`Enumerable.Reverse`. That combination is unsupported. Use `Enumerable.Reverse(array)` when
deferred, non-mutating enumeration is intended.

## .NET 11 compiler boundary

The .NET 11 compiler makes the ref-safe context of a `Span<T>` or `ReadOnlySpan<T>` collection
expression the declaration block. This compiler fix applies even when the source is explicitly
pinned to C# 14:

```csharp
scoped Span<int> result = default;
foreach (int value in values)
{
    Span<int> current = [value];
    if (value == 1)
    {
        result = current; // CS8352: current cannot escape its declaration block
    }
}
```

Hoist the span to a scope where the assignment is valid, or use an array-backed value and convert it
to a span after leaving the loop. Do not "fix" this by widening an unrelated `scoped` annotation.

## Lambda parameter modifiers

Modifiers can be used without repeating parameter types:

```csharp
delegate bool TryParse<T>(string text, out T result);

TryParse<int> parse = (text, out result) =>
    int.TryParse(text, out result);
```

Supported parameter modifiers include `ref`, `out`, `in`, `scoped`, and `ref readonly`. The `params`
modifier still requires an explicitly typed parameter list.

`scoped` is now treated as a modifier in a lambda parameter list. Escape a real type named
`scoped` as `@scoped`.

## `nameof` with unbound generic types

```csharp
string name = nameof(List<>); // "List"
```

Use this when only the generic type's unbound name is needed. Do not add type arguments solely to
make older compilers accept `nameof`.
