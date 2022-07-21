# PGFmath
## Postfix operator `R`

Similar to `\segments[<num>]` in PSTricks, the postfix operator `R` allows
to use an arbitrary number of segments of a circle to be used instead of an angle.

With the key `full arc = <num>` the amount of segments will be setup.
Calling `full arc` with an empty value disables the segmentation and 1&thinsp;R equals 1°.

When used with `full arc = 2*pi` the `R` operator works the same as the `r` operator (converting radians to degrees).

### Example
This example is taken from [my answer on TeX.sx](https://tex.stackexchange.com/a/144297/16595) to [Anthony Peter](https://tex.stackexchange.com/users/25018/anthony-peter)'s [question](https://tex.stackexchange.com/q/144293/16595).

Note that `smallR` and `bigR` are only PFGmath functions and do *not* show the usage of the `R` operator.

**Code**
```Latex
\documentclass[tikz]{standalone}
\usetikzlibrary{qrr.misc}
\begin{document}
\begin{tikzpicture}[
  declare function={smallR=1; bigR(\n)=smallR+.05*\n; segments=20;},
  full arc=segments]% same as \degrees[segments] in PSTricks
\foreach \iN[evaluate={\endRadius=bigR(\iN+1);}, use int=0 to segments-1]
  \filldraw[fill=gray!50] (\iN R:\endRadius)
    arc [radius=\endRadius, start angle=+\iN R, delta angle=+1R] -- (\iN R+1R:smallR)
    arc [radius=smallR, end angle=\iN R, delta angle=-1R]        -- cycle;

\node                                              {$\phi^2$};
\node at (north west:{sqrt 2 * bigR(segments/2)})  {$\{\Omega\}_{i=1}^n$};
\node[rotate=-.5R, right] at (-.5R: bigR segments) {$\partial \varphi$};
\end{tikzpicture}
\begin{tikzpicture}[
  declare function={smallR=1; bigR(\n)=smallR+.05*\n; segments=20;},
  full arc=segments]
\filldraw[fill=gray!50] (right:smallR)
  \foreach \iN[evaluate={\endRadius=bigR(\iN+1);}, use int=0 to segments-1] {
    -- (\iN R:\endRadius) arc[radius=\endRadius, start angle=\iN R, delta angle=1R]}
    -- (right:smallR)     arc[radius=smallR, start angle=0, delta angle=-360];

\node                                              {$\phi^2$};
\node at (north west:{sqrt 2 * bigR(segments/2)})  {$\{\Omega\}_{i=1}^n$};
\node[rotate=-.5R, right] at (-.5R: bigR segments) {$\partial \varphi$};
\end{tikzpicture}
\end{document}
```

**Output**

![Snail with radial lines.](https://i.stack.imgur.com/nGIr9.png)
![Snail without radial lines.](https://i.stack.imgur.com/eVSqb.png)

## Function `strrepeat`
The function `strrepeat(<string>, <num>)` returns a string with `<string>` repeated `<num>` times.

This example
```latex
\pgfmathparse{strrepeat("foo", 3)}%
\pgfmathresult
```
would print `foofoofoo`.

## Function `instr`
The function `instr(<string>, <text>)` returns `1` (true) when `<string>` is in `<text>`, otherwise `0` (false).

## Function `strcat`
The function `strcat(<string1>, <string2>, …)` concatenates the parameters.

## Functions `atanXY` and `atanXY`
Older versions of PGFmath had `atan2(<y>, <x>)` setup in that way that it couldn't be used fully with TikZlibrary `calc`. For a long time it uses `atan2(<x>, <y>)`.

For unambiguity reasons, this library provides `atanXY(<x>, <y>)` and `atanYX(<y>, <x>)`.

## Functions `pgfVeclen` ( = `tikzVeclen`) and `tikzveclen`
All these functions accept two parameters and return the length between the two points given by the parameters.

The function `pgfVeclen` and its alias `tikzVeclen` only work with named coordinates and nodes.
The function `tikzveclen` allows any TikZ point notation (without the parentheses), for example `tikzveclen("15:3", "B.north east")`.

The function `tikzveclen` has been used in [an answer of mine](https://tex.stackexchange.com/a/147068/16595) at TeX.sx.

## Functions `pgfAtan` ( = `tikzAtan`) and `pgfAngleBetween` ( = `tikzAngleBetween`)
These function return the angle between between two points.

The function `pgfAtan(<point>)` returns the angle between the origin and the center of the `<point>` node.
The function `pgfAngleBetween(<point1>, <point2>)` returns the angle between the center of the given nodes.

## Function `isEmpty`
The function `isEmpty(<string>)` returns `1` (= true) when `<string> = ""`, otherwise `0` ( = false).

# PGFfor: `use int` and `use float`
Instead of
```latex
\foreach \var in {start, start + delta, ..., end}
```
one can use
```latex
\foreach[use int=start to end step delta]
```
**without** a list in braces.

The values `start`, `end` and `delta` are evaluated by PGFmath at the initialization.

In addition to `use int` that truncates these evaluation to integers, there's also `use float` that doesn't.
The key `use int` has been used in the above example, although it was first developed in [another answer](https://tex.stackexchange.com/a/110996/16595) to [foo bar](https://tex.stackexchange.com/users/19287/foo-bar)'s [question](https://tex.stackexchange.com/q/110962/16595) on how to use declared PGFmath function in `\foreach` loops.

## Tos and Edges to and through points
The keys `edges through`, `edges to` and `tos to` can be used to shorten path specification in TikZ.

```latex
\path (A) [edges to={B, C, [bend left] D}];
\path (A) [edges through=={B, C, [bend left] D}];
```
is a shortcut for
```latex
\path (A) edge (B) edge (C) edge[bend left] (D);
\path (A) edge (B)
               (B) edge (C)
                        (C) edge[bend left] (D);
```

Internally, the `.list` handler is used, this allows to use the usual PGFfor notation:
```latex
\path (A) [edges through={B, C, ..., Z}];
% shortcut for
\path (A) edge (B)
               (B) edge (C)
                        (C) edge …
                         …  edge (Z);
```

# PGFkeys: handlers `.pgfmath`, `.pgfmath int` and `.pgfmath strcat`
While already a lot of values given to keys are evaluated by PGFmath not all of them are.
The key handler `.pgfmath`, `.pgfmath int` and `.pgfmath strcat` can be used to force an evaluation.

The last one is especially useful, for example if you want to [calculate colors](https://tex.stackexchange.com/a/148202/16595):
```latex
color/.pgfmath strcat=
   {"OrangeRed!",(1.2-#1)*100,"!white"}
```

# PGFkeys: key `/utils/if`
Sometimes one wants to use keys (including `insert path`) when a condition does or does not apply. For this we can use
```latex
/utils/if={<cond>}{<keys true>}{<keys false>}
```

An untested key `/utils/IF` exists that allows the syntaxes
```latex
/utils/IF=(<cond>) <keys true> else <keys false>
/utils/IF=(<cond>) <keys true>
```
If either `<keys true>` or `<keys false>` contain `,` or `=`, they need to be put in braces anyway, though.