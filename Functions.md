# Functions
Functions can be created using either overload of the `CreateFunction` method:
```csharp
var function = lua.CreateFunction(@"
    local x = ...
    return x * x * x");
```
```csharp
var function = lua.CreateFunction(new Func<int, int>(x => x * x * x));
```

These functions can be called using the `Call` method with a variable number of arguments. The results will be returned in an `object` array, with an empty `object` array indicating the lack of any return values.

## Dynamic Calling
`LuaFunction`s support `dynamic` access:
```csharp
var function = lua.CreateFunction(new Func<int, int>(x => x * x * x));
Assert.Equal(216L, function(6));
```