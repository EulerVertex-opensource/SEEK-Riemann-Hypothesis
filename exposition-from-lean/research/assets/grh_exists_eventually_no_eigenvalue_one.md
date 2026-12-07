---
type: lemma
title: "A neighborhood on which the characteristic polynomial at one has norm at least one"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "exists_eventually_no_eigenvalue_one"
  module: "New.Selmer.HeckeString"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/HeckeString.lean"
  lines: "30-42"
  statement_hash: "716250174f7b"
  proof_hash: "0a6ccf7b7e56"
---

## Statement

Fix [admissible parameters](../definitions/grh_parameters_2.md) $`P`$ and an [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$, let $`E`$ be the CM field of $`D`$, and write $`G_E=\mathrm{Gal}(\Omega/E)`$ for its absolute Galois group, with its given topology. Let $`\ell`$ be prime, let $`K=\overline{\mathbb Q_\ell}`$ with its given nonarchimedean norm, and let $`n`$ be a finite index set of cardinality $`d`$. Let $`T:G_E\to\mathrm{Mat}_{n\times n}(K)`$ be continuous and let $`\delta:\mathbb N\to G_E`$. Suppose $`y\in K`$ and $`A\in\mathrm{Mat}_{n\times n}(K)`$ satisfy
```math
T(\delta(i))=y^i A\qquad\text{for every }i\in\mathbb N,
```
and
```math
\|y^j-1\|=1\qquad\text{for every }j\in\mathbb N\text{ with }1\le j\le 4d+2.
```
Then there exists $`i\in\mathbb N`$ such that, for all $`\varphi`$ in some neighborhood of $`\delta(i)`$,
```math
1\le\bigl\|\chi_{T(\varphi)}(1)\bigr\|,
```
where $`\chi_M(X)=\det(XI-M)`$ is the characteristic polynomial. The finite index set $`n`$ is allowed to be empty.

## Proof

Put $`F(\varphi)=\det(I-T(\varphi))`$. This function is continuous: each matrix entry is continuous, and the determinant is a finite sum of products of entries. Evaluating the characteristic polynomial at $`1`$, $`F(\varphi)=\chi_{T(\varphi)}(1)`$.

The open unit ball $`B=\{x\in K:\|x\|<1\}`$ is also closed, since the metric is ultrametric. Consequently, if $`\|F(\delta(i))\|\ge1`$ for any $`i`$, the open set $`F^{-1}(K\setminus B)`$ is a neighborhood of $`\delta(i)`$ on which the required inequality holds. It therefore suffices to find such an $`i`$.

Suppose, to the contrary, that $`\|F(\delta(i))\|<1`$ for every $`i`$. Let $`p=\chi_{-A}`$. This is a monic polynomial of degree $`d`$: in the determinant defining $`\chi_{-A}`$, the product of all diagonal $`X`$ terms contributes $`X^d`$, and every other term has smaller degree. Since $`K`$ is algebraically closed, $`p`$ splits. Applying the formula for the determinant of a polynomial evaluated at the negative of a matrix with matrix $`-A`$ and polynomial $`1-y^iX`$ gives
```math
F(\delta(i))=\det(I-y^iA)
 =\prod_{\mu\in\mathrm{roots}(p)}(1+y^i\mu),
```
where roots are counted with multiplicity. Multiplicativity of the norm shows that, for each $`i\in\{0,\ldots,d\}`$, there is a root $`\mu_i`$ of $`p`$ such that
```math
\|1+y^i\mu_i\|<1.
```
Indeed, if every factor had norm at least one, their product would have norm at least one. This also covers an empty root multiset, whose product is one.

We show that these $`d+1`$ roots are distinct. Suppose $`0\le i< j\le d`$ and $`\mu_i=\mu_j=\mu`$. The ultrametric inequality gives
```math
\|(1+y^j\mu)-(1+y^i\mu)\|<1.
```
On the other hand, $`\|1+y^i\mu\|<1`$ implies $`\|y^i\mu\|=1`$. For example, apply the strict ultrametric equality $`\|1-x\|=1`$ for $`\|x\|<1`$ to $`x=1+y^i\mu`$ and use $`\|-z\|=\|z\|`$. Since $`1\le j-i\le d\le4d+2`$, the hypothesis gives $`\|y^{j-i}-1\|=1`$. Using $`y^{j-i}y^i=y^j`$ for $`i\le j`$, we obtain
```math
\begin{aligned}
\|(1+y^j\mu)-(1+y^i\mu)\|
&=\|(y^{j-i}-1)y^i\mu\|\\
&=\|y^{j-i}-1\|\,\|y^i\mu\|=1,
\end{aligned}
```
a contradiction.

Thus the nonzero polynomial $`p`$ of degree $`d`$ has $`d+1`$ distinct roots. This is impossible, since a polynomial with more distinct roots than its degree is zero, which would force $`p=0`$, contradicting monicity. Hence some $`i`$ satisfies $`\|F(\delta(i))\|\ge1`$. The neighborhood constructed above proves the conclusion.




## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/HeckeString.lean#L30-L42)

```lean
lemma exists_eventually_no_eigenvalue_one {T : AbsGal D → Matrix n n (PadicAlgCl ℓ)} (c : Continuous
  T) (δ : ℕ → _) {y : PadicAlgCl ℓ} {A} (h : ∀ i, T (δ i) = y ^ i • A) (hy : ∀ j ∈ Set.Icc 1
  (4 * card n + 2), ‖y ^ j - 1‖ = 1) : ∃ i, ∀ᶠ φ in nhds (δ i), 1 ≤ ‖(T φ).charpoly.eval 1‖ := by
  by_contra! a
  simp_rw [eval_charpoly, ← mem_ball_zero_iff] at a
  have (i : Fin (card n + 1)) H := a i ((isClosed_ball ..).preimage_of_continuous.compl_mem_nhds
    (by simpa [h] using! ((congrArg valuation (det_aeval_neg_eq_prod_roots (-A)
    (1 - y ^ i.1 • .X))).trans (map_multiset_prod ..)).trans_ge (Multiset.one_le_prod H)))
  choose z μ m H using by simpa using this
  refine z 0 (eq_zero_of_natDegree_lt_card_of_eval_eq_zero _ (.of_lt_imp_ne fun i j a e ↦
    (valuation.map_sub_lt (H j) (H i)).ne ?_) m (by simp))
  simpa [e, mul_assoc, ← sub_one_mul, NNReal.eq_iff, hy (j - i) (by grind), ← pow_sub_mul_pow
    y a.le] using valuation.map_one_sub_of_lt (H i)
```
