# PGFmath: Postfix operator `R`

Similar to `\segments[<num>]` in PSTricks, the postfix operator `R` allows
to use an arbitrary number of segments of a circle to be used instead of an angle.

With the key `full arc = <num>` the amount of segments will be setup.
Calling `full arc` with an empty value disables the segmentation and 1&thinsp;R equals 1°.

When used with `full arc = 2*pi` the `R` operator works the same as the `r` operator (converting radians to degrees).
## Example
This example is taken from [my answer on TeX.sx](https://tex.stackexchange.com/a/144297/16595) to [https://tex.stackexchange.com/users/25018/anthony-peter](Anthony Peter)'s [question](https://tex.stackexchange.com/q/144293/16595).

Note that `smallR` and `bigR` are only PFGmath functions and do *not* show the usage of the `R` operator.

### Code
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

### Output
![Snail with radial lines.](https://i.stack.imgur.com/nGIr9.png)
![Snail without radial lines.](https://i.stack.imgur.com/eVSqb.png)

# PGFforeach: `use int` and `use float`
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