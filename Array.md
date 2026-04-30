# `Array`

Ordered, 1-indexed dynamic array with functional helpers and overloaded arithmetic operators. The `Array` class itself is mutable; `Array.Proxy` is an immutable view over an existing array.

```lua
local Array = floof.array

local a = Array(1, 2, 3)
a:append(4):push(0, 1)         -- 0, 1, 2, 3, 4
print(a)                       -- [0, 1, 2, 3, 4]
print(a.length)                -- 5
print(a:reduce(function(s, v) return s + v end, 0))  -- 10

for i, v in a:iterate() do print(i, v) end
```

---

## Constructors

### `Array(...)` → array
Creates a new array containing the given values.

### `Array.range(stop)` → array
### `Array.range(start, stop)` → array
### `Array.range(start, stop, step)` → array
Returns an array containing the numbers from `start` to `stop` (inclusive), stepping by `step`.

- `Array.range(n)` is equivalent to `Array.range(1, n, 1)`.
- If `step` is omitted, it defaults to `1` (or `-1` if `stop < start`).
- All arguments must be numbers; `step` must be non-zero.

### `Array.zip(...arrays)` → array of arrays
Returns an array whose `i`-th element is itself an array containing `arrays[1][i], arrays[2][i], ...`. The result has the length of the shortest input array. Raises an error if any argument is not an `Array`.

### `Array.Proxy(source)` → proxy array
Constructs an **immutable** view of `source` — a "window" into the array that lets you read but not change it. Reading from the proxy goes straight to `source`, but writes (`proxy[i] = v`, `proxy:append(v)`, etc.) raise an `... is immutable` error. The proxy's `length` always reflects the source's current length.

The proxy's `source` field is read/write — assigning a new array (mutable or proxy) re-targets the proxy. If you assign another proxy, the new source is *that* proxy's source (proxies don't chain).

## Properties

### `array.length` *(read-only)* — number
Number of elements. Updates automatically on mutation. For a proxy, returns the source's length.

### `array.empty` *(read-only)* — boolean
`true` if the array has no non-`nil` elements. In normal use this is the same as `length == 0`.

### `array.full` *(read-only)* — boolean
`true` if there are no `nil` "holes" between index 1 and `length`.

### `proxy.source` *(read/write)* — Array
Only on `Array.Proxy`. The underlying array.

## Indexing

`array[i]` reads the `i`-th element. `array[i] = v` writes it (mutable arrays only).

- `i` is rounded to the nearest integer.
- **Negative indices count from the end**: `array[-1]` is the *last* element, `array[-2]` is the second-to-last, etc. `array[0]` points to the place *after the last element* (where new elements would get appended).
- Writing an out-of-range index raises an `Invalid index (i): out of range` error.
- On proxies, writing any numeric index raises the `... is immutable` error.

## Iteration

### `array:iterate()` → iterator (`for i, v in ...`)
Iterates from index 1 to `length`. The array is **copied** before iteration begins, so mutating the original during iteration is safe and does not affect the visited values.

### `array:backtrack()` → iterator
Same as `iterate`, but in reverse order.

### `Array.iterate(...arrays)` → multi-iterator (`for i, v1, v2, ... in ...`)
Iterates several arrays in parallel from index 1 upwards. Each call yields the index and the i-th element from each array. Stops at the **shortest** array. All arguments must be arrays; copies are taken so iteration is safe under mutation.

### `Array.backtrack(...arrays)` → multi-iterator
Same as `Array.iterate`, but in reverse order, starting from the **shortest** array's last index.

## Mutating methods

These all raise an error if called on a `Proxy` (which is immutable). They work normally on a regular `Array`.

### `array:push(v, i?)` → self
Inserts `v` at index `i` (default `1`), shifting later elements right. If `i ≤ 0`, it counts from the end (`-1` = before the last element). Out-of-range indices are clamped to `[1, length+1]`. `i` must be an integer.

### `array:pop(i?)` → value
Removes and returns the element at index `i` (default `1`). Negative `i` counts from the end. Out-of-range indices are clamped to `[1, length]`. Raises an error if `i` is not an integer.

### `array:append(v)` → self
Adds `v` to the end.

### `array:remove(v)` → self
Removes the **first** occurrence of `v` (using `==`). Returns self. Does nothing if `v` is not in the array.

### `array:removeAll(v)` → self
Removes every occurrence of `v`. Returns self.

### `array:clear()` → self
Removes every element. Returns self.

### `array:sort(func)` → self
Sorts in place using `func(a, b)` as a less-than comparator (`a` comes before `b`). `func` is required and must be [callable](floof#floofiscallablevalue--boolean).

### `array:reverse()` → self
Reverses in place.

### `array:filter(predicate)` → self
Removes every element for which `predicate(v, i)` returns a falsy value (`false` or `nil`). Returns self.

### `array:map(transform, results?)` → self
Replaces each element with the result of `transform(v, i)`. The `results` argument controls how many values each call produces:

- `results == 1` (default): each call returns a single value, which replaces the original element.
- `results == 0`: each call may return *any* number of values; all of them replace the original element. So one element can become many (or none).
- `results == n` (positive integer): each call must return exactly `n` values, all of which replace the original element. Missing values are filled in as `nil`.

> Since all these methods return the `Array` object, you can chain them like so:
```lua
arr = Array(1, 2, 3, 4, 5):push(0):append(6):reverse():filter(function(val) return val % 2 == 0 end)
```

## Non-mutating methods

These work on both `Array` and `Array.Proxy`.

### `array:find(v)` → integer or nil
Returns the first index at which `v == array[i]`, or `nil`.

### `array:search(predicate)` → `value, index` or nil
Returns the first element (and its index) for which `predicate(v, i)` returns a truthy value (anything other than `false` or `nil`). Raises an error if `predicate` is not callable.

### `array:foreach(action)` → self
Calls `action(v, i)` on each element. If `action` returns `false` (specifically `false`, not just any falsy value), iteration stops early. Returns self.

### `array:min(comparator?)` / `array:max(comparator?)` → value
Returns the smallest / largest element.

- With a comparator, the comparator is `comparator(a, b)`. For `min`, it should return true when `a` should be considered smaller than `b`; for `max`, when `a` is larger.
- Without a comparator, every element must be a number — `<` / `>` is used directly. If a non-numeric element is hit during iteration, an `Invalid value encountered: number expected` error is raised.

### `array:reduce(func, initial?)` → value
Combines every element into a single value by repeatedly applying `func(acc, v, i)` — useful for summing elements, multiplying them, joining strings, or any other "fold all elements into one result" operation.

`acc` is the running result, `v` is the current element, `i` is its index. Each call returns the new `acc`, which is passed to the next call.

If `initial` is omitted, the first element is used as the starting `acc` and iteration starts at the second element.

```lua
-- sum
Array(1, 2, 3, 4):reduce(function(acc, v) return acc + v end)        -- 10

-- product (using an initial value of 1)
Array(1, 2, 3, 4):reduce(function(acc, v) return acc * v end, 1)     -- 24

-- join into a comma-separated string
Array("a", "b", "c"):reduce(function(acc, v) return acc .. ", " .. v end)  -- "a, b, c"

-- count how many elements pass a condition
Array(3, 7, 2, 8, 5):reduce(function(n, v) return v > 4 and n + 1 or n end, 0)  -- 3
```

### `array:unpack()` → values
Like Lua's `unpack`: returns every element as separate values.

### `array:copy()` → new array
Shallow copy.

### `array:slice(stop)` → new array
### `array:slice(start, stop)` → new array
### `array:slice(start, stop, step)` → new array
Returns a new array containing `self[start], self[start+step], ..., self[stop]`. Works just like [`Array.range`](#arrayrangestop--array):

- `slice(n)` is equivalent to `slice(1, n, 1)`.
- If `step` is omitted, it defaults to `1` (or `-1` if `stop < start`).
- All arguments must be numbers; `step` must be non-zero.
- Out-of-range indices are not adjusted — they are read as `nil` and the `nil` is inserted as a real element of the slice.
- Slices that use negative indices will be reversed — for example:
```lua
Array(1, 2, 3, 4, 5, 6, 7):slice(-2, -6) -- produces [6, 5, 4, 3, 2]
```

### `array:sorted(comparator)` → new array
Returns a new array with the elements sorted, leaving `self` unchanged. `comparator(a, b)` should return true when `a` should come before `b`. Raises an error if `comparator` is not callable. (The sort is stable — elements that the comparator considers equal stay in their original order.)

### `array:reversed()` → new array
Returns a new array with elements in reverse order.

### `array:filtered(predicate)` → new array
Like `filter`, but returns a new array.

### `array:mapped(transform, results?)` → new array
Like `map`, but returns a new array.

## Operators

`Array` overloads arithmetic operators **element by element** — given two arrays, it pairs up matching positions and applies the operation to each pair, building a new array out of the results. You can also use a single number ("scalar") on either side instead of one of the arrays. When both sides are arrays of different lengths, the shorter one's length is used.

| operator | left, right | result |
|---|---|---|
| `a + b`  | `array, array` / `array, number` / `number, array` | new array |
| `a - b`  | same | new array |
| `a * b`  | same | new array |
| `a / b`  | same | new array |
| `a ^ b`  | same | new array |
| `a % b`  | same | new array |
| `-a`     | `array` | new array of negated elements (each element must support `-x`) |
| `a == b` | `array, array` | `true` only when both arrays have the same length and `a[i] == b[i]` for every `i` |
| `a .. b` | `array, array` | concatenation — a new array containing every element of `a` followed by every element of `b` |
| `tostring` | `array` | `[v1, v2, ...]` (strings are quoted) |

If a per-element operation fails (for example, adding a string and a number), a `Failed to perform <op> on <typeA> and <typeB>` error is raised.
`-array` raises an error if any element does not support `-x` — that is, the element is not a number, a floof instance with an [`invert` metamethod](floof#metamethods), or a table with a `__unm` metamethod.
`a == b` and `a .. b` raise an error if either operand is not an `Array`.

## `Array.Proxy`

A subclass of `Array`. The constructor takes a single `Array` and stores it as the proxy's source. The proxy inherits every read-only method, but any method that would change the array (`push`, `pop`, `append`, `remove`, `removeAll`, `clear`, `sort`, `reverse`, `filter`, `map`) raises an error on a proxy.

Use a proxy when you want to expose internal state to other code without letting that code change it — for example, [`Object.presses`](Object#presses) returns a proxy over the object's private list of active press IDs, so callers can read it but can't accidentally corrupt it.
