---
type: lemma
title: "Admissible combinations in a pure tensor chain"
status: draft
source:
  kind: note
depends_on: [grh_is_admissible_comb_single, grh_pure_congr, grh_bind]
uses_definitions: [grh_is_admissible_comb, grh_tensor_chain_pure, grh_integral_away]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsAdmissibleComb.pure"
  module: "New.Seesaw.AdmissibleComb"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/AdmissibleComb.lean"
  lines: "71-77"
  statement_hash: "3817eac4657a"
  proof_hash: "79ffe3444bb3"
---

## Statement

Let $`n\in\mathbb N`$ and let $`p`$ be a proposition. For each $`j\in\mathbb N`$, let $`\alpha_j`$ be an additive group, $`A_j\leq\alpha_j`$ an additive subgroup, and $`F_j`$ a complex vector space. For each $`i\in\mathbb N`$, let $`v_i\colon\alpha_{2i}\times\alpha_{2i+1}\to F_i`$ be a function and let $`f_i\in F_i`$. Fix $`d\in\mathbb N`$, $`B\in\mathbb R`$, and $`m\in\mathbb N`$.

For a complex vector space $`V`$, a function $`w\colon X\to V`$, $`S\subseteq X`$, and $`z\in V`$, recall that $`z`$ is an [admissible combination](../definitions/grh_is_admissible_comb.md) of $`w`$ on $`S`$ for $`(n,e,p,C)`$ if there exists a finitely supported function $`r\colon X\to\mathbb C`$ such that $`\mathrm{supp}r\subseteq S`$, $`e\,r(x)\in\mathbb C^{\mathrm{int},n}`$ for every $`x\in X`$, and $`z=\sum_{x\in\mathrm{supp}r}r(x)w(x)`$. If $`p`$ holds, the same $`r`$ must satisfy $`\sum_{x\in\mathrm{supp}r}|\sigma(r(x))|\le C`$ for every ring automorphism $`\sigma`$ of $`\mathbb C`$. Here $`e`$ is viewed as a complex scalar and $`\mathbb C^{\mathrm{int},n}`$ is the [subring of complex numbers integral away](../definitions/grh_integral_away.md) from $`n`$.

Define $`T_0=\mathbb C`$ and $`T_{k+1}=F_k\otimes_{\mathbb C}T_k`$. For a family $`g=(g_i)_{i\in\mathbb N}`$ with $`g_i\in F_i`$, let $`g^{\otimes}_{< k}\in T_k`$ be the [pure tensor](../definitions/grh_tensor_chain_pure.md) given by $`g^{\otimes}_{<0}=1`$ and $`g^{\otimes}_{< k+1}=g_k\otimes g^{\otimes}_{< k}`$. Put $`Y=\prod_{j\in\mathbb N}\alpha_j`$ and $`S=\{y\in Y:\forall j\in\mathbb N,\ y_j\in A_j\}`$. For $`y\in Y`$, let $`g(y)_i=v_i(y_{2i},y_{2i+1})`$ and let $`w_k(y)=g(y)^{\otimes}_{< k}`$.

If $`f_i`$ is an admissible combination of $`v_i`$ on $`A_{2i}\times A_{2i+1}`$ for $`(n,d,p,B)`$ for every $`i< m`$, then

```math
f^{\otimes}_{< m}\ \text{is an admissible combination of }w_m\text{ on }S\text{ for }(n,d^m,p,|B|^m).
```

## Proof

The recursion for the initial composites of the maps $`a\mapsto g_k\otimes a`$ starts with the identity and, at step $`k`$, applies the linear map $`a\mapsto g_k\otimes a`$. Evaluating at $`1\in\mathbb C`$ gives the two formulas for $`g^{\otimes}_{< k}`$ above.

We induct on $`m`$, proving the implication from the hypotheses for indices $`i< m`$. For $`m=0`$, take the zero family in $`Y`$. It belongs to $`S`$ because every $`A_j`$ contains zero. Its image under $`w_0`$ is $`1=f^{\otimes}_{<0}`$. [A single vector is an admissible combination with bound one](grh_is_admissible_comb_single.md), which gives admissibility at this point with denominator parameter $`d^0=1`$ and bound $`1=|B|^0`$. Both zeroth powers equal $`1`$ even when their bases vanish.

Suppose the result holds at length $`k`$ and assume the local admissibility hypotheses for all $`i< k+1`$. Restricting to $`i< k`$ gives the hypotheses for the induction step at length $`k`$, and $`k< k+1`$ gives local admissibility of $`f_k`$. Apply the transfer of admissible combinations along a complex-bilinear map with the length-$`k`$ combination first, the local combination at $`k`$ second, and the complex-bilinear map $`T_k\times F_k\to T_{k+1}`$ given by $`(a,b)\mapsto b\otimes a`$. This is the canonical tensor map with its arguments flipped. It gives an admissible combination for the value $`f_k\otimes f^{\otimes}_{< k}=f^{\otimes}_{< k+1}`$, using the function

```math
(s,(t,u))\longmapsto v_k(t,u)\otimes w_k(s)
```

on $`Y\times(\alpha_{2k}\times\alpha_{2k+1})`$ and the allowed set $`S\times(A_{2k}\times A_{2k+1})`$. To see the transfer on coefficients, let $`r(s)`$ witness the length-$`k`$ combination and $`c(t,u)`$ the local combination. For fixed $`s\in S`$, tensoring the local expansion with $`w_k(s)`$ gives an inner combination with coefficients $`c(t,u)`$ at the indices $`(s,(t,u))`$. Substituting these inner combinations into the length-$`k`$ expansion by bilinearity gives the product coefficients $`q(s,t,u)=r(s)c(t,u)`$, as in [composition of admissible linear combinations](grh_bind.md). Their support lies in the finite set $`D=\mathrm{supp}r\times\mathrm{supp}c`$, contained in the allowed set. Each scaled coefficient $`d^{k+1}q(s,t,u)=(d^k r(s))(d\,c(t,u))`$ lies in $`\mathbb C^{\mathrm{int},n}`$ by closure under multiplication. If $`p`$ holds, then for every ring automorphism $`\sigma`$ of $`\mathbb C`$, multiplicativity gives
```math
\sum_{(s,(t,u))\in D}|\sigma(q(s,t,u))|
=\left(\sum_{s\in\mathrm{supp}r}|\sigma(r(s))|\right)
 \left(\sum_{(t,u)\in\mathrm{supp}c}|\sigma(c(t,u))|\right)
\le |B|^k |B|=|B|^{k+1},
```
using the two witness bounds and $`B\le |B|`$.

For any $`(s,(t,u))`$ in the allowed set, form $`y`$ from $`s`$ by replacing coordinate $`2k`$ by $`t`$ and coordinate $`2k+1`$ by $`u`$. The two coordinates are distinct, and the replacements lie in their respective subgroups. Every other coordinate retains its membership from $`s\in S`$, so $`y\in S`$. For every $`i< k`$, both $`2i`$ and $`2i+1`$ are less than $`2k`$, hence $`g(y)_i=g(s)_i`$. By [the equality of pure tensor chains with equal factors](grh_pure_congr.md), $`w_k(y)=w_k(s)`$. At coordinate pair $`k`$, the recursion now gives

```math
w_{k+1}(y)=v_k(t,u)\otimes w_k(y)=v_k(t,u)\otimes w_k(s).
```

Write $`\phi(s,t,u)=y`$ for this coordinate replacement. The displayed identity gives a singleton combination with coefficient $`1`$ at $`\phi(s,t,u)\in S`$, denominator $`1`$ and bound $`1`$. Substituting these singleton combinations gives coefficient $`R(y)=\sum_{x\in D,\,\phi(x)=y}q(x)`$ at $`y`$, where $`q(x)`$ denotes the product coefficient at the index $`x`$. Its support lies in the finite set $`\phi(D)\subseteq S`$. Regrouping the tensor expansion over these fibers preserves its value, and $`d^{k+1}R(y)`$ is a finite sum in $`\mathbb C^{\mathrm{int},n}`$. If $`p`$ holds, additivity of $`\sigma`$ and the triangle inequality on each fiber give $`\sum_{y\in\phi(D)}|\sigma(R(y))|\le\sum_{x\in D}|\sigma(q(x))|\le |B|^{k+1}`$. Thus $`R`$ witnesses the required combination on $`S`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/AdmissibleComb.lean#L71-L77)

```lean
lemma pure {α F : ℕ → _} [∀ j, AddGroup (α j)] [∀ j, AddCommGroup (F j)] [∀ j, Module ℂ (F j)] {v :
  ∀ i, α (2 * i) × α (2 * i + 1) → F i} {A : ∀ _, AddSubgroup _} {f} d B m :
  (∀ i < m, IsAdmissibleComb (v i) (A _ ×ˢ A _) n d p B (f i)) → IsAdmissibleComb (fun y : ∀ _, _ ↦
  TensorChain.pure (v · (y _, y _)) m) {y | ∀ j, y j ∈ A j} n (d ^ m) p (|B| ^ m) (TensorChain.pure
  f m) := m.rec (single 0 ∘ by simp) fun m i h ↦ ((i (by grind)).map_bilinear (TensorProduct.mk
  ..).flip (h m .refl)).of_eq_isOfFinOrder_smul fun (s, t, u) _ ↦ ⟨1, .one, update (update s _ t) _
  u, by grind [SetLike.mem_coe], congr($(by simp) ⊗ₜ $(TensorChain.pure_congr (by grind)))⟩
```
