# Extension members

C# 14 allows extension blocks inside top-level, nongeneric static classes:

```csharp
public static class EnumerableExtensions
{
    extension<TSource>(IEnumerable<TSource> source)
    {
        public bool IsEmpty => !source.Any();

        public IEnumerable<TSource> Prepend(TSource item)
            => Enumerable.Prepend(source, item);
    }

    extension<TSource>(IEnumerable<TSource>)
    {
        public static IEnumerable<TSource> EmptySequence
            => Enumerable.Empty<TSource>();

        public static IEnumerable<TSource> operator +(
            IEnumerable<TSource> left,
            IEnumerable<TSource> right)
            => left.Concat(right);
    }
}
```

Use the first block as an instance extension:

```csharp
IEnumerable<int> values = [1, 2, 3];
bool empty = values.IsEmpty;
```

Use a receiver-only block for static extension members:

```csharp
var empty = IEnumerable<int>.EmptySequence;
```

## Rules

- Declare extension blocks only in top-level, nongeneric static classes.
- A named receiver is available to every instance member in the block.
- If a receiver has no name, all members in that block must be static.
- Real instance or static members on the extended type take precedence over extension members.
- Extension blocks do not create declaration scopes. Generated member signatures must be unique
  across the containing class.
- Put type parameters used by the receiver on the `extension` declaration. Put member-only type
  parameters on the member.
- Do not repeat a receiver type parameter on the member.
- Static extension members have receiver-type information encoded in their generated signatures.
- Classic `this`-parameter extension methods remain supported and compile to compatible calling
  patterns.
- Extension members cannot override behavior supplied by the extended type.

## C# 15 boundary

C# 14 extension blocks provide methods, properties, static members, and operators. C# 15 adds
extension indexers. If a `net11.0` task declares or resolves `this[...]` inside an extension block,
route that part of the work to `csharp-15`; do not describe it as a C# 14 feature.

When preserving a public extension API, compare metadata and call-site behavior before replacing
classic syntax with block syntax. Keep overload ordering and nullable annotations unchanged.
