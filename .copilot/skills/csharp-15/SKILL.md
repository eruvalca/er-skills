---
name: csharp-15
description: >-
  Write, review, and modernize C# 15 code. USE FOR: collection-expression arguments, unions, closed
  hierarchies, extension indexers, labeled jumps, non-virtual static interface members, the
  opt-in memory-safety preview, C# 15 diagnostics, and C# 14-to-C# 15 migration boundaries.
  net11.0 or LangVersion 15/preview establishes compatibility but is not sufficient by itself.
  DO NOT USE FOR: ordinary net11.0 work, C# 14-era features, broad framework upgrades, or preview
  settings without an explicit feature request.
---

# C# 15

Use this skill to make defensible C# 15 decisions and compile or verify the resulting code.

## When to Use

- The request specifically involves collection-expression arguments, unions, closed hierarchies,
  extension indexers, labeled jumps, non-virtual static interface helpers, preview memory safety,
  or a C# 14-to-C# 15 behavior change.
- Code targets `net11.0`, uses `<LangVersion>15</LangVersion>`, or opts into preview language
  features while the task also concerns one of the C# 15-specific features above. The TFM or
  `LangVersion` value alone is not sufficient.
- A build or review mentions a C# 15-specific diagnostic in the matching feature context. Do not
  route generic occurrences of broad diagnostic codes without that context.
- Existing code uses patterns that C# 15 can replace, such as marker interfaces, OneOf-style
  result types, boolean or `goto` control-flow workarounds, or construct-then-add collections.

## When Not to Use

- The code has no C# 15-specific problem. Use an ordinary C# or framework specialist instead.
- The task uses only C# 14-era features in a `net11.0` project, such as extension methods,
  properties, or operators; `field`; null-conditional assignment; lambda parameter modifiers;
  partial members; compound assignment; or span conversions. Route those tasks to `csharp-14`.
- The task is a broad .NET or SDK upgrade rather than C# 15 language changes. Route to the
  applicable upgrade skill.
- The memory-safety preview is not relevant and the user has not opted in. Do not enable preview
  settings merely to "try" the feature.

## Routing Boundaries

Language-version skills are feature-owned; do not select this skill from `net11.0` alone.

- Route C# 14-era syntax and compatibility behavior to `csharp-14`, including code compiled under
  C# 15.
- Route the C# 15 delta listed above to this skill.
- If a task spans both versions, identify the changed or failing syntax first. Keep one primary
  skill and consult the other only for its boundary.
- `LangVersion=preview` is not automatically a C# 15-memory-safety request; require the matching
  syntax, diagnostic, or explicit `<Features>` opt-in.

## Inputs

Discover the project facts rather than requiring the user to provide them:

| Input | Required | How to find it |
| --- | --- | --- |
| Target framework | Yes | Inspect `TargetFramework` or `TargetFrameworks` |
| Language version | Yes | Inspect `LangVersion`; net11.0 defaults to C# 15 |
| C# 15 feature | Yes | Identify the requested or failing feature |
| Build diagnostics | For repairs | Use the project's build output or `binlog` if MSBuild is involved |

Do not report C# 15 support from `LangVersion=latest`; it is machine- and SDK-dependent.

## Workflow

1. Identify the C# 15 feature or C# 15 compatibility question before activating this skill.
   Confirm the project targets a compatible SDK. C# 15 is the default for `net11.0` in the .NET 11
   SDK, but the TFM alone does not make an unrelated task a C# 15 task.
2. Read `TargetFramework`, `TargetFrameworks`, `LangVersion`, and relevant `<Features>` settings.
   If active language version is uncertain, inspect the project or build it; do not permanently
   insert `#error`.
3. Choose the feature and read only the relevant reference:
   - Collection expression arguments: [references/collection-expressions.md](references/collection-expressions.md)
   - Union types: [references/union-types.md](references/union-types.md)
   - Closed hierarchies: [references/closed-hierarchies.md](references/closed-hierarchies.md)
   - Extension indexers and labeled jumps: [references/other-csharp-15.md](references/other-csharp-15.md)
   - Preview memory safety: [references/memory-safety.md](references/memory-safety.md)
4. Implement the smallest change that preserves existing behavior.
5. Compile a representative project or test target. Use the existing build/test tooling rather
   than adding one unless the repository has no runner.
6. If the feature needs preview settings or runtime types, state that dependency explicitly.
   Never enable preview memory-safety rules without a matching user opt-in.

## Core Rules

### Collection expression arguments

- `with(...)` must be the first collection-expression element.
- It passes constructor or collection-builder configuration arguments. Its arguments don't
  participate in overload resolution or generic type inference for an enclosing call; after the
  target type is fixed, they participate in constructor or collection-builder overload resolution.
- Arrays and spans reject `with(...)`. Use a `List<T>`, `HashSet<T>`, or a builder type instead.
- Arguments are evaluated before elements, from left to right. Spread enumeration can occur in
  a later phase; do not rely on enumeration side effects before later elements.
- A leading unescaped `with(...)` in a C# 15 collection expression is construction configuration.
  A call to an existing method named `with`, especially in a C# 14 compatibility build, may instead
  require `@with(...)`; route that C# 14 parsing or migration question to `csharp-14`.
- Determine the target type and intended interpretation before changing the spelling or language
  version.

### Union types

- A union represents a fixed set of case types. Prefer it for unrelated types or data that is
  "exactly one of" several alternatives.
- Pattern matching type patterns on a union tests `Value`; untyped property patterns test the union
  instance.
- Prefer a `null` arm in exhaustive switches. `_` and `var` arms can hide newly added cases.
- `default(U)` can contain null contents even when the compiler's null-state tracking assumes
  non-null values.
- Union types require `UnionAttribute` and `IUnion` from the target runtime. .NET 11 supplies them.

### Closed hierarchies

- `closed` restricts direct subclasses to the declaring assembly and module.
- A closed class is implicitly abstract and cannot be combined with `sealed`, `static`, or an
  explicit `abstract`.
- Direct subtypes determine exhaustiveness. Mark intermediate or leaf types `sealed` or `closed`
  when consumers must not extend them.
- Nullable input requires a `null` arm.
- A public closed hierarchy is an API commitment: adding a direct subtype can break exhaustive
  consumer switches.

### Extension indexers

- Extension indexers require a named receiver in an `extension(...)` block.
- An extension indexer cannot replace or hijack a real instance indexer.
- Extension indexers aren't considered for arrays or `string` and can't be captured in expression
  trees.
- Index/type inference considers the receiver and index arguments, not the assigned value.

### Labeled jumps

- `break label` may target an enclosing labeled loop or switch statement.
- `continue label` may target only an enclosing labeled loop.
- Place one label directly on the loop or switch. Give labeled constructs unique names.
- Jumps cannot leave a `finally` block or jump out of a lambda or local function.
- Prefer method extraction when it is clearer than nested labeled control flow.

### Preview memory safety

- Touch this feature only with an explicit opt-in.
- `LangVersion=preview` enables preview syntax and pointer relaxations. The separate
  `updated-memory-safety-rules` feature flag enables requires-unsafe propagation.
- `AllowUnsafeBlocks` is independently required for unsafe code. Beginning with Visual Studio 2026
  version 18.13, `unsafe` and `safe` declaration modifiers also require it; the initial .NET 11
  compiler allowed the `safe` modifier without that option.
- With updated rules enabled, `unsafe` on a member makes it requires-unsafe and flows the audit
  obligation to callers.
- `unsafe(expression)` narrows the unsafe context to one expression.
- Document requires-unsafe contracts with `<safety>` XML only after confirming the repository
  accepts that convention.

## Validation

Before finishing:

- [ ] The active TFM and language version are compatible with every feature used.
- [ ] Skill ownership was selected from a C# 15 feature or compatibility question, not the TFM
      alone.
- [ ] The change compiles with the repository's normal SDK.
- [ ] Exhaustive switches cover all cases and all null/default possibilities relevant to the code.
- [ ] Any union runtime dependency is available for every target framework.
- [ ] Preview-only settings are absent unless the request explicitly enables the preview.
- [ ] The final report includes any feature it could not compile or any diagnostic it could not
      reproduce.

## Diagnostic Quick Reference

Several diagnostic IDs in this table are shared with older language versions. Route to this skill
only when the diagnostic occurs in the C# 15 context described by its row.

| Diagnostic | C# 15 meaning |
| --- | --- |
| CS8121 | In a union pattern, the source expression is incompatible with every case type. |
| CS8509 | In a union or closed-hierarchy switch, a case or accessible subtype is missing. |
| CS8655 | In a union or closed-hierarchy switch, null contents are not handled. |
| CS8510 | In a union or closed-hierarchy switch, an arm is unreachable or subsumed. |
| CS0121 / CS0411 | In a collection-expression `with(...)` call, arguments can't disambiguate an enclosing overload or infer its type parameters. |
| CS9370 | A union declaration has no case types. |
| CS9380 | A type or alias uses `closed` as an identifier without escaping it as `@closed`. |
| CS9363 | Pointer-bearing member used outside an unsafe context in preview rules. |
| CS9376 | Requires-unsafe constructor used by an unconstrained `new()` or `struct` context. |
| CS9392 | A field requiring an explicit memory-safety choice lacks `unsafe` or `safe`. |
| CS9401 | A declaration modifier requires `AllowUnsafeBlocks` in a newer compiler. |
| CS0227 | Use this skill only when the diagnostic is part of investigating the updated memory-safety model; it is otherwise a general unsafe-code diagnostic. |

## Sources

- [C# 15 overview](https://learn.microsoft.com/dotnet/csharp/whats-new/csharp-15)
- [Collection expression arguments](https://learn.microsoft.com/dotnet/csharp/language-reference/operators/collection-expressions#collection-expression-arguments)
- [Union types](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/union)
- [Closed modifier](https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/closed)
- [Extension indexers](https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/extension#extension-indexers)
- [Labeled break and continue](https://learn.microsoft.com/dotnet/csharp/language-reference/statements/jump-statements)
- [Static interface members and runtime support](https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/interface#static-interface-members-and-runtime-support)
- [Preview memory safety](https://learn.microsoft.com/dotnet/csharp/language-reference/unsafe-code)
- [Unsafe-code diagnostics](https://learn.microsoft.com/dotnet/csharp/language-reference/compiler-messages/unsafe-code-errors)
- [Union and closed-hierarchy diagnostics](https://learn.microsoft.com/dotnet/csharp/language-reference/compiler-messages/union-declaration-errors)
- [Compiler breaking changes for .NET 11](https://learn.microsoft.com/dotnet/csharp/whats-new/breaking-changes/compiler%20breaking%20changes%20-%20dotnet%2011)
