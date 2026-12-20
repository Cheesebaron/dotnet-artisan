# .NET Releases

Check the project's target framework (TFM) for API availability and its default C# version. Respect any explicit `LangVersion` setting. CLI features depend on the selected SDK, not just the TFM.

## Version Matrix

| TFM | Default C# | [Support ends](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core) | Status |
|-----|-----|---------|--------|
| net8.0 | 12 | LTS (Nov 10, 2026) | Out of support |
| net9.0 | 13 | STS (Nov 10, 2026) | Out of support |
| net10.0 | 14 | LTS (Nov 14, 2028) | Stable (Nov 11, 2025) |
| net11.0 | 15 | STS (Nov 14, 2028) | Stable (Nov 10, 2026) |

## C# 14 Features (net10.0)

### Extension members (`extension` blocks)

New syntax for extension properties, static extension methods, and extension operators. Replaces the old `static class` pattern for new extension member types.

```csharp
implicit extension EnumerableExtensions for IEnumerable<TSource>
{
    public bool IsEmpty => !this.Any();
}

explicit extension EnumerableStaticExtensions for IEnumerable<TSource>
{
    public static IEnumerable<TSource> Identity => [];
}
```

### `field` keyword in properties

Access compiler-generated backing field without declaring one explicitly.

```csharp
public string Name
{
    get;
    set => field = value ?? throw new ArgumentNullException(nameof(value));
}
```

### Null-conditional assignment

```csharp
customer?.Order = GetCurrentOrder();  // Only assigns if customer is not null
customer?.Score += 10;                // Compound assignment works too
```

### Other C# 14 features

- **`nameof` with unbound generics**: `nameof(List<>)` returns `"List"`
- **Implicit `Span<T>` conversions**: first-class `Span<T>`/`ReadOnlySpan<T>` support with implicit conversions
- **Lambda parameter modifiers**: `(text, out result) => Int32.TryParse(text, out result)` without type annotations
- **Partial constructors and events**: complements partial methods/properties from C# 13
- **User-defined compound assignment**: custom `+=`, `-=` operators
- **User-defined `++`/`--` operators**

### C# 14 breaking changes

`Span<T>` overloads now applicable in more scenarios. `Enumerable.Reverse` on arrays may resolve to `MemoryExtensions.Reverse` (in-place) when targeting pre-net10.0 with C# 14. Use `ReadOnlySpan<T>` over `Span<T>` for overload safety.

## C# 15 Features (net11.0)

[C# 15](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-15) is the default for `net11.0` projects using the .NET 11 SDK. No language version override is needed for the released features below.

### Union types (`union` declarations)

Use a [union](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/union) to group existing types without a common base class. Each case converts implicitly to the union. Switch on the union itself, not its `Value` property, so the compiler can check that you handled every case.

```csharp
// Unrelated types: no shared base class or interface, and different members
public record Dog(string Name) { public string Bark() => "Woof!"; }
public record Cat(string Name) { public string Meow() => "Meow!"; }
public record Bird(string Name) { public string Chirp() => "Tweet!"; }

public union Pet(Cat, Dog, Bird);
```

```csharp
// Implicit conversion from a case type
Pet pet = new Dog("Rex");

// Exhaustive: each arm gets the concrete type and its own API; no `_` arm needed
string sound = pet switch
{
    Dog dog => dog.Bark(),
    Cat cat => cat.Meow(),
    Bird bird => bird.Chirp(),
};
```

- **Null handling**: `default(Pet)` has null contents even though all three case types are non-nullable. Add a `null` arm when default or nullable values can reach the switch. Unlike `_`, it preserves warnings for new cases.
- **Storage**: The generated `[Union]` struct implements `IUnion` and stores an `object? Value`, boxing value-type cases. A custom `[Union]` class or struct can use different storage and implement `HasValue`/`TryGetValue` for non-boxing access.
- **Members**: A `union` body can include methods and computed properties, but not instance fields, auto-properties, or field-like events. The compiler generates the public single-argument constructors. Additional constructors must delegate to a generated one via `this(...)`.

### Closed hierarchies (`closed`)

Use a `closed` class or record when you own the hierarchy and want shared behavior. The base is implicitly abstract. Only types in the same assembly can derive from it directly, so the compiler can check switches against all direct descendants.

```csharp
public closed record Payment
{
    public string Description => this switch
    {
        Cash => "Cash",
        Card card => $"Card ending in {card.LastFour}",
    };
}

public sealed record Cash : Payment;
public sealed record Card(string LastFour) : Payment;
```

The restriction isn't transitive. Mark intermediate types `closed` to extend exhaustiveness checking, or `sealed` to prevent further derivation.

### Collection expression arguments (`with(...)`)

Place `with(...)` first to pass arguments to the collection's constructor or factory method.

```csharp
List<string> names = [with(capacity: 100), "Alice", "Bob"];
HashSet<string> set = [with(StringComparer.OrdinalIgnoreCase), "Hello", "HELLO"];
```

### Extension indexers

Declare an indexer in an `extension` block with a named receiver. Here `items[index]` may enumerate the sequence, just like `ElementAt`.

```csharp
public static class SequenceExtensions
{
    extension<T>(IEnumerable<T> items)
    {
        public T this[int index] => items.ElementAt(index);
    }
}
```

### Other C# 15 features

- **Labeled `break` and `continue`**: Label an enclosing loop with `outer:` and use `break outer;` to exit it or `continue outer;` to start its next iteration. A labeled `break` can also target an enclosing `switch` statement.
- **Static interface members**: Non-virtual static helpers now work on older runtimes without default interface implementation support. `static abstract`, `static virtual`, and default instance implementations still require runtime support.

**Preview only**: The [memory safety changes](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-15#memory-safety) are not part of the C# 15 defaults. New syntax and pointer relaxations require `LangVersion=preview`; the updated caller obligations also require the `updated-memory-safety-rules` compiler feature.

## .NET 10 Runtime and Library Highlights

- **JIT**: Array interface devirtualization, improved inlining (try-finally can inline), better loop inversion, stack allocation of closures
- **NativeAOT**: Type preinitializer supports all `conv.*`/`neg` opcodes
- **Arm64**: Dynamic write-barrier switching (8-20% GC pause improvement)
- **Crypto**: Post-quantum cryptography (ML-DSA, HashML-DSA, Composite ML-DSA), AES KeyWrap with Padding
- **Networking**: `WebSocketStream`, TLS 1.3 on macOS
- **JSON**: Disallow duplicate properties, strict serialization, `PipeReader` support
- **SDK**: `dotnet tool exec` for one-shot execution, file-based apps with publish + AOT, container images from console apps

## .NET 10 Framework Highlights

- **ASP.NET Core 10**: Blazor WASM preloading, passkey support for Identity, OpenAPI enhancements, minimal API updates
- **EF Core 10**: Named query filters (multiple filters per entity, selective disabling), LINQ enhancements, performance improvements
- **MAUI 10**: MediaPicker multi-file selection, WebView request interception, Android API 35/36 support
- **SDK**: `dotnet test` with Microsoft.Testing.Platform, `--cli-schema` introspection, native tab-completion scripts

## .NET 11 Runtime and Library Highlights

Highlights from [What's new in .NET 11](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-11/overview):

- **[Mobile runtime](https://learn.microsoft.com/en-us/dotnet/core/compatibility/maui/11/mobile-runtime-replacement)**: CoreCLR replaces Mono as the default runtime for Android, iOS, tvOS, and Mac Catalyst in both Debug and Release builds. Mono is no longer supported on these targets. Remove `UseMonoRuntime=true` from .NET 11 builds to avoid `NETSDK1242`.
- **Runtime Async**: The runtime can manage async suspension and resumption for cleaner stack traces and lower overhead. The runtime libraries use it; `net11.0` apps can opt in with `<Features>runtime-async=on</Features>`.
- **JIT and Native AOT**: More bounds checks and redundant branches are eliminated. Native AOT uses a shared helper for faster interface dispatch.
- **Hardware**: The x86/x64 minimum rises to `x86-64-v2`. Windows Arm64 requires LSE; Linux and Apple Arm64 minimums are unchanged.
- **LINQ**: `FullJoin` and tuple-returning `Join` and `GroupJoin` overloads are available on `Enumerable`, `Queryable`, and `AsyncEnumerable`.
- **JSON and compression**: `System.Text.Json` supports C# and F# unions and JSON Lines output. `System.IO.Compression` adds Zstandard and validates CRC32 when reading ZIP entries.
- **Validation**: Use `AsyncValidationAttribute`, `IAsyncValidatableObject`, and `Validator.ValidateObjectAsync` for asynchronous data annotation validation.

## .NET 11 SDK and Framework Highlights

- **[CLI and build](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-11/sdk)**: The Native AOT CLI and MSBuild server are enabled by default. Create solution filters with `dotnet new slnf` and edit them with `dotnet sln`. Use `dotnet run -e NAME=VALUE` to set an environment variable for one run.
- **File-based apps**: Use `#:include` to split an app across source files. `dotnet format` now supports file-based apps.
- **Testing**: `dotnet test` adds device selection for mobile projects and live reporting of in-flight tests. The xUnit v3 template defaults to Microsoft.Testing.Platform.
- **[ASP.NET Core 11](https://learn.microsoft.com/en-us/aspnet/core/release-notes/aspnetcore-11?view=aspnetcore-11.0)**: Blazor's `DisplayName` component reads model metadata for labels and table headers. `BasePath` renders the app's base path.
- **[EF Core 11](https://learn.microsoft.com/en-us/ef/core/what-is-new/ef-core-11.0/whatsnew)**: Complex types and JSON columns now work with table-per-type and table-per-concrete-type inheritance. EF Core 11 requires .NET 11.

## What This Means for Code Generation

When generating code for a detected TFM:

- **net11.0**: Use C# 15 by default. Choose `union` for existing alternatives and `closed` for a shared base you control. Use `with(...)` for collection construction arguments. Do not enable preview features automatically.
- **net10.0**: Prefer `field` keyword over explicit backing fields. Use extension blocks for new extension members. Use null-conditional assignment. Use `ReadOnlySpan<T>` implicit conversions where applicable. Do not use C# 15 features.
- **net9.0**: Use C# 13 features (params collections, `Lock` type, partial properties). Do not use C# 14 features.
- **net8.0**: Use C# 12 features (primary constructors, collection expressions). Do not use C# 13+ features.
