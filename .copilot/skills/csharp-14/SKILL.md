---
name: csharp-14
description: >-
  Write, review, and modernize C# 14 code. USE FOR: C# 14-era features, C# 14 diagnostics, and C#
  14 compatibility builds under newer SDKs, including extension members, field-backed properties,
  null-conditional assignment, unbound-generic nameof, lambda modifiers, Span conversions, partial
  members, compound assignment, and file-based apps. For net11.0, own C# 14-era behavior and C#
  14-to-C# 15 migration boundaries. DO NOT USE FOR: ordinary C# work, C# 15-only features, or
  .NET 9-or-earlier work without a C# 14 feature, diagnostic, language-version pin, or compatibility
  question.
---

# C# 14

Use this skill to make defensible C# 14 decisions and compile or verify the resulting code.

## When to Use

- Code targets `net10.0` or explicitly uses `<LangVersion>14</LangVersion>` while the task concerns
  a C# 14 feature, diagnostic, or compatibility build. The TFM or `LangVersion` value alone is not
  sufficient.
- The request involves extension members, `field`-backed properties, null-conditional
  assignment, unbound generic `nameof`, lambda parameter modifiers, span conversions, partial
  constructors/events, compound-assignment overloads, or file-based app directives.
- Existing code can be simplified using a C# 14 feature without changing observable behavior.
- A build, migration, or source review exposes a C# 14 parser, overload-resolution, or
  compatibility change.
- A `net11.0` migration must preserve C# 14 behavior or identify where the C# 15 default changes
  parsing or lookup.
- A `net11.0` or C# 15 project uses a C# 14-era feature such as an extension property, `field`
  accessor, null-conditional assignment, or span conversion. Select this skill based on the
  feature, not only on the project's TFM.

## When Not to Use

- The code has no C# 14-specific problem. Use an ordinary C# or framework specialist instead.
- The task concerns C# 15 features. Use `csharp-15`.
- The task is primarily a broad .NET upgrade rather than a C# language feature migration. Route to
  the applicable upgrade skill.
- The code must retain C# 13 compatibility. Do not apply C# 14 syntax to it.

## Routing Boundaries

Language-version skills are feature-owned; a `net11.0` TFM alone must not select `csharp-15`.

- Route C# 14-era syntax and behavior to this skill even when a C# 15 compiler accepts it.
- Route collection-expression arguments, unions, closed hierarchies, extension indexers, labeled
  jumps, and preview memory-safety rules to `csharp-15`.
- If a task spans both versions, keep the changed or failing feature as the primary skill and
  consult the other skill only for its version-specific boundary.
- `LangVersion=14` under the .NET 11 SDK selects C# 14 syntax, not the .NET 10 compiler or runtime.
  Still account for .NET 11 compiler and runtime changes.

## Inputs

Discover project facts rather than requiring the user to provide them:

| Input | Required | How to find it |
| --- | --- | --- |
| Target framework | Yes | Inspect `TargetFramework` or `TargetFrameworks` |
| Language version | Yes | Inspect `LangVersion`; net10.0 defaults to C# 14 and net11.0 defaults to C# 15 |
| Feature | Yes | Identify the requested or failing C# 14 feature |
| Compiler diagnostics | For repairs | Use build output or a binlog when MSBuild is involved |
| Compatibility target | For migrations | Inspect CI matrices, package targets, and public API constraints |

Do not infer C# 14 availability from a newer SDK alone. The active language version controls
syntax, and the target framework does not automatically provide every new library API.
The TFM selects the default even under a newer SDK: `net10.0` remains C# 14, while `net11.0`
becomes C# 15. Pin `LangVersion=14` only for an explicit compatibility requirement, not merely
because the project uses a C# 14 feature that C# 15 still supports.

## Workflow

1. Confirm the active SDK, TFM, and `LangVersion`. `net10.0` defaults to C# 14 and `net11.0`
   defaults to C# 15, regardless of which newer SDK performs the build.
2. Identify the feature and read only the relevant reference:
   - Extension members: [references/extension-members.md](references/extension-members.md)
   - `field`, partial members, and assignment: [references/members-and-assignment.md](references/members-and-assignment.md)
   - Span conversions and lambda modifiers: [references/spans-and-lambdas.md](references/spans-and-lambdas.md)
   - File-based apps and breaking changes: [references/file-apps-and-compatibility.md](references/file-apps-and-compatibility.md)
3. Preserve source, binary, runtime, and nullability behavior. Do not refactor unrelated code.
4. Compile the smallest representative target. When the change affects overload resolution,
   include focused tests or compile probes for the ambiguous call shapes. For a `net11.0`
   migration, distinguish the normal C# 15 build from an explicitly pinned C# 14 build.
5. Report any required SDK, target-framework, package, or runtime dependency explicitly.
6. Do not claim compatibility with C# 13 or an older SDK after introducing C# 14 syntax.

## Core Rules

### Extension members

- Extension blocks belong in a top-level, nongeneric static class.
- A named receiver creates instance-like extension members; a receiver type without a name is
  valid only when the block contains static members.
- Real type members always win over extension members.
- Generic parameters used by the receiver belong on the `extension` declaration; member-only
  generic parameters belong on the member.
- Existing `this`-parameter extension methods remain valid. Converting one to block syntax can
  remain binary and source compatible when signatures are preserved.
- Extension blocks add static extension methods, properties, operators, and (from C# 15) indexers;
  do not attribute extension indexers to C# 14. A `net11.0` project using an extension indexer is
  a C# 15 task; route it to `csharp-15`.

### `field`-backed properties

- `field` inside a property accessor refers to the compiler-synthesized backing field.
- One or both accessors may have bodies; the other can retain auto-property syntax.
- Use `this.field` or `@field` to refer to an existing member named `field`.
- A local or nested-function parameter named `field` inside an accessor must be renamed or escaped
  to avoid collision.
- Ensure explicit struct initialization and default-value behavior remain correct after replacing
  a hand-written backing field.

### Null-conditional assignment

- `?.` and `?[]` can appear on the left side of assignment and compound assignment.
- The right-hand side is not evaluated when the receiver is null.
- `++` and `--` remain invalid with null-conditional access.
- Preserve side-effect ordering and do not rewrite it into code that evaluates the receiver or
  right-hand side more than once.

### `with(...)` collection elements

- In a C# 15 collection expression, `with(...)` is a C# 15 construction-argument element and belongs
  to `csharp-15`.
- In a C# 14-pinned compatibility build, treat the same spelling according to the C# 14 parse and
  invocation intent. If the element calls an existing method named `with`, use `@with(...)` when
  required by the .NET 11 compiler.
- Decide whether the intended behavior is construction configuration or an invocation before
  recommending either syntax or changing `LangVersion`.

### Other C# 14 features

- `nameof(UnboundGeneric<>)` returns the generic type name without arity, for example `List`.
- Parameter modifiers such as `out`, `ref`, `in`, `scoped`, and `ref readonly` can be used in a
  simple lambda without repeating explicit parameter types. `params` still requires explicit
  parameter types.
- Partial constructors and events require matching defining and implementing declarations. Only
  the constructor implementation may carry `base(...)` or `this(...)`; the event implementation
  must provide `add` and `remove`.
- Explicit compound-assignment operators update in place. If none is declared, the compiler uses
  the usual implicit binary-operator lowering.
- `Span<T>` and `ReadOnlySpan<T>` conversions participate in more overload and extension-receiver
  scenarios and can change the selected overload.

### File-based apps

- File-based directives beginning with `#:` and `#!` are supported by the .NET 10 and later SDKs
  for `dotnet run --file File.cs`; the C# compiler ignores them. In a directory containing a
  project, use `--file` to avoid passing `File.cs` as an argument to that project.
- .NET 11 adds SDK directives and capabilities beyond the original C# 14-era set, including
  `#:ref` and support for `#:include` file references. Consult the current reference instead of
  attributing every current file-app directive to the C# 14 language release.
- The same directives produce warnings in normal project-based compilation.
- Do not assume a project directive or package-reference syntax is valid C# outside file-based
  app invocation.

## Validation

Before finishing:

- [ ] The active TFM and language version support every C# 14 feature used.
- [ ] Skill ownership was selected from the feature or compatibility question, not the TFM alone.
- [ ] The smallest representative project or probe compiles.
- [ ] Extension-member lookup has no hidden real-member collision.
- [ ] Null-conditional assignment preserves skipped right-hand-side evaluation.
- [ ] Span-based overload changes were tested when the code has competing array, enumerable, or
      span overloads.
- [ ] A `net11.0` build was checked for C# 15 parsing and .NET 11 compiler changes, even when a
      separate C# 14 compatibility build remains pinned to `14`.
- [ ] `field` changes do not capture an existing identifier or alter initialization behavior.
- [ ] Partial declaration signatures, accessibility, modifiers, and initializer placement agree.
- [ ] The report identifies any compatibility limitation or failed verification truthfully.

## Diagnostic and Migration Quick Reference

| Diagnostic or symptom | C# 14 meaning |
| --- | --- |
| CS9258 | `field` in an accessor now binds to the synthesized backing field instead of an existing symbol. |
| CS9272 | A local or nested-function parameter named `field` conflicts with the contextual keyword. |
| New overload ambiguity after SDK upgrade | Span conversions made another overload applicable; inspect exact source types. |
| `array.Reverse()` behavior changed on older TFM | Span `Reverse` may now win and mutate in place; call `Enumerable.Reverse` explicitly when enumeration is intended. |
| `scoped` parsed as a lambda modifier | Escape an actual type named `scoped` as `@scoped`. |
| `extension` parsing differently | Escape an identifier where syntax permits; types and type parameters may not use the contextual keyword unescaped. |
| `partial` return type fails | Escape a type named `partial` as `@partial`. |
| `net11.0` unexpectedly accepts C# 15 syntax | The TFM default is C# 15. Set `LangVersion=14` only when C# 14 compatibility is an actual requirement. |
| CS9327 / CS9355 for a `with(...)` collection element | Under the .NET 11 compiler, use `@with(...)` when the intent is to invoke a method named `with`, even in a C# 14-pinned probe. |
| CS8352 for a span collection expression escaping a loop or block | The .NET 11 compiler applies declaration-block safe-context; hoist the span or store in an array. |

## Sources

- [C# 14 overview](https://learn.microsoft.com/dotnet/csharp/whats-new/csharp-14)
- [Configure C# language version](https://learn.microsoft.com/dotnet/csharp/language-reference/configure-language-version)
- [Extension members](https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/extension)
- [The field keyword](https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/field)
- [Assignment operators](https://learn.microsoft.com/dotnet/csharp/language-reference/operators/assignment-operator)
- [Partial members](https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/partial-member)
- [Built-in span conversions](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/built-in-types)
- [Lambda expressions](https://learn.microsoft.com/dotnet/csharp/language-reference/operators/lambda-expressions)
- [File-based app directives](https://learn.microsoft.com/dotnet/csharp/language-reference/preprocessor-directives#file-based-apps)
- [File-based apps](https://learn.microsoft.com/dotnet/core/sdk/file-based-apps)
- [C# compiler breaking changes in .NET 10](https://learn.microsoft.com/dotnet/csharp/whats-new/breaking-changes/compiler%20breaking%20changes%20-%20dotnet%2010)
- [C# compiler breaking changes in .NET 11](https://learn.microsoft.com/dotnet/csharp/whats-new/breaking-changes/compiler%20breaking%20changes%20-%20dotnet%2011)
