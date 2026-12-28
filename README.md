# Universality of sparse random graphs for nearly spanning trees of bounded degree

[Read the paper (PDF)](paper/aks-nearly-spanning-trees.pdf) · [LaTeX source](paper/aks-nearly-spanning-trees.tex)

**Dongxiu Cai, Zhengbo Chen and Xiao-Dong Zhang**

School of Mathematical Sciences, MOE-LSC, SHL-MAC<br>
Shanghai Jiao Tong University, 800 Dongchuan Road, Shanghai 200240, P.R. China

Correspondence to [Xiao-Dong Zhang](mailto:xiaodong@sjtu.edu.cn).

## Main result

This manuscript proposes a proof of the Alon–Krivelevich–Sudakov conjecture on nearly spanning trees in random graphs.

There is an absolute constant $C>0$ such that for every fixed integer $\Delta\ge 2$ and every fixed $0<\varepsilon<1/2$, if

$$
np \ge C\Delta\log(1/\varepsilon),
$$

then, with probability tending to one as $n\to\infty$, the same random graph $G(n,p)$ contains every tree on at most $\lfloor(1-\varepsilon)n\rfloor$ vertices with maximum degree at most $\Delta$. Different trees may use different embeddings.

## Proof outline

The argument first passes to a random digraph in which each vertex chooses a fixed number of outgoing arcs. It groups signed embedding counts by directed forest type. At each fixed degree, only unions of directed paths contribute to the leading term. This gives one random polynomial that approximates the counts for all target trees. A missing tree could be extended to a missing tree of every order in an interval, forcing that polynomial to be small throughout a fine grid. A uniform bound on a complex disk and the identity theorem for analytic functions show that the probability of this event tends to zero.

## Build the paper

Use a TeX distribution with pdfLaTeX and the Latin Modern fonts. From the repository root, run

```sh
cd paper
pdflatex -halt-on-error aks-nearly-spanning-trees.tex
pdflatex -halt-on-error aks-nearly-spanning-trees.tex
```

The source includes the bibliography. The second pass resolves the cross-references.
