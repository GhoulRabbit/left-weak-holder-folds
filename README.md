# Left weak Hölder inequalities and color-preserving folds

Zirun Nie · Qiuzhen College, Tsinghua University · Version 1.0, 31 December 2026

[Paper](https://ghoulrabbit.github.io/left-weak-holder-folds/paper.pdf) · [Repository PDF](paper.pdf) · [Source](paper.tex) · [Paper page](https://ghoulrabbit.github.io/left-weak-holder-folds/) · [Version 1.0](https://github.com/GhoulRabbit/left-weak-holder-folds/tree/v1.0)

An edge-colored bigraph satisfies the left weak Hölder inequality exactly when a sequence of color-preserving folds maps all its left vertices to one vertex. This proves the converse of [Coregliano's Theorem 3.3](https://arxiv.org/abs/2205.14703v2) and answers the question in Section 7 about an extremal interpretation of the inequality.

## The finite extremal problem

Suppose the source $H$ has $a$ left vertices and none is isolated. For a finite target $G$, write $t_H(G)$ for the probability that independent uniform maps of the two parts preserve all colored edges. For a set $X$ of left vertices of $G$, retain $X$ and the whole right part to form $G[X]$.

The left weak Hölder inequality is equivalent to the following bisection test. For every finite target and every partition of its left part into two equal halves,

$$
t_H(G)\le \max\{t_H(G[X_0]),t_H(G[X_1])\}.
$$

More generally, let $r$ be the minimum size of the left image of $H$ under a word of folds. Every partition of the target's left part into equal cells has a union $X$ of at most $r$ cells satisfying

$$
t_H(G[X])\ge \frac{r!}{r^a}t_H(G).
$$

The constant is sharp for each $a\ge r\ge 1$, even among connected uncolored sources. For a fixed source, restricting the union to fewer than $r$ cells gives no positive uniform bound. These are Theorems 9.1 and 9.2.

## Minimum images and optimal colorings

An atomic cut involution exchanges two connected open sides and fixes the remaining vertices. The size of any inclusion-maximal set of pairwise inseparable left vertices is $r$. At most $a-r$ oriented atomic folds retract the left part onto any such set. The separation table, and hence $r$, can be computed with at most $\binom{a}{2}$ colored graph isomorphism queries for connected sources.

Theorems 2.2 and 8.1 apply to a vertex color class of a properly vertex-colored graph with edge colors. A decoration can be made uniquely optimal up to automorphisms for a finite positive system exactly when every fold leaves it isomorphic to itself. A collection of candidates retains the maximum for every system if and only if it meets every fold-stable orbit. Corollary 8.2 gives the edge-coloring version for partite uniform hypergraphs.

Theorem 11.1 extends the binary incidence example of [Rozhoň, Theorem 5.2](https://hexagonmath.org/2610.00193v1). It gives edge-transitive graphs whose fold groups are transitive on the left and whose minimum left images are arbitrarily large.

## Proof and sources

[Coregliano's work on bigraph percolation](https://arxiv.org/abs/2408.14257v2) identifies fold-stability as a combinatorial obstruction. We obtain a finite positive system for each stable orbit. The proof extends the [two-mark argument for graph norms](https://hexagonmath.org/2612.00836v1) to signed pair coefficients. It isolates individual connected components by a shared rare label, detects equality of their full exterior neighborhoods and uses a reflection representation on a quotient.

Compile `paper.tex` with XeLaTeX, Times New Roman and XITS Math. Run XeLaTeX until the references stabilize.

## 左弱 Hölder 不等式与保色折叠

Coregliano 定理 3.3 的逆命题成立。任意有限简单边着色二部图满足左弱 Hölder 不等式，当且仅当保色折叠能把左部压成一点。若源图没有左孤立点，这也等价于把任意有限靶图的左部等分成两半时，至少一半保留原同态密度。一般地，设左部有 a 个点，最小折叠像有 r 个点，任意等格划分都可用至多 r 格的并保留至少 r!/r^a 的原密度。对每一组 a、r，即使只看连通单色源图，这个常数也是最优的。对任意固定源图，少于 r 格就没有统一的正下界。

## Citation

Zirun Nie. Left weak Hölder inequalities and color-preserving folds. Preprint, version 1.0, 31 December 2026. https://github.com/GhoulRabbit/left-weak-holder-folds/tree/v1.0

[Citation file](CITATION.cff) · [File checksums](SHA256SUMS)

```bibtex
@unpublished{Nie2026LeftWeakHolder,
  author = {Nie, Zirun},
  title = {{Left weak Hölder inequalities and color-preserving folds}},
  year = {2026},
  note = {Preprint, version 1.0, 31 December 2026},
  url = {https://github.com/GhoulRabbit/left-weak-holder-folds/tree/v1.0}
}
```
