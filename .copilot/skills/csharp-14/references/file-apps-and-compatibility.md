# File-based apps and compatibility

## File-based directives

File-based apps use SDK directives supported by .NET 10 and later:

```csharp
#!/usr/bin/env dotnet
#:property LangVersion=14

Console.WriteLine("Hello from a file-based app.");
```

- `dotnet run --file File.cs` explicitly invokes file-based app processing. Without `--file`, a
  project file in the current directory can cause `File.cs` to be passed to that project instead.
- `#!` is for a Unix shebang; the file also needs execute permission when invoked directly.
- `#:` directives configure the generated build.
- The C# compiler ignores these directives.
- Normal project compilation can emit a warning for them.

The C# 14 release introduced the file-based app workflow, but not every directive now accepted by
the SDK is part of the original C# 14 surface:

- `#:include` is available in .NET 11 and .NET SDK 10.0.300 or later.
- `#:ref` and direct compiled-DLL inclusion are available in .NET 11 and later.
- .NET 11 supports quoting property values with spaces and reference metadata on supported
  directives.

Treat directive availability as an SDK feature, not as a C# language-version guarantee.

Do not move arbitrary project configuration into a project source file unless it is intentionally
invoked as a file-based app.

## Compatibility changes

### Contextual keywords

- Inside an accessor, `field` now identifies synthesized backing storage. Use `this.field` or
  `@field` for another symbol.
- `extension` has special parsing. Prefer `@extension` to preserve existing identifiers and public
  API identity; rename only when escaping is unavailable or the identifier is intentionally changed.
- A type named `partial` may need `@partial` in return-type or type positions.
- A type named `scoped` used in a lambda parameter list may need `@scoped`.

### C# 15 and .NET 11 boundary

The TFM selects the language default: `net10.0` uses C# 14, while `net11.0` uses C# 15. Installing
the .NET 11 SDK does not change a `net10.0` project's default to C# 15.

Skill routing follows the feature, not the TFM alone. A `net11.0` project using `field`, an
extension property or operator, null-conditional assignment, span conversions, or another C# 14-era
feature remains a C# 14 task. Route only the C# 15 delta to `csharp-15`.

When a `net11.0` project must preserve C# 14 parsing, an explicit `LangVersion=14` can provide that
language boundary. It is not a blanket substitute for testing with the actual .NET 11 compiler:

- .NET 11 applies the corrected declaration-block safe context to span collection expressions even
  in a C# 14-pinned build.
- In the current .NET 11 compiler, escape a method named `with` as `@with` when calling it as a
  collection-expression element. A C# 14-pinned build can otherwise report CS9327 and CS9355.
  Under the C# 15 interpretation, an unescaped leading `with(...)` is collection construction
  configuration, not a method invocation; route that form to `csharp-15`.
- C# 15 interprets `union` and `closed` as contextual keywords in their declaration contexts. Escape
  existing identifiers or explicitly retain `LangVersion=14` when compatibility requires that
  older parse.
- Collection-expression construction arguments, extension indexers, unions, closed hierarchies, and
  labeled jumps belong to C# 15. Route those portions to `csharp-15`.

Other .NET 11 compiler checks can affect existing code independently of the C# 14 feature used:

- Synthesized `ref readonly` delegates and local functions may require
  `System.Runtime.InteropServices.InAttribute` to avoid CS0518.
- A statically interface-typed left operand of `&&` or `||` with a dynamic right operand reports
  CS7083; cast to the concrete type or `dynamic` only when that preserves intended binding.
- `nameof(this.Member)` or `nameof(base.Member)` in an attribute is invalid; use `nameof(Member)`.

### Span overload resolution

New conversions can make a formerly ignored span overload applicable or preferred. Inspect
argument source types, covariance, and mutability; compile and execute focused tests around the
call. Prefer explicit `AsSpan()` or `Enumerable` calls when the desired overload and semantics
would otherwise be ambiguous.

### Enumerators and diagnostics

C# 14-era compiler changes can report diagnostics for disposal methods used in pattern-based
`foreach` and prevent enumerators from resuming after disposal. If an upgrade surfaces these
changes, fix the enumerator/disposal contract rather than suppressing the warning.

## Minimum verification

For source migration:

1. Compile with C# 13 and C# 14 where both are supported.
2. For a `net11.0` migration, compile once with the normal C# 15 default and once with any proposed
   explicit C# 14 pin.
3. Diff diagnostics, selected overloads, and extension-member lookup.
4. Run behavior tests for span, mutation, and deferred-enumeration paths.
5. Build every target framework and language-version matrix supported by the repository.
