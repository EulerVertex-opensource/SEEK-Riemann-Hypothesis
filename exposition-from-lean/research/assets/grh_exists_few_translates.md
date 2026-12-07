---
type: lemma
title: "Few images span almost all of a spread family’s target space"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_spread]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "exists_few_translates"
  module: "New.Heights.OneDeterminant"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Heights/OneDeterminant.lean"
  lines: "97-111"
  statement_hash: "fe254626a096"
  proof_hash: "846b69d8b1bc"
---

## Statement

Let $`\Theta`$ be any index type, let $`V`$ be a nonzero finite-dimensional complex vector space, and let $`W`$ be a finite-dimensional complex inner product space. Let $`B_s:V\to W`$ be a complex-linear map for each $`s\in\Theta`$, and let $`\eta\in\mathbb R`$ satisfy $`\eta>0`$. Assume that $`B`$ is $`\eta`$-spread [↗](../definitions/grh_is_spread.md), that is, for every complex-linear subspace $`F\subseteq W`$ there exists $`s\in\Theta`$ such that
```math
\dim_{\mathbb C} B_s^{-1}(F)\le \left(\frac{1+\dim_{\mathbb C}F/\dim_{\mathbb C}W}{2}+\eta\right)\dim_{\mathbb C}V.
```
Here dimensions in real expressions are viewed as real numbers, and with the convention that division by zero gives zero; in particular the hypothesis also has a meaning when $`W=\{0\}`$.

Then there exists a finite subset $`t\subseteq\Theta`$ such that
```math
|t|\dim_{\mathbb C}V\le 5\dim_{\mathbb C}W\log(1+\eta^{-1})
```
and
```math
(1-4\eta)\dim_{\mathbb C}W\le \dim_{\mathbb C}\left(\sum_{s\in t}\mathrm{im}B_s\right).
```
The sum denotes the subspace spanned by the indicated images, with the empty sum equal to the zero subspace; $`\log`$ is the natural logarithm.

## Proof

Put $`d=\dim_{\mathbb C}V>0`$ and $`n=\dim_{\mathbb C}W`$. If $`n=0`$, the empty set satisfies both conclusions. Hence assume $`n>0`$.

For a finite subset $`t\subseteq\Theta`$ and a subspace $`F\subseteq W`$, define
```math
T(t)=\sum_{s\in t}\mathrm{im}B_s,\qquad q(F)=\dim_{\mathbb C}(W/F),\qquad \Psi(F)=5n\log\left(1+\frac{q(F)}{n\eta}\right).
```
The quotient dimension identity gives $`q(F)=n-\dim_{\mathbb C}F`$, so $`0\le q(F)\le n`$ and $`\Psi(F)\ge0`$. Set $`C=5n\log(1+\eta^{-1})`$. Call $`t`$ admissible if
```math
|t|d+\Psi(T(t))\le C.
```
The empty set is admissible, since $`q(0)=n`$ and $`\Psi(0)=C`$. Among admissible finite sets choose $`t`$ for which $`\dim_{\mathbb C}T(t)`$ is largest. This is possible because these dimensions belong to the finite set $`\{0,\ldots,n\}`$. Nonnegativity of $`\Psi`$ immediately yields $`|t|d\le C`$.

Write $`F=T(t)`$ and $`q_0=q(F)`$. Suppose, for a contradiction, that $`\dim_{\mathbb C}F<(1-4\eta)n`$, equivalently $`q_0>4\eta n`$. The spread hypothesis supplies an index $`s`$ with
```math
\dim_{\mathbb C}B_s^{-1}(F)\le\left(1-\frac{q_0}{2n}+\eta\right)d.
```
Let $`F'=F+\mathrm{im}B_s`$ and $`r=\dim_{\mathbb C}F'-\dim_{\mathbb C}F`$. Consider the composite of $`B_s`$ with the quotient map $`W\to W/F`$. Its kernel is $`B_s^{-1}(F)`$ and its image is $`F'/F`$. Rank–nullity therefore gives
```math
r=d-\dim_{\mathbb C}B_s^{-1}(F)\ge d\left(\frac{q_0}{2n}-\eta\right)>0.
```
Also $`q(F')=q_0-r\ge0`$, by the quotient dimension identity. Thus both logarithm arguments below are positive. Using $`\log a-\log b=\log(a/b)`$ and $`\log x\le x-1`$ for $`x>0`$, we obtain
```math
\begin{aligned}
\Psi(F')-\Psi(F)
&=5n\log\left(\frac{n\eta+q_0-r}{n\eta+q_0}\right)\\
&\le-\frac{5nr}{n\eta+q_0}\\
&\le-d\frac{5(q_0/2-n\eta)}{q_0+n\eta}\\
&<-d.
\end{aligned}
```
For the last inequality, the denominator is positive and
```math
5(q_0/2-n\eta)-(q_0+n\eta)=\frac32(q_0-4n\eta)>0.
```
Now let $`t'=t\cup\{s\}`$. Then $`T(t')=F'`$ and $`|t'|\le|t|+1`$. Consequently,
```math
|t'|d+\Psi(T(t'))\le(|t|+1)d+\Psi(F')<|t|d+\Psi(F)\le C.
```
Hence $`t'`$ is admissible, yet $`\dim_{\mathbb C}T(t')=\dim_{\mathbb C}F+r>\dim_{\mathbb C}T(t)`$, contradicting the choice of $`t`$. It follows that $`\dim_{\mathbb C}T(t)\ge(1-4\eta)n`$, establishing the second conclusion as well.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Heights/OneDeterminant.lean#L97-L111)

```lean
lemma exists_few_translates {B : Θ → V →ₗ[ℂ] W} {η} (hη : 0 < η) (h : IsSpread B η) [Nontrivial V] :
    ∃ t, #t * finrank ℂ V ≤ 5 * finrank ℂ W * Real.log (1 + η⁻¹) ∧
    (1 - 4 * η) * finrank ℂ W ≤ finrank ℂ ↥(⨆ s ∈ t, (B s).range) := by
  let T (t : Finset Θ) := ⨆ s ∈ t, (B s).range
  let ψ (F : Submodule ℂ W) := 5 * finrank ℂ W * Real.log (1 + finrank ℂ (W ⧸ F) / finrank ℂ W / η)
  refine (exists_maximalFor_of_wellFoundedGT (fun t ↦ #t * finrank ℂ V + ψ (T t) ≤ _) T ⟨∅, by
    simp [ψ]; grw [finrank_quotient_le, div_self_le_one]; simp⟩).imp fun t ⟨ht, m⟩ ↦
    (h (T t)).rec fun s _ ↦ ⟨ht.trans' (by bound), ?_⟩; by_contra
  obtain ⟨_ | _, m⟩ := em (finrank ℂ W = 0), @m (insert s t), (T t).finrank_quotient_add_finrank,
    ((T t).mkQ ∘ₗ B s).index_eq_of_finiteDimensional <;> simp_all [T, index, t.iSup_insert]
  grw [range_comp, ker_comp, ker_mkQ, card_insert_le] at *
  have : ψ (T t ⊔ (B s).range) - ψ (T t) ≤ -finrank ℂ V
  grw [← mul_sub, ← log_div, log_le_sub_one_of_pos] <;> try positivity
  rify [field, (quotientQuotientEquivQuotientSup ..).finrank_eq] at *; nlinarith
  simpa [T, m (by grind), finrank_pos.ne']
```
