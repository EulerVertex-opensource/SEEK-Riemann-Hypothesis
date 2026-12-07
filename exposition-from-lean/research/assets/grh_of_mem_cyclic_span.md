---
type: lemma
title: "Local translates at a split place preserve the Hecke polynomial system"
status: draft
source:
  kind: note
depends_on: [grh_has_hecke_poly_at_iff]
uses_definitions: [grh_space_2, grh_space_forms, grh_hecke_split, grh_supported_on]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsEigenform.of_mem_cyclicSpan"
  module: "Lib.GaloisRep.LocalGlobal.LocalTranslates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/LocalGlobal/LocalTranslates.lean"
  lines: "91-97"
  statement_hash: "02df7292dc0f"
  proof_hash: "ac573d32f274"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Let $`n`$ be a finite index set and put $`N=|n|`$. Take a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) $`V`$ of signature $`1`$ indexed by $`n`$, so $`V`$ consists of a matrix $`J`$ over $`E`$ and an adelic change of basis $`a`$ for which $`a^*Ja`$ is the identity at every place, with $`J`$ viewed adelically. Let $`\kappa`$ be a weight, given by a function $`\mathbb N\to\mathbb N`$ of column multiplicities and an integer determinant exponent at each infinite place. Let $`w`$ be a finite place of $`E`$ with $`\bar w\ne w`$, where the bar denotes CM conjugation.

Write $`W=\mathcal A_\kappa(V)`$ for the complex [space of algebraic modular forms](../definitions/grh_space_forms.md) of weight $`\kappa`$ on $`V`$, and let $`\pi`$ be its right-translation representation of the finite adelic unitary group $`G_f`$. Let $`\iota_w:\mathrm{GL}_N(E_w)\to G_f`$ be the local-to-adelic homomorphism at the split place $`w`$, which relabels the matrix indices by the chosen numbering of $`n`$ and then applies the split-place embedding. Here $`E_w`$ is the completion at $`w`$. Take $`x,y\in W`$ and a family $`P=(P(u))_{u\in\Sigma_f}`$ of polynomials in $`\mathbb C[X]`$, where $`\Sigma_f`$ is the set of finite places of $`E`$.

A form $`f`$ is an eigenform for the Hecke polynomials $`P`$ if $`f\ne 0`$ and, outside a finite set of finite places $`u`$, whenever the residue field cardinality $`q_u`$ is a prime number, the place $`u`$ is split and the following holds. The form $`f`$ is fixed by $`K_u`$, the subgroup of the standard integral subgroup of $`G_f`$ with identity components outside $`\{u,\bar u\}`$, and there is a sequence $`t:\mathbb N\to\mathbb C`$ such that

```math
P(u)(X)=\sum_{j=0}^{N}(-1)^j q_u^{\binom{j}{2}}t(j)X^{N-j},
\qquad T_{u,j}f=t(j)f\quad\text{for every }j\in\mathbb N.
```

Here $`T_{u,j}`$ is the [Hecke operator](../definitions/grh_hecke_split.md) on $`W`$ at $`u`$, computed using the split-place embedding at $`u`$.

Suppose $`x`$ is an eigenform for $`P`$, $`y`$ belongs to the complex linear span of $`\{\pi(\iota_w(g))x:g\in\mathrm{GL}_N(E_w)\}`$, the cyclic span of $`x`$ under the local representation $`\pi_w`$, and $`y\ne 0`$. Then $`y`$ is an eigenform for $`P`$.

## Proof

Enlarge the finite exceptional set for $`x`$ by $`w`$ and $`\bar w`$, and let $`u`$ be a place outside it with $`q_u`$ prime. Each element $`\iota_w(g)`$ has identity components outside $`\{w,\bar w\}`$, so it commutes with $`K_u`$ and with the Hecke operators at $`u`$, which only involve components at $`u`$ and $`\bar u`$; hence every translate $`\pi(\iota_w(g))x`$ is fixed by $`K_u`$ and satisfies $`T_{u,j}\pi(\iota_w(g))x=t(j)\pi(\iota_w(g))x`$ with the same sequence $`t`$ as $`x`$. These conditions are linear, so they pass to $`y`$, which is nonzero by assumption.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/LocalGlobal/LocalTranslates.lean#L91-L97)

```lean
/-- If a form x on V is an eigenform for the system P of Hecke polynomials, then so is every
non-zero y in the span of the translates of x under the local group GL_n(E_w) at a split
place w. -/
lemma IsEigenform.of_mem_cyclicSpan {y P} (h : IsEigenform x.1 P) (hy :
  y ∈ cyclicSpan (localFormRep V κ hw).ρ x) (_ : y ≠ 0) : IsEigenform
  y.1 P := ⟨by simpa, h.2.mp (.mono ((toFinite {w}).star.insert w).compl_mem_cofinite fun _ _ ↦ (by
  peel ·; rw [hasHeckePolyAt_iff, mem_span] at *
  use hy _ (by simp [-mem_supportedOn]; intros; rw [← mul_apply, ← map_mul,
    commute_supportedOn_trivialOn ‹_›] <;> aesop)
  peel this.2; simpa using hy (eigenspace ..) (by simp_all [← heckeSplit_comm_of_trivialOn])))⟩
```
