### PGF/TikZ library `qrr.shapes.openrectangle`
**Load with** either:

    \usepgflibrary{qrr.shapes.openrectangle}
    \usetikzlibrary{qrr.shapes.openrectangle}

**Files:**

 1. [`pgflibraryqrr.shapes.openrectangle.code.tex`](pgflibraryqrr.shapes.openrectangle.code.tex)
 2. [`tikzlibraryqrr.shapes.openrectangle.code.tex`](tikzlibraryqrr.shapes.openrectangle.code.tex)

**Inspiration:** [Tikz shape similar to rectangle with selective drawing of borders][sh-openrectangle-insp]

[**Example:**][sh-openrectangle-ex-out]
```latex
\documentclass[tikz]{standalone}
\usetikzlibrary{chains} \usetikzlibrary{qrr.shapes.openrectangle}
\tikzset{nodes={rounded corners, text height=\heightof{f}, text width=\widthof{aaaa}, ultra thick, draw, open rectangle fill=blue!40, shape=open rectangle,
  append after command={(\tikzlastnode.south west) edge[to path={rectangle (\tikztotarget)}, very thin] (\tikzlastnode.north east)}}}
\begin{document}
\begin{tikzpicture}[x=1.1cm, Start chain/.style={start chain=ch#1 going below}, Start chain/.list={1,...,4}, node distance=+2pt]\ttfamily
\foreach \ch/\si in {1/{e, n, w, s},
                     2/{nws, ews, ens, enw},
                     3/{en, nw, ws, es},
                     4/{, full, ew, ns}}
  \foreach \Si in \si
    \node[at=(right:\ch), on chain=ch\ch, open rectangle sides=\Si] {\Si};
\end{tikzpicture}
\end{document}
```

### PGF/TikZ library `qrr.shapes.roundedrectangle`
**Load with** either:

    \usepgflibrary{qrr.shapes.roundedrectangle}
    \usetikzlibrary{qrr.shapes.roundedrectangle}

**Files:**

 1. [`pgflibraryqrr.shapes.roundedrectangle.code.tex`](pgflibraryqrr.shapes.roundedrectangle.code.tex)
 2. [`tikzlibraryqrr.shapes.roundedrectangle.code.tex`](tikzlibraryqrr.shapes.roundedrectangle.code.tex)

**Inspiration:** [Wie kann ich mit TikZ Node-Formen zeichnen, die entgegengesetzt abgerundet sind?][sh-roundedrectangle-insp]

**Example:** ([1st output][sh-roundedrectangle-ex-out-2], [2nd output][sh-roundedrectangle-ex-out])
```latex
\documentclass[tikz,convert=false]{standalone}
\usetikzlibrary{shapes.qrr.roundedrectangle}
\tikzset{shape example/.style={color=black!30,draw,fill=yellow!30,line width=.5cm,inner xsep=2.5cm,inner ysep=0.5cm}}
\begin{document}

\begin{tikzpicture}
\node[draw, split rectangle with rounded corners, rectangle with rounded corners radius=5pt, line cap=round, minimum size=1cm]
      (n) {$\alpha\beta$ \nodepart{lower} dq};
\foreach \Angle in {0,2.5,...,359} \draw (\Angle:1) -- (n);
\end{tikzpicture}
\begin{tikzpicture}\Huge
  \node[draw,split rectangle with rounded corners,shape example,rectangle with rounded corners radius=50pt] (n) {\TeX t \nodepart{lower} more \TeX t};
  \foreach \Pos/\Anchor/\Text in {left/below north west,above right/right north west,
                                  above left/left north east,right/below north east,
                                  right/above south east,below left/left south east,
                                  below right/right south west,left/above south west}
    \draw[thin] plot[mark=x,only marks] coordinates {
    (n.\Anchor)} node[\Pos,text depth=+0pt,text height=+3pt] {\tiny\ttfamily\Text};

  \foreach \Pos/\Anchor/\Text in {above/center,above/north,left/west,right/east,below/south,
                                  above left/north west,below left/south west,
                                  below right/south east,above right/north east}
    \draw[thin] plot[mark=x,only marks] coordinates {
      (n.\Anchor)} node[\Pos,text depth=+0pt,text height=+3pt] {\tiny\ttfamily\Text};

  \foreach \Pos/\Anchor/\Text in {above left/mid west,above right/mid east,above/mid,
                                  left/base west,right/base east,
                                  below/base,below/text,below/lower}
    \draw[thin] plot[mark=x,only marks] coordinates {
      (n.\Anchor)} node[\Pos,text depth=+0pt,text height=+3pt] {\tiny\ttfamily\Text};
\end{tikzpicture}
\end{document}
```

### PGF/TikZ library `qrr.shapes.roundedrectangle2`
**Load with** either:

    \usepgflibrary{qrr.shapes.roundedrectangle2}
    \usetikzlibrary{qrr.shapes.roundedrectangle2}

**Files:**

 1. [`pgflibraryqrr.shapes.roundedrectangle2.code.tex`](pgflibraryqrr.shapes.roundedrectangle2.code.tex)
 2. [`tikzlibraryqrr.shapes.roundedrectangle2.code.tex`](tikzlibraryqrr.shapes.roundedrectangle2.code.tex)

**Inspiration:** [Wie kann ich mit TikZ Node-Formen zeichnen, die entgegengesetzt abgerundet sind?][sh-roundedrectangle2-insp]

[**Example:**][sh-roundedrectangle2-ex-out]
```latex
\documentclass[tikz,convert=false]{standalone}
\usetikzlibrary{qrr.shapes.roundedrectangle2}
\tikzset{shape example/.style={color=black!30,draw,fill=yellow!30,line width=.1cm,inner xsep=2.5cm,inner ysep=0.5cm}}
\begin{document}
\begin{tikzpicture}[
  rectangle with rounded corners mode={o,i,h,v},
  rectangle with rounded corners radius={40pt,10pt,20pt,30pt}
  ]\Huge
  \node[shape example,rectangle with rounded corners,name=s]{Rectangle\vrule width 1pt height 2cm};
  \foreach \anchor/\placement in {north west/above left, north/above, north east/above right,
                                  west/left, center/above, east/right,
                                  mid west/right, mid/above, mid east/left,
                                  base west/left, base/below, base east/right,
                                  south west/below left, south/below, south east/below right,
                                  text/left, 10/right, 130/above%
                                 }
  \draw[shift=(s.\anchor)] plot[mark=x] coordinates{(0,0)} node[\placement] {\scriptsize\texttt{(s.\anchor)}};
\end{tikzpicture}
\end{document}
```

### (PGF/)TikZ library `qrr.shapes.heat`
**Load with:**

    \usetikzlibrary{qrr.shapes.heat}

**Files:**

 1. [`pgflibraryqrr.shapes.heat.code.tex`](pgflibraryqrr.shapes.heat.code.tex)
 2. [`tikzlibraryqrr.shapes.heat.code.tex`](tikzlibraryqrr.shapes.heat.code.tex)

**Inspiration:** [Heatmap over country like Google Map](https://tex.stackexchange.com/a/113004/16595)

[**Example:**](https://i.stack.imgur.com/8h4Xn.png)
```latex
\tikz[heat options={
	heat ring 1/.append style={green},
	heat arc 1/.append style={blue},
	heat arc 2-2/.append style={yellow!70!black}}
] {
\node[heat, fill=red] (n) {100};
\fill (n.west) circle[]
      (n.east) circle[]
      (n.north) circle[]
      (n.south) circle[];
\useasboundingbox ([yshift=-2mm]n.south) ([xshift=-2mm]n.west) ([yshift=2mm]n.north) ([xshift=2mm]n.east);
}
```


[nf-code]: tikzlibrarynode-families.code.tex
[nf-insp]: http://tex.stackexchange.com/q/107227/16595
[nf-ex-out]: https://i.stack.imgur.com/9fb2y.png
[nf-more-examples]: https://tex.stackexchange.com/search?q=user%3A16595+node-families
[po-code1]: tikzlibraryqrr.paths.ortho.code.tex
[po-code2]: tikzlibraryqrr.paths.ortho.tex
[po-insp1]: https://tex.stackexchange.com/q/45347/16595
[po-insp2]: https://tex.stackexchange.com/q/102385/16595
[po-insp3]: https://texwelt.de/fragen/1289
[po-ex]: https://tex.stackexchange.com/search?q=user%3A16595+paths.ortho
[timer-code]: tikzlibraryqrr.paths.timer.code.tex
[timer-insp1]: https://tex.stackexchange.com/q/106558/16595
[timer-insp2]: https://tex.stackexchange.com/a/543268/16595
[pi-code]: tikzlibrarypatterns.images.code.tex
[pi-insp]: https://tex.stackexchange.com/q/103980/16595
[sh-openrectangle-insp]: https://tex.stackexchange.com/q/140842/16595
[sh-openrectangle-ex-out]: https://i.stack.imgur.com/V8oS6.png
[sh-roundedrectangle-insp]: https://tex.stackexchange.com/q/122273/16595
[sh-roundedrectangle-ex-out]: https://i.stack.imgur.com/M1RMk.png
[sh-roundedrectangle-ex-out-2]: https://i.stack.imgur.com/lSydR.png
[sh-roundedrectangle2-insp]: https://texwelt.de/fragen/1180
[sh-roundedrectangle2-ex-out]: http://texwelt.de/wissen/upfiles/de1180-0_1.png

[^lineto]: TikZ uses the same timer `\tikz@timer@line` that's used for `--` also for `rectangle`. Without patching `\tikz@rect@B` this can't be changed.
