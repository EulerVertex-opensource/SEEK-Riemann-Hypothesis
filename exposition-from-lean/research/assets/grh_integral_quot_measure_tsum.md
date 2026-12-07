---
type: lemma
title: "Unfolding a subgroup orbit sum against cutoff-weighted Haar measure"
status: draft
source:
  kind: note
depends_on: [grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_subgroup_qms, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "integral_quotMeasure_tsum"
  module: "Lib.Adelic.QuotientMeasure.Unimodular"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/QuotientMeasure/Unimodular.lean"
  lines: "92-95"
  statement_hash: "cb4f753760ba"
  proof_hash: "dc6f56e929b9"
---

## Statement

Let $`G`$ be a second-countable, locally compact Hausdorff topological group equipped with its Borel $`\sigma`$-algebra. Let $`\Gamma\leq G`$ be a subgroup that is discrete in the subspace topology, and let $`\mu`$ be a left Haar measure on $`G`$. Write $`q=\beta_\Gamma\mu`$ for the [cutoff-weighted measure](../definitions/grh_subgroup_qms.md) on $`G`$ obtained by weighting $`\mu`$ by the chosen measurable cutoff $`\beta\colon G\to[0,\infty]`$ for the left action of $`\Gamma`$ with counting measure. The cutoff satisfies $`\sum_{\gamma\in\Gamma}\beta(\gamma g)=1`$ for every $`g\in G`$.

For every $`f\colon G\to\mathbb C`$ that is integrable with respect to $`\mu`$, the function $`g\mapsto\sum_{\gamma\in\Gamma} f(\gamma g)`$ is integrable with respect to $`q`$, and
```math
\int_G \left(\sum_{\gamma\in\Gamma} f(\gamma g)\right)\,dq(g)=\int_G f(g)\,d\mu(g).
```
Here the complex sum is the unconditional sum, with value $`0`$ at any $`g`$ where the family is not summable.

## Proof

Since $`G`$ is a locally compact, second-countable Hausdorff topological group with its Borel $`\sigma`$-algebra and $`\Gamma\leq G`$ is discrete in the subspace topology, [part 3 of cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md) guarantees the existence of a cutoff for the left action of $`\Gamma`$ on $`G`$ with counting measure. Consequently, the chosen function $`\beta\colon G\to[0,\infty]`$ defining $`q=\beta_\Gamma\mu`$ is Borel measurable and satisfies $`\sum_{\gamma\in\Gamma}\beta(\gamma g)=1`$ for every $`g\in G`$. Since $`G`$ is second-countable and $`\Gamma`$ is discrete, $`\Gamma`$ is countable, so every subset of $`\Gamma`$ is measurable and counting measure $`\#_\Gamma`$ is $`\sigma`$-finite. Because $`G`$ is locally compact and second-countable, it is $`\sigma`$-compact; as a left Haar measure, $`\mu`$ is finite on compact sets, hence $`\sigma`$-finite, and is invariant under left multiplication by $`\Gamma`$. Moreover, for every $`g\in G`$, the identity summand $`\gamma=1`$ in the nonnegative sum $`\sum_{\gamma\in\Gamma}\beta(\gamma g)=1`$ gives $`\beta(g)\le 1`$. Therefore $`q(A)=\int_A\beta\,d\mu\le\mu(A)`$ for every Borel set $`A\subseteq G`$, so $`q\le\mu`$ and $`q`$ is $`\sigma`$-finite as well.

Consider the action map $`T\colon G\times\Gamma\to G`$ defined by $`T(g,\gamma)=\gamma g`$, where $`G\times\Gamma`$ carries the product $`\sigma`$-algebra. For any Borel set $`A\subseteq G`$,
```math
T^{-1}(A)=\{(g,\gamma)\in G\times\Gamma:\gamma g\in A\}=\bigcup_{\gamma\in\Gamma}(\gamma^{-1}A)\times\{\gamma\}.
```
Each left translation $`g\mapsto\gamma g`$ is a homeomorphism of $`G`$, so each $`\gamma^{-1}A`$ is Borel; since $`\Gamma`$ is countable and discrete, this is a countable union of measurable rectangles, so $`T`$ is measurable. Write $`T_*(q\otimes\#_\Gamma)`$ for the pushforward of $`q\otimes\#_\Gamma`$ along $`T`$. Since $`q`$ and $`\#_\Gamma`$ are $`\sigma`$-finite, Tonelli's theorem and the definition $`q=\beta\mu`$ give
```math
(T_*(q\otimes\#_\Gamma))(A)=(q\otimes\#_\Gamma)(T^{-1}(A))=\sum_{\gamma\in\Gamma}q(\gamma^{-1}A)=\sum_{\gamma\in\Gamma}\int_G\mathbf{1}_A(\gamma g)\,\beta(g)\,d\mu(g).
```
For each $`\gamma\in\Gamma`$, substituting $`y=\gamma g`$ and using left invariance of $`\mu`$ gives
```math
\int_G\mathbf{1}_A(\gamma g)\,\beta(g)\,d\mu(g)=\int_G\mathbf{1}_A(y)\,\beta(\gamma^{-1}y)\,d\mu(y)=\int_A\beta(\gamma^{-1}y)\,d\mu(y).
```
Interchanging the countable nonnegative sum and integral by Tonelli's theorem, reindexing via the bijection $`\gamma\mapsto\gamma^{-1}`$ of $`\Gamma`$, and applying the cutoff identity $`\sum_{\gamma\in\Gamma}\beta(\gamma y)=1`$, we obtain
```math
(T_*(q\otimes\#_\Gamma))(A)=\int_A\left(\sum_{\gamma\in\Gamma}\beta(\gamma^{-1}y)\right)\,d\mu(y)=\int_A\left(\sum_{\gamma\in\Gamma}\beta(\gamma y)\right)\,d\mu(y)=\int_A 1\,d\mu(y)=\mu(A).
```
Since $`A`$ was an arbitrary Borel subset of $`G`$, we have $`T_*(q\otimes\#_\Gamma)=\mu`$.

Because $`T`$ is measure-preserving from $`q\otimes\#_\Gamma`$ to $`\mu`$ and $`f`$ is $`\mu`$-integrable, the composition $`f\circ T`$ is $`(q\otimes\#_\Gamma)`$-integrable and
```math
\int_G f\,d\mu=\int_{G\times\Gamma}f(\gamma g)\,d(q\otimes\#_\Gamma)(g,\gamma).
```
Since $`q`$ and $`\#_\Gamma`$ are $`\sigma`$-finite, Fubini's theorem implies that for $`q`$-almost every $`g\in G`$ the slice $`\gamma\mapsto f(\gamma g)`$ is integrable with respect to $`\#_\Gamma`$, and that the inner-integral function $`g\mapsto\int_\Gamma f(\gamma g)\,d\#_\Gamma(\gamma)`$ (taken to be $`0`$ wherever the slice is not integrable, by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md)) is $`q`$-integrable with
```math
\int_G\left(\int_\Gamma f(\gamma g)\,d\#_\Gamma(\gamma)\right)\,dq(g)=\int_{G\times\Gamma}f(\gamma g)\,d(q\otimes\#_\Gamma)(g,\gamma)=\int_G f\,d\mu.
```
For every $`g\in G`$, because $`\Gamma`$ is countable and discrete, the slice $`\gamma\mapsto f(\gamma g)`$ is $`\#_\Gamma`$-integrable if and only if $`\sum_{\gamma\in\Gamma}|f(\gamma g)|<\infty`$, which for complex-valued families is equivalent to unconditional summability of $`(f(\gamma g))_{\gamma\in\Gamma}`$. Where the family is summable, its unconditional sum equals $`\int_\Gamma f(\gamma g)\,d\#_\Gamma(\gamma)`$; where it is not summable, both the Bochner integral and the unconditional sum take the value $`0`$ by items 16 and 17 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Therefore $`g\mapsto\sum_{\gamma\in\Gamma}f(\gamma g)`$ agrees everywhere with $`g\mapsto\int_\Gamma f(\gamma g)\,d\#_\Gamma(\gamma)`$, so it is $`q`$-integrable and has integral $`\int_G f\,d\mu`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/QuotientMeasure/Unimodular.lean#L92-L95)

```lean
/-- Unfolding: for a discrete subgroup Γ of a second countable locally compact group G with left
Haar measure μ and f integrable, g ↦ ∑_{γ∈Γ} f(γg) is integrable on Γ\G, with integral ∫_G f
dμ.

Known result: Invariant integration on a quotient (Weil's formula), unfolding, unimodularity. -/
lemma integral_quotMeasure_tsum {f : G → ℂ} (h : Integrable f μ) :
  Integrable (fun g ↦ ∑' γ : Γ, f (γ * g))
  (Γ.qms μ) ∧ ∫ g, ∑' γ : Γ, f (γ * g) ∂Γ.qms μ = ∫ g, f g ∂μ := by simpa [← integral_count_eq_tsum]
  using! ((measurePreserving_orbitMeasure.fubini h).imp_left (·.integral_prod_left))
```
