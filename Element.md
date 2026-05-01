# `Element`

`Element` extends [`Object`](Object) with a 2D layout / rectangle model: position, size, padding, margin, alignment, justification, spacing, and scrolling. Children of an `Element` are arranged in a single row or column with flexbox-style layout rules. The class itself acts as the root of the layout hierarchy — its size matches the LÖVE window and is updated automatically on `resize`.

```lua
Element = floof.element

Element.layoutDirection = "column"
Element.spacing = "5%"
Element.justifyChildren = "center"

Box = Element:class("Box")
function Box:draw()
    if self.isPressed then
        love.graphics.setColor(1, 0.85, 0)
    elseif self.isHovered then
        love.graphics.setColor(1, 1, 0.65)
    else
        love.graphics.setColor(1, 1, 1)
    end
    love.graphics.rectangle("line", self.l, self.t, self.w, self.h)
end

Box{ width = "20%", height = "20%" }
Box{ width = "20%", height = "20%" }
```

`Element` inherits everything from [`Object`](Object), including event handlers, hover/press, listeners and the lifecycle. This page documents only what's added.

> The terms used here — *padding*, *margin*, *justify*, *align*, *flex*, *main / cross axis* — come from the world of HTML and CSS. If you've never written CSS, check out the [MDN flexbox guide](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Flexbox); floof's layout is essentially a single-line flexbox per element. The [box model page](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Box_model) is also worth a look for the padding / margin / content distinction.

---

## Table of contents

- [Coming from HTML / CSS](#coming-from-html--css)
- [Coordinates and sizing](#coordinates-and-sizing)
- [Margin and padding](#margin-and-padding)
- [Alignment](#alignment)
- [Layout: justification, spacing, scrolling](#layout-justification-spacing-scrolling)
- [Layout participation](#layout-participation)
- [Locked positioning](#locked-positioning)
- [Layout sorting](#layout-sorting)
- [Indexing children by layout index](#indexing-children-by-layout-index)
- [Iterators](#iterators)
- [Hit-testing](#hit-testing)
- [Events](#events)

---

## Coming from HTML / CSS

If you already know CSS flexbox, here are the differences worth knowing up front:

| concept | CSS | floof |
|---|---|---|
| display mode | `display: flex` (and many others) | every `Element` is always "flex"; there's no block / inline / grid mode |
| main-axis direction | `flex-direction: row / column / row-reverse / column-reverse` | [`layoutDirection`](#elementlayoutdirection-readwrite) — only `row` or `column`. To reverse order, use [`sortingPriority`](#elementsortingpriority-readwrite-number) |
| line wrapping | `flex-wrap: wrap` | not supported — each element lays out on a single main-axis line |
| main-axis distribution | `justify-content` | [`justifyChildren`](#elementjustifychildren-readwrite). Values are axis-specific (`left`/`center`/`right` for rows, `top`/`middle`/`bottom` for columns) instead of `flex-start`/`flex-end`/`center` |
| cross-axis default | `align-items` | [`alignChildren`](#elementalignchildren-readwrite). `stretch` (X) / `expand` (Y) are floof's equivalent of CSS `stretch` |
| per-element override | `align-self` | [`alignX`](#elementalignx-readwrite) and [`alignY`](#elementaligny-readwrite) (or the combined [`align`](#elementalign-write-only-convenience)) — split per axis, not just cross |
| grow / shrink / basis | `flex-grow`, `flex-shrink`, `flex-basis` | not supported per-element. Set [`width`/`height`](#coordinates-and-sizing) as a fraction of the parent for sizing, and use [`expandSpace`](#elementexpandspace-readwrite--boolean) to spread leftover room into the gaps between children |
| gap between items | `gap` | [`space`](#elementspace-readwrite) (raw pixels) or [`spacing`](#elementspacing-readwrite) (fraction of the parent's content area) |
| reordering siblings | `order` | [`sortingPriority`](#elementsortingpriority-readwrite-number) |
| out-of-flow positioning | `position: absolute` (with `top`/`left`/etc.) | [`inLayout = false`](#elementinlayout-readwrite--boolean), then position with `x`/`y` or alignment |
| stacking | `z-index` (only on positioned items) | [`z`](Object#z-ordering) on every `Object` |
| scrolling | `overflow: auto` / `scroll` | [`scroll`](#scrolling) is automatic when children overflow on the main axis |
| `width: 50%`, `height: 50%` | percentage of parent's content-box width | [`width`](#coordinates-and-sizing) / [`height`](#coordinates-and-sizing) accept `"50%"` or `0.5`, both fractions of the parent's content area |
| margin / padding `%` | percentages resolve against parent's **width** (even for top/bottom) | floof's dynamic margins/paddings resolve against **this element's own** width (X-side) or height (Y-side) |
| margin collapsing | adjacent vertical margins collapse | margins **never collapse**; siblings see each other's full margin |
| `box-sizing` | `content-box` (default) or `border-box` | always border-box-like: `w` / `h` are the outer rectangle including padding, and child sizing percentages resolve against the parent's content area (`w − lp − rp`, `h − tp − bp`) |
| coordinate origin | top-left, Y down | same — top-left, Y down (LÖVE convention) |

In case your CSS instincts are kicking in:

- Setting both `width` (dynamic) and `w` (raw) is an error — dynamic sizing replaces, not supplements, raw sizing. Same for `height`/`h`, margins, and paddings.
- Padding lives on the parent and only affects how children's percentage sizes/positions resolve. There is no "content-box" mode where adding padding makes the element grow.
- `alignChildren` only sets a default for children that don't set their own `alignX` / `alignY`. There's no equivalent of `align-content` (which only matters with wrapping anyway).
- Spacing is *between* children by default. Set [`spaceAround`](#elementspacearound-readwrite--boolean) to `true` for the equivalent of `justify-content: space-evenly` — full-size gaps before the first child and after the last, equal in size to the gaps between children. (There's no built-in equivalent of CSS `space-around`'s half-edges; if you need it, fake it with parent padding.)

---

## Coordinates and sizing

Elements are axis-aligned rectangles. Positions are absolute (in screen space). The framework tracks both center coordinates and edge coordinates and keeps them consistent.

| field | type | description |
|---|---|---|
| `x`, `y` | number *(read/write)* | Center coordinates. Writing moves the element (and all its descendants) without resizing. The `x` / `y` setter bypasses position locks — see [`offsetX`/`offsetY`](#locked-positioning). |
| `w`, `h` | number *(read/write)* | Width and height. Writing them resizes the element symmetrically around its center, and propagates the change to any child that has a relative `width`/`height` or an alignment that depends on size. Raises an error if the element has a dynamic `width` / `height` set (because in that case the raw size is being driven by the parent). |
| `l`, `t`, `r`, `b` | number *(read/write)* | Left, top, right, bottom edges. Writing one of these resizes (or moves, if the element has a fixed `width` / `height`) by changing that edge while keeping the opposite edge in place where possible. |
| `width`, `height` | number \| string *(read/write)* | **Dynamic** size — a fraction of the parent's content area. A string like `"50%"` is parsed automatically; a plain number is taken as a raw fraction (so `0.5` or `1/2` also means 50%). Set to `nil` to disconnect the dynamic size, leaving the raw `w`/`h` static. |

> When you assign `w` or `h` directly, the element resizes around its center. When you assign one of `l`/`t`/`r`/`b`, the **opposite** edge stays put — but only if the element has no fixed `width`/`height`; otherwise the element is moved instead of resized. If `width`/`height` is set, you cannot write `w`/`h` directly, because the size is being calculated from the parent — assigning would conflict.

The class itself (`Element`) tracks the LÖVE window: its `w`/`h` are updated on every `resize` event, which cascades through every child whose size or position depends on the parent.

## Margin and padding

Margin is the space outside an element (between its edge and its siblings / parent's content area); padding is the space inside (between its edge and its children's content area).

Each side has both a **raw** number and a **dynamic** fraction:

| raw | dynamic | meaning |
|---|---|---|
| `lm`, `tm`, `rm`, `bm` | `leftMargin`, `topMargin`, `rightMargin`, `bottomMargin` | per-side |
| `xm`, `ym` | `horizontalMargin`, `verticalMargin` | both X / Y sides |
| `m` | `margin` | all four sides |
| `lp`, `tp`, `rp`, `bp` | `leftPadding`, `topPadding`, `rightPadding`, `bottomPadding` | per-side |
| `xp`, `yp` | `horizontalPadding`, `verticalPadding` | both X / Y sides |
| `p` | `padding` | all four sides |

**Dynamic** values are fractions of the element's own width (for X sides) or height (for Y sides). Writing them accepts a number or a `"X%"` string, just like [`width`](#coordinates-and-sizing). Set to `nil` to disconnect.

**Raw** values are absolute pixel amounts. They cannot be written directly while the corresponding dynamic value is set — that would put two sources of truth in conflict, so the framework raises a `Cannot modify the raw margin/padding of an Element with a dynamic margin/padding` error.

Changing a margin or padding redistributes space among siblings (if this element is in a row/column layout), and resizes children whose size depends on the parent's content area.

## Alignment

Each element is positioned by an *anchor* — derived from explicit alignment, the parent's `alignChildren`, or the parent's `justifyChildren` (for elements in a row/column layout).

### Anchor states

The actual anchor is exposed via the read-only fields `anchorX` / `anchorY`. The values are:

- `anchorX`: `"left"`, `"center"`, `"right"`, or `"stretch"`
- `anchorY`: `"top"`, `"middle"`, `"bottom"`, or `"expand"`

When `stretch` / `expand` is in effect, the element fills the parent's content area minus its own margins along that axis.

### `Element.alignX` *(read/write)*
Per-element X alignment. Accepts `"left"`, `"center"`, `"right"`, `"stretch"`, or `nil`. With `nil`, the alignment is inherited from the parent's `alignChildren` (when this element is in a column layout) or defaults to `"center"`.

### `Element.alignY` *(read/write)*
Per-element Y alignment. Accepts `"top"`, `"middle"`, `"bottom"`, `"expand"`, or `nil`. With `nil`, inherits from the parent's `alignChildren` (in a row layout) or defaults to `"middle"`.

### `Element.align` *(write-only convenience)*
A combined string setter. Accepts:

- `"left"` / `"center"` / `"right"` / `"stretch"` — sets `alignX` only
- `"top"` / `"middle"` / `"bottom"` / `"expand"` — sets `alignY` only
- a hyphenated pair (`"top-left"`, `"left-top"`, `"middle-stretch"`, …) — sets both
- `nil` — clears both

Order in the pair doesn't matter; the parser figures out which axis each token belongs to.

## Layout: justification, spacing, scrolling

`Element` arranges its children in a single row or column (the **main axis**), perpendicular to a single **cross axis** that is governed by `alignChildren`.

### `Element.layoutDirection` *(read/write)*
`"row"` or `"column"`. Default `"column"`. Writing converts existing alignment / justification settings to their counterparts on the new axes (e.g. `justifyChildren = "left"` becomes `"top"` when switching from row to column).

### `Element.justifyChildren` *(read/write)*
How to distribute children along the **main axis**.

- In a row: `"left"`, `"center"`, `"right"`.
- In a column: `"top"`, `"middle"`, `"bottom"`.

Raises an `Invalid value` error if the value is wrong for the current direction.

### `Element.alignChildren` *(read/write)*
Default `align*` for children that don't set their own.

- In a row: `"top"`, `"middle"`, `"bottom"`, `"expand"`.
- In a column: `"left"`, `"center"`, `"right"`, `"stretch"`.

### `Element.spacing` *(read/write)*
A **dynamic** spacing — a fraction of the parent's content area along the main axis. Accepts a number or percentage string. The product of `spacing` and the content size becomes the `space` between adjacent children. Set to `nil` to disable dynamic spacing.

### `Element.space` *(read/write)*
The **raw** spacing in pixels. Cannot be written while dynamic `spacing` is set.

### `Element.totalSpace` *(read-only)* — number
The actual spacing currently between two adjacent children, including any extra space the layout has been asked to distribute (see `expandSpace`).

### `Element.spaceAround` *(read/write)* — boolean
If `true`, spacing is also placed before the first child and after the last; if `false` (default), space is only between adjacent children.

### `Element.expandSpace` *(read/write)* — boolean
If `true`, any extra room left over in the layout (the parent is bigger than the children + spacing; see [extraRoom](#elementextraroom-read-only--number)) is split equally among the gaps.

### `Element.extraRoom` *(read-only)* — number
The unconsumed space along the main axis (children + raw `space`-spacing < content size). When `expandSpace` is on, this is consumed by widening gaps. If it is negative (content overflows container), it is the available scroll range.

### `Element.layoutContentSize` *(read-only)* — number
The total size occupied by children plus their margins + spacing.

### `Element.layoutCount` *(read-only)* — number
The number of children currently participating in the layout.

### Scrolling

When children overflow the parent (negative `extraRoom`), the layout becomes scrollable along the main axis.

| field | description |
|---|---|
| `scroll` *(read/write)*    | The current scroll offset. Clamped to `[minScroll, maxScroll]`. |
| `minScroll` *(read-only)*  | Lower bound for `scroll`. Depends on `justifyChildren`: with start-justification (`"left"`/`"top"`), `minScroll == min(extraRoom, 0)` and `maxScroll == 0`; with center, the range is symmetric; with end-justification, the range is the opposite. |
| `maxScroll` *(read-only)*  | Upper bound for `scroll`. |

## Layout participation

### `Element.inLayout` *(read/write)* — boolean
Whether this element participates in its parent's row/column layout. Default `true`. Setting to `false` removes it from the flow and re-anchors it according to its own `align*` (or, with no align, centers it). Children with `inLayout == false` are positioned by their alignment alone — like absolutely-positioned elements in HTML.

### `Element.layoutIndex` *(read-only)* — number or nil
This element's 1-based position in its parent's layout, or `nil` if it isn't in a layout (either `inLayout == false` or it has no parent).

## Locked positioning

If `lockedX` is true, calls that would translate the element along X (e.g. layout reflow) instead accumulate into `offsetX` — the element stays where it is, and the framework remembers a delta. The same exists for Y.

This is most useful for "drag to reorder" interactions: lock the dragged element, move it manually with `x`/`y`, and the layout will rearrange around it without fighting the drag. When it is supposed to fall back into layout, simply unlock it and set `offsetX`/`offsetY` to zero.

| field | description |
|---|---|
| `lockedX` *(read/write)* | Lock X-axis automatic translation. |
| `lockedY` *(read/write)* | Lock Y-axis. |
| `locked`  *(write-only)* | Sets both at once. |
| `offsetX` *(read/write)* | Accumulated horizontal "intended position" delta. Setting it manually translates the element by the delta. |
| `offsetY` *(read/write)* | Accumulated vertical delta. |

Direct writes to `x` / `y` always succeed — the lock only affects layout-driven motion.

## Layout sorting

The order in which children appear in the layout is determined by their `sortingPriority` (higher first), with ties broken by insertion order. The framework keeps a doubly-linked list of children in layout order.

### `Element.parentElement` *(read-only)* 
The nearest ancestor of the element which is also an element.

> If you parent an element under a non-element object whose parent is an element, the child element will participate in the grandparent's layout (in a situation like:
```
A (Element)
└ B (Object)
  └ C (Element)
```
> C will participate in A's layout). However, the non-object's hit-testing can potentially make these children inaccessible to hover and presses, since these events always have to pass through the full object hierarchy. In general, it is recomended only to parent elements under other elements or scene-objects that take up the whole screen (with check = true) and thus won't cause unexpected hit-testing behavior.

### `Element.sortingPriority` *(read/write)* — number
The element's sort key. Default `0`. Writing it re-positions the element among its siblings and triggers `"reordered"`.

### `Element.previousElement` / `Element.nextElement` *(read/write)*
The siblings immediately before / after this element in layout order. Writing them is equivalent to calling [`moveAfter`](#elementmoveafterprevious) / [`moveBefore`](#elementmovebeforenext).

### `Element.firstChildElement` / `Element.lastChildElement` *(read/write)*
The first and last children in layout order. Writing them moves the assigned child to the corresponding end. The child must be a direct child of `self`.

### `Element:isBefore(other)` → boolean
Whether `self` comes before `other` in their parent's layout order. Raises an error if `other` is not a sibling.

### `Element:moveBefore(next?)`
Moves `self` so it sits directly before `next` in the layout (or to the end of the layout if `next == nil`). `next` must be a sibling — passing a non-sibling raises an error. Fires the `"reordered"` event on `self`.

### `Element:moveAfter(previous?)`
Moves `self` so it sits directly after `previous` (or to the front if `previous == nil`). `previous` must be a sibling.

### `Element:setFirstChild(child)` / `setLastChild(child)`
Convenience for moving a child of `self` to the start / end of the layout. `child` must be a direct child of `self`.

## Indexing children by layout index

When you index an element with a *number* (`parent[i]`), the i-th child by layout index is returned.

- Positive `i` is 1-based: `parent[1]` is the first child in layout order.
- **Negative indices count from the end**: `parent[-1]` is the *last* child in the layout, `parent[-2]` is the second-to-last, etc. `parent[0]` points to the position **after the last child** (so it always returns `nil`).
- Returns `nil` if `i` is out of range.

> This is the same convention as [`Array`](Array#indexing).

## Iterators

All of these are built on [`floof.iterate`](floof#floofiteratestart-factory-includestart--iterator-triple), so they share the same semantics — including an optional `includeSelf` flag, which (when truthy) makes the iterator yield the start value itself before continuing.

### `Element:iterateElement(includeSelf?)` → iterator
Walks layout-order siblings forward, starting *after* `self`. With `includeSelf` truthy, `self` is yielded first.

### `Element:backtrackElement(includeSelf?)` → iterator
Walks layout-order siblings backward, starting *before* `self`. With `includeSelf` truthy, `self` is yielded first.

### `Element:iterateElementChildren()` → iterator
Walks `self`'s children in layout order (front-to-back of the layout list). The first child is always included as the first value (this wraps `iterateElement(self.firstChildElement, true)` internally).

### `Element:backtrackElementChildren()` → iterator
Walks `self`'s children in reverse layout order. The last child is always included as the first value.

### `Element:elementAncestors(includeSelf?)` → iterator
Walks up the chain of `Element` ancestors (skipping any plain `Object` ancestors that the layout machinery doesn't track). With `includeSelf` truthy, `self` is yielded first.

### `Element:iterateElementHierarchy(includeSelf?)` / `Element:backtrackElementHierarchy(includeSelf?)` → iterator
Depth-first walk over the entire `Element` subtree rooted at `self`, in layout order or in reverse. With `includeSelf` truthy, `self` is yielded first.

> The plain [`Object` hierarchy iterators](Object#hierarchy-iteration) (`forwards` / `frontToBack` / `hierarchyForwards` / etc.) walk **z-order** (front to back), while the `Element*` iterators walk **layout order** (the order children appear in the row/column). These are two separate orderings — use z-order for drawing and hover, layout order for arrangement.

## Hit-testing

### `Element:check(x, y)` → boolean
The default `check` callback (used by hover and press detection) returns true if `(x, y)` is inside the element's `[l, r] × [t, b]` rectangle. Override this on a subclass to give an element a non-rectangular hit shape; however, its behavior in relation to other Elements will remain that of an axis-aligned rectangle and can't be changed.

## Events

In addition to the events from [`Object`](Object#object-lifecycle-callbacks), `Element` fires:

- **`reordered`** — after this element's position in its parent's layout order changes (e.g. via `moveBefore`, `moveAfter`, or by setting `sortingPriority`).

The [`addedto`, `orphaned`, `removedfrom` and `adopted` lifecycle events](Object#object-lifecycle-callbacks) from `Object` are also used internally by `Element` to keep the layout list in sync. Your handlers run alongside the framework's, so you can listen on these events without breaking layout.
