# Members and assignment

## Field-backed properties

Use `field` to access the compiler-synthesized property storage:

```csharp
public string Message
{
    get;
    set => field = value ?? throw new ArgumentNullException(nameof(value));
}

public string Email
{
    get;
    set => field = value?.Trim().ToLowerInvariant() ?? string.Empty;
}
```

Either accessor can have a body:

```csharp
public SqlConnection Connection
{
    get => field ??= CreateConnection();
    private set;
}
```

Guard against two migration hazards:

- In an accessor, unescaped `field` binds to the synthesized storage, even when the type also has
  a member named `field`. Use `this.field` or `@field` for that existing member.
- Locals and nested-function parameters named `field` conflict in the accessor. Rename them or use
  an escaped identifier.

## Partial constructors and events

Partial constructors and events need a defining declaration and an implementing declaration:

```csharp
public partial class Service
{
    public partial Service(string name);
    public partial event EventHandler? Started;
}

public partial class Service
{
    public partial Service(string name)
        => Name = name;

    public partial event EventHandler? Started
    {
        add => _started += value;
        remove => _started -= value;
    }

    private EventHandler? _started;
    public string Name { get; }
}
```

- Signatures, accessibility, and modifiers must agree.
- Only the implementing constructor declaration can contain a `this(...)` or `base(...)`
  initializer.
- A partial event defining declaration is field-like; its implementation supplies both accessors.
- Primary-constructor syntax can occur in only one partial type declaration.
- Partial remains disallowed on static constructors and finalizers.

## Null-conditional assignment

```csharp
customer?.Order = GetCurrentOrder();
customer?.Score += CalculateDelta();
items?[index] = value;
```

When the receiver is null, the target and the right-hand side are not evaluated. This rule applies
to assignment and compound assignment. Null-conditional increment and decrement are not allowed.

## User-defined compound assignment

An explicit operator can perform in-place updates:

```csharp
public void operator +=(Item item)
{
    // Update existing storage without allocating a replacement.
}
```

The exact operand and containing-type rules remain those of operator overloading. If no explicit
compound operator exists, the compiler lowers through the corresponding binary operator and
assignment as before.
