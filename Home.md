# Triton Documentation
This wiki serves as a comprehensive documentation of Triton's features.

## Getting Started
You should install Triton using the NuGet package.

To get started, you should create a new `Lua` instance, which will create a new Lua environment:
```csharp
using (var lua = new Lua()) {
    lua.DoString("print('Hello, world!')");
    lua.DoString(@"
        using 'System'
        Console.WriteLine(String.Concat('The time is ', DateTime.UtcNow.ToString()))");
}
```

`Lua` environments also support dynamic access:
```csharp
using (dynamic lua = new Lua()) {
    lua.x = 10;
    lua.x += 1566;
}
```