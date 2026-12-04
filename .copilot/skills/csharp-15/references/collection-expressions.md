# Collection expression arguments

Use `with(...)` only as the first element:

```csharp
List<string> names = [with(capacity: 100), "Ada", "Grace"];
HashSet<string> set = [with(StringComparer.OrdinalIgnoreCase), "A", "a"];
```

This is the C# 15 interpretation: an unescaped leading `with(...)` configures collection
construction. In a C# 14 compatibility build, or when the source intends to invoke an existing
method named `with`, use the C# 14 compatibility behavior (`@with(...)` may be required) and route
the parsing decision to `csharp-14`. Do not infer intent from the spelling alone.

## Binding rules

| Target | Behavior |
| --- | --- |
| Ordinary collection implementing `IEnumerable<T>` | Resolves accessible instance constructors. Named and `params` arguments work. |
| `[CollectionBuilder(typeof(B), "Create")]` type | Resolves `Create` overloads while conceptually removing the final span parameter. Put configuration parameters before that span. |
| `IEnumerable<T>`, `IReadOnlyCollection<T>`, `IReadOnlyList<T>` | Only empty `with()` is allowed and means no argument. |
| `ICollection<T>`, `IList<T>` | Empty `with()` or `with(int capacity)`; the compiler constructs `List<T>`. |
| Array or span target | Always errors with `with(...)`. |

Types with constructors that require arguments now work only when the expression has `with(...)`:

```csharp
public class NamedValues(string name) : List<int>
{
    public string Name { get; } = name;
}

NamedValues readings = [with("temperature"), 18, 21, 24];
// NamedValues bad = [18, 21, 24]; // Error
```

`with(...)` arguments participate only after the target type is fixed. They do not select
candidate target types, participate in enclosing-call overload resolution, or infer generic type
arguments. Once the target is fixed, they participate in overload resolution for its constructor or
collection-builder method.

## Pitfalls

- Do not put `with(...)` after another element.
- Do not pass `dynamic` or `__arglist` arguments.
- Do not use `with(...)` for arrays or spans.
- Named constructor arguments are clearer than ambiguous `default` or numeric arguments.
- Dictionary expression syntax remains separate from C# 15 collection-expression arguments.
