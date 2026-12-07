---
type: lemma
title: "Covering bound for the measure of an operator-norm ball"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "measure_ball_le_covering"
  module: "Lib.DiscreteSeries.Haar.RegularRepL2"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Haar/RegularRepL2.lean"
  lines: "39-51"
  statement_hash: "4f008813da8b"
  proof_hash: "bf77f7eddc55"
---

## Statement

Let $`n`$ be a finite index type, write $`N=|n|`$, and let $`J`$ be a complex $`n\times n`$ matrix satisfying $`J^*=J`$ and $`J^2=I_n`$. Set $`U(J)=\{g\in\mathrm{GL}_n(\mathbb C):g^*Jg=J\}`$. Let $`S`$ be a group equipped with a measurable space for which multiplication $`S\times S\to S`$ is measurable, and let $`\nu`$ be a right-invariant measure on $`S`$. For every group homomorphism $`j:S\to U(J)`$, every $`y\in U(J)`$, and all $`D,R,K\in\mathbb R`$ with $`1\le D`$, $`1\le R`$, and $`3DR^2\le K`$, one has
```math
\nu\bigl(\{s\in S:\|j(s)y\|_{\mathrm{op}}\le R\}\bigr)
\le K^{2N^2}\,\nu\bigl(\{s\in S:\|j(s)-I_n\|_{\mathrm{op}}\le D^{-1}\}\bigr).
```
The norm is the operator norm of the underlying matrix acting on $`\ell^2(n;\mathbb C)`$. The measure values are in $`[0,\infty]`$, with the measure evaluated by its outer measure on arbitrary subsets. The nonnegative real factor $`K^{2N^2}`$ is viewed in $`[0,\infty]`$.

## Proof

Write $`f(s)=j(s)y`$, viewed as a matrix, and put $`A=\{s\in S:\|f(s)\|_{\mathrm{op}}\le R\}`$, $`B=\{s\in S:\|j(s)-I_n\|_{\mathrm{op}}\le D^{-1}\}`$, and $`\delta=D^{-1}/R>0`$. Choose an inclusion-maximal subset $`C\subseteq A`$ such that $`\|f(c)-f(c')\|_{\mathrm{op}}\ge\delta`$ for every pair of distinct elements $`c,c'\in C`$. Such a subset exists by Zorn's lemma, since the union of any inclusion chain of separated subsets of $`A`$ is again separated.

Apply the packing bound for separated points in a finite-dimensional real normed space to $`f`$ on $`C`$ in the real normed space of complex $`n\times n`$ matrices with the operator norm. All the images lie in the closed ball of radius $`R`$ about zero. The real dimension is $`2N^2`$, since there are $`N^2`$ complex entries and each has real dimension two. The packing bound therefore gives
```math
|C|\le \left(1+\frac{2R}{\delta}\right)^{2N^2},
```
where the cardinality $`|C|\in\mathbb N\cup\{\infty\}`$ and the real bound are compared in $`[0,\infty]`$. The right-hand side is finite, so $`C`$ is finite. Moreover, $`DR^2\ge 1`$, and hence
```math
1+\frac{2R}{\delta}=1+2DR^2\le 3DR^2\le K.
```
Raising these nonnegative quantities to the natural-number exponent $`2N^2`$ gives $`|C|\le K^{2N^2}`$.

For each $`s\in A`$ there is some $`c\in C`$ with $`\|f(s)-f(c)\|_{\mathrm{op}}<\delta`$. If $`s\in C`$, take $`c=s`$. Otherwise, if the distance were at least $`\delta`$ for every $`c\in C`$, adjoining $`s`$ would contradict maximality. For this $`c`$, the homomorphism law and cancellation of $`y`$ give the matrix identity
```math
(f(s)-f(c))f(c)^{-1}=f(s)f(c)^{-1}-I_n=j(sc^{-1})-I_n.
```
By the invariance of the operator norm under inversion in $`U(J)`$, the inverse of $`f(c)`$ has the same operator norm as $`f(c)`$, which is at most $`R`$. Submultiplicativity of the operator norm gives
```math
\|j(sc^{-1})-I_n\|_{\mathrm{op}}
\le \|f(s)-f(c)\|_{\mathrm{op}}\,\|f(c)^{-1}\|_{\mathrm{op}}
\le \delta R=D^{-1}.
```
Thus $`A\subseteq\bigcup_{c\in C}Bc`$, where $`Bc=\{s\in S:sc^{-1}\in B\}`$.

Right translation by $`c^{-1}`$ is measurable with measurable inverse given by right translation by $`c`$. Right invariance of $`\nu`$ gives $`\nu(Bc)=\nu(B)`$ for this preimage, including when $`B`$ is an arbitrary subset. By monotonicity and finite subadditivity,
```math
\nu(A)\le \sum_{c\in C}\nu(Bc)=|C|\,\nu(B)
\le K^{2N^2}\,\nu(B).
```
The sum and products are taken in $`[0,\infty]`$, so the calculation includes an empty $`C`$ and an infinite $`\nu(B)`$, with $`0\cdot\infty=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Haar/RegularRepL2.lean#L39-L51)

```lean
/-- Covering bound: let j: S → U(J) be a group homomorphism, ν right invariant, y∈U(J), D, R ≥ 1,
K ≥ 3DR². Then ν{‖j(s)y‖ ≤ R} ≤ K^{2n²} ν{‖j(s)−1‖ ≤ 1/D} (operator norms). -/
lemma measure_ball_le_covering y {D R K} (h : 1 ≤ D) (hR : 1 ≤ R) (hK : 3 * D * R ^ 2 ≤ K) : ν
    {s | ‖(j s * y).1.1‖ ≤ R} ≤ .ofReal (K ^ (2 * card n ^ 2)) * ν {s | ‖(j s).1.1 - 1‖ ≤ D⁻¹} := by
  let f s := (j s * y).1.1
  have ⟨c, m⟩ := @maxChain_spec {s // ‖f s‖ ≤ R} (D⁻¹ / R ≤ ‖f · - f ·‖)
  have e := encard_le_of_separated (by bound) (by bound) (by
    simpa [IsChain, norm_sub_rev] using c :) fun i _ ↦ i.2
  have := (by simpa using e.trans_lt coe_lt_top :).fintype
  grw [← e.trans (ofReal_le_ofReal _), ← tsum_set_const, ← tsum_congr (measure_preimage_mul_right _
    ·.1⁻¹ _), ← measure_iUnion_le, measure_mono]; simp_intro g b; by_contra! H
  refine (H _ ⟨b, m (c.insert fun k a _ ↦ .inl ?_) (by simp) ▸ .inl rfl⟩).not_ge ?_
  grw [div_le_iff₀ (by bound), H _ ⟨k.2, a⟩, ← k.2, ← U.norm_inv (j k * y), ← norm_mul_le]
  repeat simp +arith [f, h.trans', Module.finrank_matrix, ← sq, division_def]
  gcongr; nlinarith
```
