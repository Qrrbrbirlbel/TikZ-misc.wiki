# The TikZ library `positioning-plus`

## Generic anchors
The library defines four generic anchors, namely
 * `corner north east`
 * `corner north west`
 * `corner south west`
 * `corner south east`

These are mostly to be used with circular shapes so that they can aligned better.

The library also supplies the placement keys `corner above left`, `corner above right`, `corner below left` and `corner below right` that work just as their corner-less counterpart but use this generic anchors.

## Using the `node distance` value
The `node distance`s can't be easily accessed from the user.

This library adds the keys `xhsift*` and `yshift*` work the same as their starless version, however they multiply the given value by the node distance.

The instruction
```latex
\tikzset{node distance = 2cm, xshift* = 3}
```
applies a transformation equivalent to `xshift = 6cm`.

The library also adds the PGFmath functions `x_node_dist` and `y_node_dist` which simply evaluates to their value (without any units, obviously).

## Placement keys

Along with `positioning`'s `right = <…> of <…>`, `below left = <…> of <…>`, etc. this library adds the following keys

1. `north left`, `north right`, `south left`, `south right`
2. `west above`, `west below`, `east above`, `east below`
3. `corner north left`, `corner north right`, `corner south left`, `corner south right`
4. `corner west above`, `corner west below`, `corner east above`, `corner east below`

The placement `[corner ]north left = <…> of <…>` works like `left = <…> of <…>` but they instead top-align (north) the nodes instead of centering them vertically.

```latex
[corner ]north left = 1cm of foo
```
is the same as
```latex
anchor = [corner ]north east, xshift = -1cm, at = (foo.[corner ]north west)
```

As aleays both the part before `of` as well as the `of <…>` are not mandotary.