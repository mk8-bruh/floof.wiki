# floof

**FLOOF** — *Fast Lua Object-Oriented Framework.*

A Lua framework providing a class system with single inheritance, properties (getters/setters), per-class/per-instance metamethods, and a set of built-in classes for vector math, dynamic arrays and (with [LÖVE](https://love2d.org)) a complete scene-graph / UI layout system.

## Modules

| Page | Description |
|---|---|
| [floof](floof) | The root module. Class system, type checks, property/metamethod helpers, iteration. |
| [Vector](Vector) | Immutable, interned 2D vectors with arithmetic and geometric operations. |
| [Array](Array) | Mutable / immutable (`Proxy`) ordered list with functional helpers. |
| [Object](Object) | `LÖVE`-aware base class for hierarchical scene objects, input, hover/press, drawing, listeners and event handlers. |
| [Element](Element) | Extends `Object` with layout, padding/margin, alignment, justification, scrolling and layout sorting. |

```lua
local floof = require("floof")
local Vector  = floof.vector
local Array   = floof.array
local Object  = floof.object
local Element = floof.element
```

The `vector` / `array` / `object` / `element` fields on the module are loaded lazily — they are required the first time you reference them. Loading order is enforced (each submodule depends on the ones above it).

## Conventions used in this wiki

- `Class:method(...)` — instance method (called on an instance or, when specified, the class itself). [*learn more*](https://www.lua.org/pil/5.html#:~:text=Lua%20also%20offers%20a%20special%20syntax%20for%20object%2Doriented%20calls%2C%20the%20colon%20operator.%20An%20expression%20like%20o%3Afoo(x)%20is%20just%20another%20way%20to%20write%20o.foo(o%2C%20x)%2C%20that%20is%2C%20to%20call%20o.foo%20adding%20o%20as%20a%20first%20extra%20argument.%20In%20Chapter%2016%20we%20will%20discuss%20such%20calls%20(and%20object%2Doriented%20programming)%20in%20more%20detail.)
- `Class.method(...)` — class / static method (called on the class).
- `Class.field` — a field readable and/or writable on instances of `Class`.
- *(read-only)* — the field has a getter but no setter; assigning raises an error.
- *(write-only)* — the field has a setter but no getter; reading returns `nil`.
- `Class:__name(...)` — a metamethod (see [Metamethods](floof#metamethods)).
- `Class:__get_name` / `Class:__set_name` — a property accessor (see [Properties](floof#properties)).

## Learning resources

floof assumes some familiarity with Lua, LÖVE, and basic object-oriented programming. If any of those are new to you, here are good places to start:

### Lua

- [Programming in Lua](https://www.lua.org/pil/contents.html)
- [Lua 5.1 Reference Manual](https://www.lua.org/manual/5.1/)
- [learnxinyminutes.com — Lua](https://learnxinyminutes.com/lua/) 

### LÖVE

- [Official LÖVE wiki](https://love2d.org/wiki/Main_Page)
- [Sheepolution's *How to LÖVE*](https://sheepolution.com/learn/book/contents) *(this is where I started with Lua and LÖVE)*
- [awesome-love2d](https://github.com/love2d-community/awesome-love2d)

### Object-oriented programming

- [Wikipedia — Object-oriented programming](https://en.wikipedia.org/wiki/Object-oriented_programming)
- [educative.io blog — OOP explained](https://www.educative.io/blog/object-oriented-programming)
- [Programming in Lua, Chapter 16](https://www.lua.org/pil/16.html) *(this is what floof actually does under the hood)*

> These are my personal picks, there are many other great resources out there if you search up the keywords :D