# Other C# 15 features

## Extension indexers

Declare an indexer in an extension block with a named receiver:

```csharp
public static class SequenceIndexer
{
    extension(IEnumerable<int> sequence)
    {
        public int this[int index] => sequence.ElementAt(index);
    }
}
```

An extension indexer supports get/set, ref return accessors, attributes, scoped parameters, and
params parameters. It cannot be abstract, virtual, override, new, sealed, partial, protected, or
init-only. Every generic extension-block parameter must appear in the receiver or index parameters.

Lookup order is instance indexer, implicit Index/Range instance support, extension indexer, then
implicit Index/Range extension support. Real instance indexers win.

Extension indexers aren't considered for arrays or `string`. They can't be captured in expression
trees, used with `base[...]`, or applied to a type rather than a value. Assigned values do not
participate in type inference.

## Labeled break and continue

```csharp
outer: for (int row = 0; row < 10; row++)
{
    for (int column = 0; column < 10; column++)
    {
        if (row == column) continue outer;
        if (column == 9) break outer;
    }
}
```

- `break label` targets the nearest enclosing labeled loop or switch statement.
- `continue label` targets an enclosing labeled loop only.
- The label must be on the statement immediately after it.
- Labels cannot leave `finally`, lambdas, or local functions.
- Labels share goto-name scope rules. Use unique names within overlapping scopes.
- IDE0410 can recommend this syntax for boolean or goto workarounds. It defaults to enabled.

## Non-virtual static interface members on older runtimes

```csharp
public interface IMeasurement
{
    public static double ToMeters(double centimeters) => centimeters / 100;
}
```

Call static interface helpers on the interface, not an implementation. This support does not extend
instance default implementations, static abstract/virtual members, or protected interface members
on runtimes that lack default-interface-method support.
