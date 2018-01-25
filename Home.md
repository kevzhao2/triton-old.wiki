# Triton Documentation
This wiki serves as a comprehensive documentation of Triton's features.

## Getting Started
You should install Triton using the NuGet package.

To get started, you should create a new `Lua` instance, which will create a new Lua environment:
```csharp
using (var lua = new Lua()) {
    lua.DoString("print('Hello, world!')");
}
```

The `DoString` method will execute Lua code within that environment.