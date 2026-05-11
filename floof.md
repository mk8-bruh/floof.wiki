# `floof` (root module)

The root module provides the class system, type-introspection helpers, getter/setter and metamethod registration, and global iterators. It is also the table from which the built-in classes ([Vector](Vector), [Array](Array), [Object](Object), [Element](Element)) are loaded.

The module table is locked: assigning to it (`floof.foo = …`) does nothing (it neither errors nor takes effect), and `getmetatable(floof)` returns an empty table.

---

## Table of contents

- [Concepts](#concepts)
  - [Classes and instances](#classes-and-instances)
  - [Built-in properties](#built-in-properties)
  - [Properties](#properties)
  - [Metamethods](#metamethods)
  - [Operators](#operators)
- [Calling the module](#calling-the-module)
- [Submodules](#submodules)
- [Class construction](#class-construction)
- [Type introspection](#type-introspection)
- [Calling helpers](#calling-helpers)
- [Properties API](#properties-api)
- [Metamethods API](#metamethods-api)
- [Low-level get / set](#low-level-get--set)
- [Iteration](#iteration)
- [Global instance iterators](#global-instance-iterators)

---

## Concepts

### Classes and instances

A **class** is a table created by `floof.class(super, name)` (or by calling the module: `floof(name)`). Calling a class as a function constructs a new **instance**:

```lua
local Animal = floof:class("Animal")
local cat    = Animal()
```

Single inheritance is supported via the optional `super` argument:

```lua
local Cat = floof.class(Animal, "Cat")
```

or

```lua
local Cat = Animal:class("Cat")
```

Classes and instances are not plain tables — floof tracks them internally and remembers their type, name, superclass, getters, setters and metamethods. Use the [type-introspection helpers](#type-introspection) ([`floof.isClass`](#floofisclassvalue--boolean), [`floof.isInstance`](#floofisinstancevalue--boolean), etc.) to inspect them rather than peeking at fields directly.

### Built-in properties

A few read-only properties are always available on every class and instance. They take precedence over any user-defined field with the same name — so don't try to assign your own value to these keys.

| key | available on | value |
|---|---|---|
| `class` | instances | The class this instance was constructed from, or `nil` if the instance was constructed with no class (i.e. `floof.construct(floof, ...)`). |
| `name`  | classes   | The class's name (the string passed to `floof.class(super, name)`), or `nil` for anonymous classes. |
| `super` | both      | For a class: its direct superclass (or `nil`). For an instance: the superclass of its class (i.e. one step up from `self.class`), useful for `super`-style calls inside overridden methods. |

The internal address (the hex string from `tostring(table)`) is **not** exposed as a property — get it via [`floof.getAddress`](#floofgetaddressvalue--string--nil) instead. That leaves the key `id` free for your own use.

```lua
local Animal = floof:class("Animal")
local Cat    = Animal:class("Cat")
local kitty  = Cat()

print(Cat.name)            -- "Cat"
print(Cat.super)           -- "class: Animal"
print(kitty.class)         -- "class: Cat"
print(kitty.super)         -- "class: Animal"
```

### Properties

Read-only / read-write attributes are implemented via per-class or per-instance **getters** and **setters**. They can be assigned with the special key syntax:

```lua
function Animal:__get_age() return os.time() - self.bornAt end
function Animal:__set_age(v) self.bornAt = os.time() - v end
```

…or declaratively with [`floof.property`](#floofpropertyobject-name-getter-setter), [`floof.getter`](#floofgetterobject-name-func) and [`floof.setter`](#floofsetterobject-name-func). Getters/setters are inherited and resolved up the class chain on access.

Trying to assign to a property that has **only** a getter raises a `Property "X" is read-only` error.
Reading a property that has **only** a setter returns `nil`.

### Metamethods

Each class/instance has its own table of metamethods. They use **floof names**, not raw Lua names, and are assigned via the `__name` syntax:

```lua
function Cat:__init(name) self.name = name end
function Cat:__tostring() return "Cat<" .. self.name .. ">" end
```

| floof name | when triggered |
|---|---|
| `init`     | When an instance is constructed. Called with `(self, ...)` where `...` are the constructor arguments. If the init returns a value that is [`instanceOf(cls)`](#floofinstanceofvalue-class--boolean), that value is returned from the constructor instead of `self`. |
| `setup`    | When a class is created. Called once with `(cls)`. |
| `get`      | Fallback `__index`. Called when a key is not a built-in field, property or rawget hit. Returning `nil` falls through to the next class in the chain. |
| `set`      | Fallback `__newindex`. Called when a key has no setter. *This does not fall through like `get`, so if you are overriding `set` but it shouldn't modify anything, it is advisable to fall through manually via [`floof.set`](#floofset--) or `rawset`.* |
| `call`     | `instance(...)` — Lua `__call`. |
| `tostring` | `tostring(instance)` — Lua `__tostring`. Default returns `"<ClassName>: <id>"`. |
| `invert`   | `-instance` — Lua `__unm`. |

### Operators

Operator overloads are defined the same way as metamethods, using floof names:

| floof name | Lua name | operator |
|---|---|---|
| `equals`    | `__eq`     | `a == b` |
| `lessthan`  | `__lt`     | `a < b` |
| `lessequal` | `__le`     | `a <= b` |
| `add`       | `__add`    | `a + b` |
| `subtract`  | `__sub`    | `a - b` |
| `multiply`  | `__mul`    | `a * b` |
| `divide`    | `__div`    | `a / b` |
| `modulo`    | `__mod`    | `a % b` |
| `power`     | `__pow`    | `a ^ b` |
| `concat`    | `__concat` | `a .. b` |

When an operator is applied between two instances, the operand that defines the metamethod is used (left-hand operand has priority). `equals` falls back to identity-by-record comparison if no override is set; the others raise an `Operator "X" not implemented` error.

---

## Calling the module

### `floof(name?)`

Equivalent to [`floof:class(name?)`](#floofclasssuper-name).

```lua
local A = floof()                 -- anonymous, no superclass
local B = floof("B")              -- named, no superclass
local C = floof.class(A, "C")     -- subclass of A
local D = C:class("D")            -- subclass of C
```

---

## Submodules

The following keys lazily `require` the corresponding file the first time they are read:

- `floof.array`   → [Array](Array)
- `floof.vector`  → [Vector](Vector)
- `floof.object`  → [Object](Object)
- `floof.element` → [Element](Element)

---

## Class construction

### `floof.class(super, name)`

Creates and returns a new class.

- `super` *(class | nil)* — optional superclass. May be `nil` (or the module itself, which is treated as `nil`).
- `name` *(string | nil)* — optional name. Must be unique across all currently named classes; reusing a name raises an error. Named classes can be looked up with [`floof.getNamed`](#floofgetnamedname) or by indexing the module: `floof.MyClass`.

Returns the new class. If a `setup` metamethod is inherited it is called once with `(cls)`.

> Note: `floof(name)`/`floof:class(name)` (i.e. `floof.class(floof, name)`) is also accepted — the module is detected as "no superclass".

### `floof.construct(cls, ...)`

Builds an instance of `cls`. This is what `cls(...)` calls under the hood. Calls the inherited [`init` metamethod](#metamethods) with `(instance, ...)`. If `init` returns a value that is [`instanceOf(cls)`](#floofinstanceofvalue-class--boolean), that value replaces the new instance in the return (and the original is therefore discarded; this is useful for classes that imitate value-types, like [`Vector`](Vector)).

---

## Type introspection

### `floof.isClass(value)` → `boolean`
Whether `value` is a class created by floof.

### `floof.isInstance(value)` → `boolean`
Whether `value` is an instance of any floof class.

### `floof.getClass(instance)` → `class | nil`
Returns the class of an instance, or `nil` for non-instances.

### `floof.getAddress(value)` → `string | nil`
Returns the internal address of a floof class or instance (the hex string Lua assigns to every table in `tostring(t) -> "table: 0xabc123"`). Returns `nil` for non-floof values.

### `floof.getInstance(address)` → `instance | nil`
Looks up an instance by its internal address.

### `floof.instanceOf(value, class?)` → `boolean`
Whether `value` is an instance of `class` or any of its subclasses. Passing `class == floof` matches values that were constructed without a class; passing `class == nil` matches values that are not floof instances at all (i.e. plain Lua values).

### `floof.subclassOf(class, super?)` → `boolean`
Whether `class` is a strict subclass of `super` (transitively). Returns `false` if they are equal. Passing `super == floof` matches all classes; passing `super == nil` matches values that are not floof classes.

### `floof.typeOf(value)` → `string`
Like `type()`, but returns the class name for instances (e.g. `"Vector"`), `"class: <name>"` for classes, and the regular Lua type otherwise.

### `floof.isCallable(value)` → `boolean`
Whether `value` can be invoked: a function, a class, an instance with a `call` metamethod, or any table with `__call`.

### `floof.supportsArithmetic(value, op)` → `boolean`
Whether `value` supports the operator named `op` (one of the floof operator names; `concat` is excluded). Numbers always return `true` for the arithmetic operators; classes/instances are checked for the relevant metamethod; tables are checked for the underlying Lua metamethod.

### `floof.getNamed(name)` → `class | nil`
Returns the class registered with that name, or `nil` (if no such class exists or it has been garbage-collected). Indexing the module table itself (`floof.MyClass`) is equivalent.

---

## Calling helpers

These wrappers call a function under Lua's `pcall` (a "protected" call that catches errors instead of crashing the program) and re-raise the error at the appropriate stack level so it points at *your* code, not floof internals. They also handle non-[callable](#floofiscallablevalue--boolean) values by simply returning them as-is.

### `floof.safeInvoke(func, ...)`
Calls `func(...)` if it is callable, returning whatever the call returns. If `func` is not callable, returns `func` itself. If `func` raises an error, re-raises it at level 3 (so the error blames your function's caller rather than your function itself). Use this if you are calling potentially faulty (user-defined) functions to properly blame the caller instead of your own code.

### `floof.safeReturn(func, ...)`
Same as `safeInvoke` but re-raises at level 2. Use this if your function directly returns the result (`return floof.safeInvoke(...)` will blame 1 level higher than it should, this is where `safeReturn` should be used).

---

## Properties API

The same functions accept either a class or an instance. Properties defined on a class are inherited; properties defined on an instance shadow inherited ones.

### `floof.getter(object, name, func)`
Defines a getter named `name` on `object`. Pass `func == nil` to clear it. Returns `object`.

`name` must match `^[%a][_%w]*$` (start with a letter; only letters, digits, underscores).

### `floof.getGetter(object, name)` → `function | nil`
Returns the resolved getter — either defined directly on `object` or inherited from any of its classes.

### `floof.setter(object, name, func)`
Defines a setter named `name` on `object`. Pass `func == nil` to clear it. Returns `object`.

### `floof.getSetter(object, name)` → `function | nil`
Returns the resolved setter — either defined directly on `object` or inherited.

### `floof.property(object, name, getter, setter)`
Convenience: sets both a getter and a setter at once. Either can be `nil`. As a side-effect, this clears any raw value previously stored under `name`:

- on a class, every existing instance gets `name` `rawset` to `nil`,
- on an instance, only that instance is cleared.

Returns `object`.

### `floof.getProperty(object, name)` → `getter, setter`
Returns both the resolved getter and setter for `name`.

### Equivalent assignment syntax

```lua
Animal.__get_age = function(self) ... end
Animal.__set_age = function(self, v) ... end
```
is equivalent to
```lua
Animal:getter("age", function(self) ... end)
Animal:setter("age", function(self, v) ... end)
```
or
```lua
Animal:property("age", function(self) ... end, function(self, v) ... end)
```

---

## Metamethods API

### `floof.meta(object, name, func)`
Sets the metamethod `name` on `object`. `name` must be one of the recognised [metamethod or operator names](#metamethods); any other name raises an `Unsupported metamethod` error. Pass `func == nil` to clear. Returns `object`.

### `floof.getMeta(object, name)` → `function | nil`
Returns the resolved metamethod — either defined directly on `object` or inherited.

### Equivalent assignment syntax

```lua
Animal.__init     = function(self, ...) ... end   -- floof.meta(Animal, "init", fn)
Animal.__tostring = function(self) ... end
Animal.__add      = function(a, b) ... end        -- operator
```

---

## Low-level get / set

These are normally invoked through indexing (`obj[key]` / `obj[key] = v`), but can be called explicitly. Both accept either object-source `(object, key [, value])` or separate-source `(source, object, key [, value])` forms; in the latter, `source` is the class to start the inheritance walk from (used by subclasses to defer to a particular superclass).

### `floof.get(...)` → value
Resolves a read on `obj`:

1. [Built-in properties](#built-in-properties) (`super`, `class` on instances, `name` on classes) — return the corresponding floof-tracked value directly.
2. `__get_xxx` / `__set_xxx` / `__xxx` keys return the resolved getter / setter / metamethod.
3. A registered getter, called with `(self)`.
4. The raw stored value (`rawget`).
5. The class chain's `get` metamethod, called with `(self, key)`.
6. Falls through to a method on the floof module itself.

### `floof.set(...)` → ?
Resolves a write on `obj`:

1. `__get_xxx` / `__set_xxx` / `__xxx` keys assign the corresponding accessor / metamethod.
2. Keys that name a protected floof-tracked field raise a `Field "X" is protected` error.
3. A registered setter, called with `(self, value)`.
4. A property with only a getter raises a `Property "X" of X is read-only` error.
5. The class chain's `set` metamethod, called with `(self, key, value)`.
6. Falls through to `rawset` (i.e. the raw Lua write — no metamethods, no setters).

---

## Iteration

floof's iterators take a "next" factory rather than a table — given the current value, the factory returns the next one (or `nil` to stop). This keeps iteration work-list-free and survives mutations of the iterated structure.

### `floof.iterate(start, factory, includeStart)` → iterator triple
Builds a one-shot iterator that walks from `start` outward by calling `factory(curr, start)`. Returns a `(next, state, init)` triple, compatible with Lua's `for ... in ...` loop.

- `factory` must be [callable](#floofiscallablevalue--boolean).
- The walk collects the full sequence up-front into a state table, so iteration is safe even if the underlying structure changes mid-loop.
- Visiting the same value twice (or having `factory(curr) == curr`) raises a `Duplicate iteration value` error.
- `includeStart` *(boolean)* — if true, `start` itself is the first value yielded; otherwise iteration begins at `factory(start)`.

```lua
for ancestor in floof.iterate(self, function(v) return v.parent end, true) do
    print(ancestor)
end
```

### `floof.newIterator(factory)` → function
Returns a reusable iterator factory: `function(start, includeStart) ... end`. Same semantics as `iterate`, but you can stash and re-call it.

---

## Global instance iterators

These walk every floof instance currently in memory. The order is unspecified.

### `floof.instances()` → iterator
Iterates every floof instance.

### `floof.instancesOf(class)` → iterator
Iterates every instance of `class` or any subclass.

### `floof.directInstancesOf(class)` → iterator
Iterates every instance whose **direct** class is `class` (excludes subclass instances).
