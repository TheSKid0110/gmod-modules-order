# Garry's Mod modules in Order

Build a native **Windows x64** DLL in [Order](https://github.com/TheSKid0110/order-lang) and call it from Garry's Mod Lua with `require`. The [example module](examples/orderdemo.ord) exposes `orderdemo.add`, `orderdemo.echo` and `orderdemo.realm`.

## Build the example

Use 64-bit Garry's Mod and put `orderc.exe` on your `PATH`. The example was tested with [Order 0.10.5 Alpha](https://github.com/TheSKid0110/order-lang/releases/tag/v0.10.5-alpha). Order needs Microsoft's x64 assembler and linker. Run the commands in an x64 Native Tools Command Prompt or set `ORDERC_TOOLS` to the directory containing `ml64.exe` and `link.exe`.

Open a terminal in the repository root, where `include/` and `examples/` are side by side. Run the command for the realm where your Lua code runs, or run both for single-player testing.

**Server**

```powershell
orderc -dll -I include -D GMOD_SERVER examples/orderdemo.ord -o gmsv_orderdemo_win64.dll
```

**Client**

```powershell
orderc -dll -I include -D GMOD_CLIENT examples/orderdemo.ord -o gmcl_orderdemo_win64.dll
```

### What does `-I include` do?

`-I` (capital i) adds a directory to the compiler's header search path. The next word, `include`, is the directory name. In this project, [orderdemo.ord](examples/orderdemo.ord) starts with this directive.

```cpp
#include "gmod.ordh"
```

Order looks beside the source file first, in `examples/`. Then it looks in the directories passed with `-I`, in command-line order. Here it finds `include/gmod.ordh`. Relative `-I` paths start from the directory where you run `orderc`. For a separate project, you can use an absolute path like `-I "C:\Projects\gmod-modules-order\include"`.

| Argument | Purpose |
| --- | --- |
| `-dll` | Build a dynamic-link library. |
| `-D GMOD_SERVER` or `-D GMOD_CLIENT` | Define a macro for conditional compilation. The example checks `#ifdef GMOD_SERVER` to set its `realm` field. |
| `examples/orderdemo.ord` | Compile this Order source file. |
| `-o gmsv_orderdemo_win64.dll` | Set the output filename. GMod uses `gmsv_` for the server and `gmcl_` for the client. |

## Install and call it from Lua

1. Copy the DLL for your realm into `GarrysMod/garrysmod/lua/bin/`. Create `bin` if needed. Leave the generated `.lib` file in your build directory.
2. Start 64-bit GMod. Run the following code in a Lua script in the matching realm.

```lua
require("orderdemo")
print(orderdemo.realm)          -- "server" or "client"
print(orderdemo.add(20, 22))    -- 42
print(orderdemo.echo("hello"))  -- hello   5
```

Pass the short module name to `require`. The example registers a global table named `orderdemo`. Its `echo` function returns the string and its length in bytes.

## Use the headers in your own module

Keep the three headers together. Choose the highest-level header you need.

| Header | When to use it |
| --- | --- |
| [gmod.ordh](include/gmod.ordh) | Start here for module entry points, Lua callbacks, stack operations, tables, references and errors. Includes `lua_shared.ordh`. |
| [ilua.ordh](include/ilua.ordh) | Use `gmod::ILuaBase` for GMod types such as vectors, angles and typed userdata. Includes `gmod.ordh`. Construct it only from a live GMod callback's `state`. |
| [lua_shared.ordh](include/lua_shared.ordh) | Call the game's Lua API directly through `gmod::api`. GMod supplies `lua_shared.dll` at runtime. |

### Write a small module

Save this as `mymath.ord` in the repository root.

```cpp
#include "gmod.ordh"

LUA_FUNCTION(Square) {
    gmod::Lua lua{state};
    double x = lua.CheckNumber(1);
    lua.PushNumber(x * x);
    return 1;
}

GMOD_MODULE_OPEN() {
    gmod::Lua lua{state};
    lua.CreateTable();
    lua.SetFunction(&"square", &Square);
    lua.SetGlobal(&"mymath");
    return 0;
}

GMOD_MODULE_CLOSE() {
    gmod::Lua lua{state};
    lua.PushNil();
    lua.SetGlobal(&"mymath");
    return 0;
}
```

- `GMOD_MODULE_OPEN()` exports `gmod13_open`. It creates a table, registers the callback and publishes the table as a Lua global. Order uses `&"square"` to pass a pointer to the string.
- `LUA_FUNCTION(Square)` receives the current Lua `state`. Arguments start at index 1. Push each result onto the stack and return the number of results. Here, `return 1` tells Lua to read the one number you pushed.
- `GMOD_MODULE_CLOSE()` exports `gmod13_close`. It clears the global when the module unloads. Release any references or resources your module owns here.

Build the server DLL and copy it into the same `lua/bin/` directory.

```powershell
orderc -dll -I include -D GMOD_SERVER mymath.ord -o gmsv_mymath_win64.dll
```

Run this in server-side Lua to check the result.

```lua
require("mymath")
assert(mymath.square(6) == 36)
```

The DLL filename determines the name you pass to `require`. The string passed to `SetGlobal` determines the table name you use in Lua. Keep them the same for convenience.
