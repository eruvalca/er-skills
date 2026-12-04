# Preview memory-safety model

This feature is preview-only. Do not enable it unless the user explicitly opts in.

## Enable

```xml
<PropertyGroup>
  <LangVersion>preview</LangVersion>
  <Features>$(Features);updated-memory-safety-rules</Features>
  <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
</PropertyGroup>
```

The switches are independent:

- `LangVersion=preview` enables preview syntax and pointer relaxations.
- `updated-memory-safety-rules` enables requires-unsafe propagation.
- `AllowUnsafeBlocks` is required for unsafe code. Beginning with Visual Studio 2026 version 18.13,
  it is also required for both `unsafe` and `safe` declaration modifiers. The initial .NET 11
  compiler allowed the `safe` modifier without that option.

Do not use a not-yet-implemented `MemorySafetyRules` property.

## Requires-unsafe

With updated rules, `unsafe` on a member signature makes it requires-unsafe:

```csharp
public static unsafe int ReadInt32(byte* source)
{
    unsafe { return *(int*)source; }
}
```

Callers need an unsafe context:

```csharp
unsafe
{
    int value = ReadInt32(buffer);
}
```

To discharge the obligation, keep a safe signature, validate inputs, and keep the unsafe operation
inside the smallest possible block.

## Safe declarations

With updated rules, the compiler requires an explicit `safe` or `unsafe` choice for:

- Every `extern` method, including partial `LibraryImport` methods.
- Instance fields in explicit-layout or extended-layout types, and instance fields in types with a
  nonzero `StructLayoutAttribute.Pack` or `Size`, including sequential or auto layout.

Choose `safe` only when the declaration's contract preserves memory safety. Choose `unsafe` when the
caller must discharge or propagate a requires-unsafe obligation. Do not add `safe` to ordinary
declarations. It does not create a safe block.

## Unsafe expressions

```csharp
static readonly int Signature = unsafe(ReadSignature());
return await unsafe(ReadSignatureCoreAsync());
```

`unsafe(expression)` requires preview syntax and `AllowUnsafeBlocks`. It works in field initializers,
constructor initializers, awaited calls, and catch filters.

## Contracts and audit comments

For requires-unsafe members, document caller guarantees with the repository's established safety-
documentation convention. In generated code, use a concise `/// <safety>...</safety>` block if the
project already accepts it. Inside unsafe blocks, explain why the bounds and lifetime preserve
memory safety.
