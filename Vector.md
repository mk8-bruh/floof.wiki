# `Vector`

Immutable 2D vector. Vectors with the same `(x, y)` are *interned* — every operation that would build such a vector returns the same Lua object that was returned the first time. So two vectors with identical components compare equal with `==` and behave as one shared instance. Vectors are read-only; trying to assign to any field raises a `Cannot mutate vectors` error.

```lua
local Vector = floof.vector

local v = Vector(3, 4)
print(v)        -- (3, 4)
print(v.len)    -- 5
print(-v)       -- (-3, -4)
print(v + Vector.right)  -- (4, 4)
```

---

## Constants

| field | value |
|---|---|
| `Vector.zero`  | `(0, 0)` |
| `Vector.one`   | `(1, 1)` |
| `Vector.left`  | `(-1, 0)` |
| `Vector.right` | `(1, 0)` |
| `Vector.up`    | `(0, -1)` |
| `Vector.down`  | `(0, 1)` |

These follow LÖVE's screen-space convention (Y axis points down).

## Constructors

### `Vector(x, y)` → vector
Returns the vector with components `(x, y)`. Both components must be numbers. If a vector with these components already exists, that vector is returned instead of a new one.

### `Vector.polar(angle, length?)` → vector
Returns the vector at angle `angle` (radians) and length `length` (default `1`). Both arguments must be numbers when provided.

### `Vector.fromString(s)` → vector
Parses a string of the form `(x, y)`, `[x, y]`, `{x; y}`, `x, y` etc. into a vector. The brackets are optional; the separator may be `,` or `;`. Whitespace around components is ignored. Raises an error if the string is not parseable or `s` is not a string.

## Properties (read-only)

| field | type | description |
|---|---|---|
| `x`      | number | The X component. |
| `y`      | number | The Y component. |
| `sqrLen` | number | `x*x + y*y`. Cheaper than `len` when only relative magnitude is needed. |
| `len`    | number | `sqrt(x*x + y*y)`. |
| `atan2`  | number | `math.atan2(y, x)` — direction in radians, in `(-π, π]`. |
| `normal` | vector | The unit vector pointing in the same direction. For `(0, 0)` and unit-length vectors, returns the vector itself. |

Reading any other field returns `nil`. Reading the special key `instance` is suppressed (it would otherwise leak the registry's self-reference).

## Methods

### `v:unpack()` → `x, y`
Returns the two components as separate values, useful for passing them straight into another function (e.g. `love.graphics.circle("fill", v:unpack(), 10)`). Raises an error if `v` is not a vector.

### `Vector.dot(a, b)` / `a:dot(b)` → number
Dot product `a.x*b.x + a.y*b.y`.

### `Vector.det(a, b)` / `a:det(b)` → number
2D cross-product / determinant `a.x*b.y - a.y*b.x` — positive when `b` is counter-clockwise from `a`.

### `Vector.angle(a, b)` / `a:angle(b)` → number
Unsigned angle between two vectors, in radians, in `[-π/2, π/2]` (computed via `asin(a.normal:dot(b.normal))`).

### `Vector.signedAngle(a, b)` / `a:signedAngle(b)` → number
Signed angle between two vectors (via `asin(a.normal:det(b.normal))`).

### `Vector.rotate(v, angle)` / `v:rotate(angle)` → vector
Returns `v` rotated by `angle` radians (counter-clockwise in math-convention; clockwise visually, since Y is flipped).

### `Vector.lerp(a, b, t)` → vector
Linear interpolation: `a + (b - a) * t`. `t` is unclamped.

### `Vector.moveTo(a, b, d)` → vector
Returns `a` shifted toward `b` by `d` units (along the direction `b - a`). `d` is unclamped — passing a value larger than the distance `|b - a|` overshoots `b`.

### `Vector.project(a, b)` / `a:project(b)` → vector
Projection of `a` onto `b`. Returns `Vector.zero` if either vector has length 0.

### `Vector.setLen(v, l)` / `v:setLen(l)` → vector
Returns `v` rescaled to length `l`. Sign of `l` flips direction.

### `Vector.maxLen(v, l)` / `v:maxLen(l)` → vector
Returns `v` if its length is `≤ l`, otherwise `v` rescaled to length `l`.

### `Vector.minLen(v, l)` / `v:minLen(l)` → vector
Returns `v` if its length is `≥ l`, otherwise `v` rescaled to length `l`.

### `Vector.clampLen(v, a, b)` / `v:clampLen(a, b)` → vector
Returns `v` rescaled into the length interval `[min(a,b), max(a,b)]`.

## Operators

| operator | operand types | result |
|---|---|---|
| `-v`        | vector            | vector with negated components |
| `a + b`     | vector + vector   | componentwise sum |
| `a - b`     | vector + vector   | componentwise difference |
| `a * b`     | vector * vector   | componentwise product |
| `a * s`     | vector * scalar   | scaled |
| `s * a`     | scalar * vector   | scaled |
| `a / b`     | vector / vector   | componentwise quotient |
| `a / s`     | vector / scalar   | scaled |
| `s / a`     | scalar / vector   | componentwise `s / a.x, s / a.y` |
| `a ^ b`     | vector ^ scalar / vector ^ vector | componentwise power |
| `a % b`     | vector % scalar / vector % vector | componentwise modulo |
| `a < b`     | vector < vector   | `a.len < b.len` |
| `a <= b`    | vector <= vector  | `a.len <= b.len` |
| `a == b`    | vector == vector  | identity (interned), so true exactly when components match |
| `tostring`  |                   | `"(x, y)"` |

Any unsupported operand combination raises an error naming the operation and the operand types.

## Things to watch out for

- Because vectors are interned by their stringified components, comparing `Vector(0.1 + 0.2, 0)` to `Vector(0.3, 0)` is still a comparison of *floats* — they will not be the same instance, because floating-point addition is imprecise.
- The intern cache is **not** weak: every vector ever created stays in memory for the life of the program. This is normally fine, because most programs use a small set of vectors, but be careful if you generate vectors from continuously changing values (e.g. mouse positions every frame) — they will accumulate.
- Trying to change a vector's components (`v.x = 5`) raises a `Cannot mutate vectors` error. Build a new vector with a constructor or operator instead (e.g. `v = Vector(5, v.y)`).
