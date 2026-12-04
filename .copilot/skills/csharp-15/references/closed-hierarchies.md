# Closed hierarchies

```csharp
public closed record class JobStatus;
public record class Queued : JobStatus;
public record class Running(int Percent) : JobStatus;
public record class Completed : JobStatus;
public sealed record class Failed(string Error) : JobStatus;
```

The closed type fixes its direct subtype set. Only the declaring assembly and module can add direct
subtypes. Consumers can switch exhaustively over the direct subtype set.

## Declaration

- Applies only to classes and record classes.
- A closed class is implicitly abstract.
- It cannot also be `sealed`, `static`, or explicitly `abstract`.
- Derivation is not transitive. A plain intermediate subtype can be derived from in another
  assembly; seal or close those leaves if needed.
- Generic direct subtypes must use every generic type parameter in the closed base specification.

```csharp
public closed record class Tree<T>;
public record class Leaf<T>(T Value) : Tree<T>; // OK
public record class Constant<U>(U Value) : Tree<int>; // Error
```

## Exhaustiveness

Handle direct descendants in a switch expression:

```csharp
static string Describe(JobStatus status) => status switch
{
    Queued => "queued",
    Running r => $"{r.Percent}% complete",
    Completed => "completed",
    Failed f => f.Error,
};
```

- For `JobStatus?`, add `null`.
- Indirect descendants are covered by their direct base arm.
- Put more-derived arms before less-derived arms.
- An inaccessible direct subtype can make the switch non-exhaustive. Add a base arm or expose the
  subtype consistently.
- Generic constructions can require base-arm handling when the compiler cannot prove which
  constructed subtype constructions exist.

Adding `closed` to a public class or adding a direct subtype is a breaking change for exhaustive
consumer switches.
