# `Object`

`Object` is the root scene-graph class. It models a hierarchical tree of game / UI objects with z-ordering siblings, hover and press tracking, an input-listener queue, deep-broadcast messaging, and lifecycle event handlers. It is intended to be used in a [LÖVE](https://love2d.org) program.

`Object` is itself the root of the scene graph — the class behaves as if it were also the top-level instance, and any object you construct without a parent is automatically attached to it. Because of this, many fields and methods accept either an instance or the `Object` class itself.

```lua
floof  = require("floof")
Object = floof.object

myThing = Object{
    update = function(self, dt) ... end,
    draw   = function(self) ... end,
}

Object.initialize(arg)   -- start the LÖVE main loop
```

---

## Table of contents

- [Construction](#construction)
- [Lifecycle](#lifecycle)
- [Properties](#properties)
- [Hierarchy](#hierarchy)
- [Activation](#activation)
- [Z-ordering and depth](#z-ordering-and-depth)
- [Hierarchy iteration](#hierarchy-iteration)
- [Pointer and hover](#pointer-and-hover)
- [Presses](#presses)
- [Input listeners](#input-listeners)
- [Messaging](#messaging)
- [Drawing](#drawing)
- [Event handlers](#event-handlers)
- [Main loop](#main-loop)

---

## Construction

### `Object(data?, ...children)` → instance
Constructs a new `Object`. When called as `Object(...)`, this triggers the [`init` metamethod](floof#metamethods) inherited from the `Object` class.

- `data` *(table | nil)*: a table whose keys are assigned onto the new instance after construction. `data` may set raw fields, [properties](floof#properties), [getters](floof#properties-api) (`__get_xxx`), [setters](floof#properties-api) (`__set_xxx`) and [metamethods](floof#metamethods) (`__xxx`). It is the canonical way to define an object's behaviour inline.
- `...children` *(Object | nil)*: any additional positional arguments are added as children of the new object.

Newly-constructed objects are added to the root automatically (they become children of the `Object` class) unless `data.parent` was set during construction.

> ⚠ **Do not override `Object`'s `__init` metamethod** (whether on the `Object` class itself or on any subclass). `Object:__init` does all of the framework's setup — applying `data`, attaching to a parent, firing the lifecycle events, and so on — and replacing it will leave instances in a broken state.
>
> If you want to run code when an instance is built, hook one of the lifecycle events instead:
>
> - Define `constructed = function(self) ... end` or `initialized = function(self) ... end` inside your subclass or `data` table. These are called as instance callbacks at the right moment in the construction sequence (see [Lifecycle](#lifecycle) below for the order).
> - Or, for class-wide hooks that don't need to live on every instance, use [`Object.registerHandler`](#objectregisterhandlerwho-event-handler-priority) with the `"constructed"` or `"initialized"` event.

### `Object:isConstructed()` → boolean
Whether this instance has finished its `init` setup. Useful inside event handlers and metamethods that may run during construction.

## Lifecycle

When an object is constructed, the following sequence runs:

1. `"constructed"` fires
2. `data` is assigned key by key
3. if `parent` was not set, the object is added to the root (the `Object` class)
4. `"initialized"` fires
5. if LÖVE is already running, the `"load"` handler / callback fires
6. `"addedto"`, `"added"` (on the parent) — or `"orphaned"` if the object has no parent
7. if active, the `"activated"` handler / callback fires and a hover check is performed
8. each remaining positional argument is parented under this object

### `Object` lifecycle callbacks

These are looked up as fields on the object (or inherited from its class) and invoked via `self:name(...)` if [callable](floof#floofiscallablevalue--boolean):

| name | timing | parameters |
|---|---|---|
| `constructed`  | At the start of construction, before any `data` keys are applied. | — |
| `initialized`  | After `data` has been applied. | — |
| `load`         | When the LÖVE main loop starts (or immediately on construction if already running). | `arg, unfilteredArg` |
| `quit`         | When LÖVE is asked to quit. Returning truthy blocks the quit. | `...` (LÖVE's quit args) |
| `finalize`     | After all `quit` handlers have agreed to allow the quit. | — |
| `addedto`      | When this object gains a parent. | `parent` |
| `added`        | When this object gains a child. | `child` |
| `removedfrom`  | When this object is removed from its parent. | `oldParent` |
| `removed`      | When this object loses a child. | `child` |
| `orphaned`     | When this object is added with no parent (the nil-parent counterpart of `addedto`). | — |
| `adopted`      | When this object is removed without a parent being involved (the nil-parent counterpart of `removedfrom`). | — |
| `deleted`      | When `delete` is called on this object. | — |
| `activated`    | When the object becomes effectively active. | — |
| `deactivated`  | When the object becomes effectively inactive. | — |
| `depthchanged` | After `z` / `forward` / `backward` changes resolve. | — |
| `update`       | Each frame, while active. | `dt` |
| `predraw` / `draw` / `postdraw` | During render, while active. | — |
| `check`        | Hover / press hit-test. Return truthy to claim the pointer position. | `x, y` |
| `hovered`      | When the pointer enters this object. Returning `true` stops descent into children; `false` cancels the hover; otherwise descent continues. | `x, y, ...` |
| `unhovered`    | When the pointer leaves. | `x, y, ...` |
| `hovermoved`   | When the pointer moves while still over this object. Returning `true` stops re-checking. | `x, y, dx, dy, ...` |
| `pressed`      | When a press starts on this object. Same return-value contract as `hovered`. | `x, y, press, isTouch, ...` |
| `released`     | When a press is released on this object. Returning truthy keeps the press attached for further descent. | `x, y, press, isTouch, ...` |
| `cancelled`    | When a press is cancelled (the press moved off, or the object was removed/inactivated). | `x, y, press, isTouch, ...` |
| `dragged`      | While a press attached to this object moves. Returning `true` stops re-checking; otherwise the engine re-runs `check` and may transfer the press. | `x, y, dx, dy, press, isTouch, ...` |
| `scrolled`     | Mouse wheel. Returning truthy stops propagation up the hover chain. | `dx, dy` |

## Properties

Most Object state is stored privately and exposed read-only via getters; mutators are exposed only where it makes sense for them to be.

### Identity / state

| field | type | description |
|---|---|---|
| `isLoaded`      | boolean *(read-only)* | True after the LÖVE `load` event has fired. |
| `isInitialized` | boolean *(read-only)* | True after initialization has finished. |
| `isDeleted`     | boolean *(read-only)* | True after `delete` has been called. |
| `parent`        | Object *(read/write)* | The parent object. Setting it reparents (see [`setParent`](#objectsetparentparent)). |
| `hierarchyLevel`| number *(read-only)* | Depth in the tree. The root is `0`. |
| `activeSelf`    | boolean *(read/write)* | This object's own active flag (see [`setActiveState`](#objectsetactivestatestate)). |
| `isActive`      | boolean *(read-only)* | Effective activeness (`activeSelf` of self **and** every ancestor). |

### Z-ordering

| field | type | description |
|---|---|---|
| `z`               | number *(read/write)* | Depth-order key among siblings. Higher = more in front. |
| `forward`         | Object *(read/write)* | The sibling immediately in front. Setting it calls [`moveInFront`](#objectmoveinfrontforward). |
| `backward`        | Object *(read/write)* | The sibling immediately behind. Setting it calls [`moveBehind`](#objectmovebehindbackward). |
| `frontmost`       | Object *(read/write)* | The frontmost child. Setting it moves a child to the front. |
| `backmost`        | Object *(read/write)* | The backmost child. Setting it moves a child to the back. |
| `forwardActive`   | Object *(read-only)* | The next active sibling in front (skipping inactive). |
| `backwardActive`  | Object *(read-only)* | The next active sibling behind. |
| `frontmostActive` | Object *(read-only)* | The frontmost *active* child. |
| `backmostActive`  | Object *(read-only)* | The backmost *active* child. |

### Pointer / hover

| field | type | description |
|---|---|---|
| `isHovered`     | boolean *(read-only)* | Whether the pointer is currently inside this object. |
| `behindHover`   | boolean *(read-only)* | Whether some other sibling in front of this one is hovered (used internally to short-circuit hover checks). |
| `ownPointer`    | boolean *(read/write)* | If true, this object captures the pointer — its children share its `pointerX/Y`, and parent-level pointer movements no longer descend into it. On the root, this corresponds to LÖVE's relative mouse mode. |
| `pointerX`      | number *(read/write)* | The pointer X relative to this object's coordinate space. Writing it implicitly sets `ownPointer = true`. |
| `pointerY`      | number *(read/write)* | As above, for Y. |
| `parentPointerX`| number *(read-only)* | The pointer X in this object's parent's space (i.e. the position used for hover checks against this object). |
| `parentPointerY`| number *(read-only)* | As above, for Y. |
| `hoverTarget`   | Object / `false` / `nil` *(read-only)* | The **immediate child** that the hover passed down into — i.e. the next link in the hover chain, not the deepest hovered object. To reach the deepest, follow `hoverTarget.hoverTarget. ...` until you hit `nil` or `false`. The value is `nil` if no child captured the hover, and `false` if hover stopped at this object explicitly (e.g. its `hovered` callback returned `true`). |

### Presses

| field | type | description |
|---|---|---|
| `isPressed`    | boolean *(read-only)* | Whether at least one press is currently on this object. |
| `presses`      | [Array.Proxy](Array#arrayproxy) *(read-only)* | The IDs (button numbers / touch IDs) of currently-active presses on this object. |
| `pressTargets` | table-proxy *(read/write)* | Map from press ID to the *child* the press is currently delegated to. Writing `pressTargets[id] = child` calls [`setPressTarget`](#objectsetpresstargetpress-target-) — only children of self may be assigned, and only IDs already attached to self are valid. |

### Listeners

| field | type | description |
|---|---|---|
| `isListener`        | boolean *(read/write)* | Whether this object is on the global input-listener chain. Writing it calls [`addListener`](#objectaddlistener) / [`removeListener`](#objectremovelistener). |
| `isListening`       | boolean *(read/write)* | Whether this listener actively receives events (a paused listener stays in the chain but is skipped). |
| `listenerPriority`  | number *(read/write)* | Higher priorities run earlier. Negative priorities run *after* LÖVE's own callback for the same event. |
| `previousListener`  | Object *(read/write)* | The previous listener in the chain. Writing it inserts self after that listener. |
| `nextListener`      | Object *(read/write)* | The next listener. Writing it inserts self before. |
| `firstListener`     | Object *(read/write)* | (Class only) The first listener in the global chain. Writing replaces it. |
| `lastListener`      | Object *(read/write)* | (Class only) The last listener. |

## Hierarchy

### `Object:setParent(parent)`
*(Also available as `obj.parent = parent`.)*

Re-parents `self` under `parent`. Pass `nil` to detach (the object becomes a child of the root). Raises an error if `parent` is a descendant of `self` (which would create a cycle in the tree).

If `parent` is inactive and `self` is active, `self` becomes inactive. Conversely, detaching re-activates `self` if `activeSelf` is true.

### `Object:isChildOf(other)` → boolean
Whether `self` is a descendant of `other` — directly (a child) or indirectly (a grandchild, great-grandchild, …).

### `Object:ancestors(includeSelf?)` → iterator
Walks this object's parent, then its parent's parent, etc., up to the root. Pass `true` to also include `self` as the first yielded value. Built on [`floof.iterate`](floof#floofiteratestart-factory-includestart--iterator-triple).

### `Object:delete()`
Removes `self` from its parent, fires `"removedfrom"` / `"adopted"` then `"deleted"`, and marks it as deleted. Any operation on a deleted object afterwards raises an `Invalid <name>: deleted` error.

> This does **not** automatically remove the `Object` from memory; you need to remove all references to it in order to actually free it. [*learn more*](https://www.lua.org/manual/5.1/manual.html#2.10)

## Activation

An object counts as **effectively active** (`isActive == true`) only when its own `activeSelf` is true *and* every one of its ancestors is also effectively active. So deactivating a parent automatically deactivates all its descendants without changing their own `activeSelf` flag — re-activating the parent restores them.

### `Object:setActiveState(state)`
*(Also available as `obj.activeSelf = state`.)*

Sets `activeSelf` to `state` (a boolean). Activates / deactivates the object and its descendants recursively (descendants are only flipped if their own `activeSelf` permits, transitively). When deactivating, in-flight presses on `self` are stopped.

## Z-ordering and depth

Among siblings, objects are kept in a doubly-linked list ordered by `z` (descending — front to back). A new sibling enters the list at the position consistent with its `z` (placed ***in front of*** siblings with equal `z`).

### `Object:setDepth(z)`
*(Also `obj.z = z`.)*

Sets the depth and re-positions the object among siblings. Triggers `"depthchanged"`.

### `Object:moveInFront(forward?)`
*(Also `obj.forward = sib`.)*

Moves `self` so it sits directly in front of `forward` (a sibling) — i.e. `self.z` becomes `forward.z` and `self` is placed just before `forward` in the depth list. If `forward` is `nil`, `self` is moved to be the **back-most** sibling (this matches the semantics of writing `obj.forward = nil`: there is nothing in front of self, because self is at the back).

### `Object:moveBehind(backward?)`
*(Also `obj.backward = sib`.)*

Moves `self` to sit directly behind `backward`. With `nil`, moves to the **front-most** position.

### `Object:moveToFront(child)` / `Object:moveToBack(child)`
*(Also `obj.frontmost = ch` / `obj.backmost = ch`.)*

Moves `child` to the front / back of `self`'s children. `child` must be a child of `self`.

## Hierarchy iteration

All of these are built on [`floof.iterate`](floof#floofiteratestart-factory-includestart--iterator-triple), so they share the same semantics — including an optional `includeSelf` flag, which (when truthy) makes the iterator yield the start value itself before continuing.

### `Object:forwards(includeSelf?)` / `Object.forwards(start, includeSelf?)` → iterator
Iterates from `self` (or `start`) toward its frontmost sibling. With `includeSelf` truthy, the start sibling is yielded first.

### `Object:backwards(includeSelf?)` / `Object.backwards(start, includeSelf?)` → iterator
Iterates from `self` toward its backmost sibling. With `includeSelf` truthy, the start sibling is yielded first.

### `Object:frontToBack()` → iterator
Iterates `self`'s children from front to back. The frontmost child is always included as the first value (this wraps `forwards(self.frontmost, true)` internally).

### `Object:backToFront()` → iterator
Iterates `self`'s children from back to front. The backmost child is always included as the first value.

### `Object:hierarchyForwards(includeSelf?)` → iterator
Depth-first, front-to-back walk over the entire subtree rooted at `self`. With `includeSelf` truthy, `self` is yielded first.

### `Object:hierarchyBackwards(includeSelf?)` → iterator
Reverse depth-first walk. With `includeSelf` truthy, `self` is yielded first.

## Pointer and hover

A pointer is implicitly the LÖVE mouse, but every `Object` may take ownership of its own pointer (`ownPointer = true`), at which point the parent's pointer no longer drives this subtree's hover/press logic.

### `Object:getPointerPosition()` → `x, y`
Returns the pointer position as seen by `self` — i.e. its own pointer if `ownPointer`, otherwise the parent's. On the root, returns the LÖVE mouse position.

### `Object:movePointer(x?, y?, ...)`
On the class — moves the LÖVE mouse. On an instance — moves this object's own pointer; if neither `x` nor `y` is given, the object **releases** its pointer (`ownPointer = false`). When passing both coordinates, `ownPointer` is implicitly turned on.

The extra `...` are forwarded to all generated `hovered` / `unhovered` / `dragged` callbacks as trailing arguments.

### `Object:cancelHover(...)`
Force-cancels the hover state on `self`, then re-runs hover detection on the siblings in front of `self`. Use this to force-cancel hover on an object; it will remain cancelled until the cursor **exits and re-enters** its shape.

### `Object:shapeChanged(...)`
Tells the framework that the hit-shape of `self` (its `check` callback) has changed. Re-runs `hovermoved` with zero delta on a hovered object (and cancels hover if it's a miss); also re-checks every active press on the object using `dragged` with zero delta (*this is why it's important not to assume `hovermoved`/`dragged` will only be called once per frame*). Use this when you've changed the shape or position of an object outside the framework's notice and want hover to resync.

### `Object.isTouchPress(id)` → boolean
Whether the given press ID is currently a touch press (as opposed to a mouse-button or programmatical press).

## Presses

### `Object:getPressPosition(press)` → `x, y`
Returns the position of the given press — for a touch press, the touch's tracked position; for a mouse press, the current pointer position. Raises an error if `press` is not currently active on `self`.

### `Object:getPressTarget(press)` → child or nil
Returns the descendant that this press has been delegated to.

### `Object:setPressTarget(press, target?, ...)`
Forces the given press to be delegated to `target` (a child of `self`), cancelling the press on the previous target. With `target == nil`, releases the press. Raises an error if `target` is not a child of `self`, if `target` is inactive, or if `press` is not active on `self`.

### `Object:pressPointer(press, ...)`
Begins a synthetic press on `self`'s pointer (only allowed when `self.ownPointer` is true). `press` is the press ID you choose; it must not match an active touch press. Useful for triggering presses from keyboard / gamepad input.

### `Object:releasePointer(press, ...)` → previous target
Ends a synthetic press started with `pressPointer`. Returns the descendant the press was delegated to (or `nil`).

## Input listeners

Listeners are objects subscribed to the global input event chain. Any LÖVE callback that the hover/press system doesn't already handle (e.g. `keypressed`, `gamepadaxis`, `textinput`, …) is dispatched through this chain.

Listeners are kept in a single ordered chain, sorted by descending `listenerPriority` (higher priority runs first). Listeners with a **negative** priority are dispatched *after* LÖVE's own callback for the event has run, instead of before — useful when you want to react to an event only if nothing else handled it.

### `Object:addListener()`
Inserts `self` into the listener chain. The position is determined by `listenerPriority`.

### `Object:removeListener()`
Removes `self` from the listener chain.

### `Object:setListenerPriority(p)`
*(Also `obj.listenerPriority = p`.)*

Sets the priority and re-positions `self` if it is on the chain.

### `Object:listenBefore(other?)`
*(Also `obj.nextListener = other`.)*

Inserts `self` before `other` in the chain (or at the end if `other` is `nil`).

### `Object:listenAfter(other?)`
*(Also `obj.previousListener = other`.)*

Inserts `self` after `other` (or at the front if `nil`).

### `Object:setListeningStatus(value)`
*(Also `obj.isListening = value`.)*

Pause (false) / resume (true) listening without removing from the chain.

### `Object:iterateListener(includeSelf?)` / `Object:backtrackListener(includeSelf?)` → iterator
Iterate the listener chain from `self` forward / backward. With `includeSelf` truthy, `self` itself is yielded first. Built on [`floof.iterate`](floof#floofiteratestart-factory-includestart--iterator-triple).

### `Object:iterateListeners()` / `Object:backtrackListeners()` → iterator
Iterate the entire global listener chain forward (from the first listener) / backward (from the last). The endpoint is always included as the first value.

### `Object:listenerEvent(name, ...)`
*(Also `Object.listenerEvent(name, ...)` on the class.)*

Manually dispatches an event named `name` through the listener chain. Only invokes active, listening receivers. On the class, this is what the main loop calls for forwarded events; on instances, only that instance's chain is walked.

A receiver **consumes** the event by returning a truthy value from its callback: the remaining listeners are skipped, LÖVE's own callback for that event is not invoked, and `listenerEvent` returns `true`. Only a [callable](floof#floofiscallablevalue--boolean) callback can consume; a non-callable field of the same name is still read but never stops the chain.

## Messaging

Each of these calls an instance method named `name` on a set of receivers, forwarding the trailing arguments. They differ in scope and in whether inactive objects are skipped.

### `Object:call(name, ...)`
Calls `self[name](self, ...)`. Equivalent to `self:name(...)` but lets `name` be dynamic.

### `Object:send(name, ...)`
Calls `name` on each *active* child of `self` (front to back).

### `Object:sendAll(name, ...)`
As `send`, but does **not** skip inactive children.

### `Object:broadcast(name, ...)`
Calls `name` on every *active* descendant in the subtree rooted at `self` (depth-first, front to back).

### `Object:broadcastAll(name, ...)`
As `broadcast`, but does not skip inactive descendants.

## Drawing

### `Object:render()`
*(Also `Object.render()` on the class.)*

Walks the subtree, calling `predraw` / `draw` / `postdraw` callbacks in the right order. Before each `draw`, the renderer saves a fresh graphics state with `love.graphics.push("all")` and restores it afterwards — that way, if a draw callback forgets to reset its color, transform, etc., the sibling drawn next still starts from a clean slate. Children with negative `z` are drawn *behind* their parent (i.e. before `parent:draw` runs).

You normally don't need to call this directly — the main loop calls it after `update` each frame. Call it manually when rendering to a custom canvas.

## Event handlers

`Object` exposes a global event-handler system — a way to subscribe a function to an event name without having to define a method on every receiver. Handlers are keyed by event name, optionally constrained to a class / instance "who", and ordered by priority.

### `Object.registerHandler([who?,] event, handler, priority?)`
Registers a handler. If `who` is a class or instance, the handler runs only when the event fires for `who` (or any subclass / instance). If omitted, the handler runs for dispatches of `event` without a target. `priority` defaults to `0`; higher runs earlier.

Re-registering the same `(who, event, handler)` triple replaces the previous entry (priorities can be updated this way).

```lua
Object:registerHandler("func", ...) -- fires when invokeHandlers is called with any target Object

Object.registerHandler("func", ...) -- fires when invokeHandlers is called with no target Object
```

### `Object.removeHandler([who?,] event, handler)`
Removes a handler.

### `Object.invokeHandlers([who?,] event, ...)`
Manually fires `event` on every matching handler. The framework calls this internally for lifecycle / input events; you can also fire your own custom events with it.

```lua
Object.invokeHandlers("resize", ...) -- invokes a global "resize" event which will only call handlers defined without a [who]

obj:invokeHandlers("func", ...) -- invokes an event which will only call handlers defined for [obj] or any of its classes
```

## Main loop

### `Object.initialize(arg)`

Replaces `love.run` with a loop driven by floof. Call this **once** from `main.lua` after constructing your initial scene:

```lua
Object.initialize(arg)
```

The loop does, each frame:

1. Drain `love.event.poll_i()` and dispatch each event through the floof system. `quit`, `mousepressed/moved/released`, `wheelmoved`, `touchpressed/moved/released`, `resize` and a handful of focus events are handled specially; the rest go through the listener chain.
2. Call `update(dt)` on every active descendant of the root (depth-first, front to back), then dispatch the global `update` event handlers, then call `love.update`.
3. If `love.graphics.isActive()`, clear and call `Object.render()`, then present.
4. Sleep 1ms.

**Quit handling.** When the user closes the window, `quit` is dispatched first to global handlers, then to every object in the tree (via their `quit` callback), then to `love.quit`. If any of these returns a truthy value the quit is *blocked* — the program keeps running, and the framework prints a warning identifying which handler blocked it. (Set `WARN_QUIT_BLOCK = false` at the top of `object.lua` to suppress the warning.) Once a quit is allowed to proceed, every object receives a `finalize` callback right before LÖVE shuts down.

**Mouse capture.** After `Object.initialize`, calls to `love.mouse.setRelativeMode(value)` are intercepted and rerouted to set `Object.ownPointer` instead, so floof's hover/press state stays consistent with LÖVE's relative mouse mode.

> If LÖVE isn't loaded (i.e. `love` is `nil`), `Object.initialize` does nothing. Most of the framework still works without LÖVE — you just have to drive events yourself via `Object.invokeHandlers` / `Object.listenerEvent` and write your own main loop.
