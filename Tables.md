# Tables
Tables can be created using the `CreateTable` function, as below:
```csharp
var table = lua.CreateTable();
```

The table members can then be accessed/modified using the indexer. Since `LuaTable` implements `IDictionary<object, object>`, you can also use it exactly like a dictionary:

```csharp
lua.DoString("table = { x = 6, y = 9, z = 10 }");

var table = (LuaTable)lua["table"];
Assert.Equal(3, table.Count);
Assert.True(table.Remove("x"));
Assert.False(table.ContainsKey("x"));
```

## Metatables
The `Metatable` property allows you to get or set the metatable. This allows you to define custom operations on tables, essentially transforming them into full-fledged objects.

## Dynamic Access
`LuaTable`s support `dynamic` access. You may access string keys directly:
```csharp
dynamic table = lua.CreateTable();
table.x = 10;
table.x += 10;
```

If the table has the relevant metamethods (such as `__add` for addition, `__sub` for subtraction, etc), you may also use operations:
```csharp
dynamic table = ...
dynamic table2 = ...
dynamic sum = table + table2;
```