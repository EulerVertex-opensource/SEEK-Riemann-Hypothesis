---
type: lemma
title: "Norms of units congruent to one under a tame endomorphism"
status: draft
source:
  kind: note
depends_on: [grh_exists_alg_hom_of_finite_quotients, grh_gap_hilbert90_unit]
uses_definitions: [grh_is_tame_at_level, grh_is_profinite_ring]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsTameAtLevel.exists_norm"
  module: "Lib.GaloisRep.Hilbert90.TameDescent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Hilbert90/TameDescent.lean"
  lines: "170-187"
---

## Statement

Let $`R`$ be a commutative ring, let $`\sigma\colon R\to R`$ be a unital ring endomorphism, let $`p\in\mathbb N`$, and let $`m\in R`$. Assume that $`\sigma`$ is [tame of order](../definitions/grh_is_tame_at_level.md) $`p`$ at level $`m`$, and that $`R`$ is finite or [profinite](../definitions/grh_is_profinite_ring.md). Let $`x\in R`$ be a unit with $`\sigma(x)=x`$ and $`m\mid x-1`$. Then there is a unit $`z\in R^\times`$ with

```math
m\mid z-1,\qquad m\mid z^{-1}-1,\qquad \prod_{i=0}^{p-1}\sigma^i(z)=x .
```

Here divisibility means membership in the principal ideal $`mR`$.

## Proof

Write $`N(z)=\prod_{i=0}^{p-1}\sigma^i(z)`$.

**Reduction to finite $`R`$.** Suppose $`R`$ is profinite. Let $`Q_k=R/(k!R)`$ with quotient maps $`\pi_k`$ and induced endomorphisms $`\sigma_k`$, and let $`\Lambda\colon\prod_kQ_k\to R`$ be the $`R`$-algebra homomorphism intertwining $`(\sigma_k)_k`$ with $`\sigma`$ given by the [existence of a section through finite quotients](grh_exists_alg_hom_of_finite_quotients.md). Each $`Q_k`$ is finite and $`\sigma_k`$ is tame of order $`p`$ at level $`\pi_k(m)`$. The element $`\pi_k(x)`$ is a $`\sigma_k`$-fixed unit with $`\pi_k(m)\mid\pi_k(x)-1`$, so the finite case gives units $`z_k\in Q_k`$ with $`\pi_k(m)\mid z_k-1`$, $`\pi_k(m)\mid z_k^{-1}-1`$ and $`\prod_i\sigma_k^i(z_k)=\pi_k(x)`$. Put $`z=\Lambda((z_k)_k)`$, a unit with inverse $`\Lambda((z_k^{-1})_k)`$. Write $`z_k-1=\pi_k(m)w_k`$. Since $`\Lambda`$ is an $`R`$-algebra homomorphism, $`z-1=\Lambda((\pi_k(m)w_k)_k)=m\,\Lambda((w_k)_k)`$, and likewise $`m\mid z^{-1}-1`$. Finally, $`\Lambda`$ intertwines the $`\sigma`$'s and restricts to the identity on $`R`$, so

```math
N(z)=\Lambda\Bigl(\bigl(\textstyle\prod_i\sigma_k^i(z_k)\bigr)_k\Bigr)=\Lambda\bigl((\pi_k(x))_k\bigr)=x .
```

**The finite case.** Let $`H=\{u\in R^\times: m\mid u-1\}`$. It is a subgroup of $`R^\times`$, since $`uv^{-1}-1=\bigl((u-1)-(v-1)\bigr)v^{-1}`$; in particular $`z\in H`$ implies $`m\mid z^{-1}-1`$. Because $`\sigma(m)=m`$, $`\sigma`$ maps $`H`$ into itself. As $`R`$ is commutative, $`N\colon H\to H`$ and $`D\colon H\to H`$, $`D(g)=g\,\sigma(g)^{-1}`$, are group homomorphisms. Let $`H^\sigma`$ be the subgroup of $`\sigma`$-fixed elements, which is the kernel of $`D`$. Since $`\sigma^p=\mathrm{id}`$, we have $`\sigma(N(z))=N(z)`$, so $`N(H)\subseteq H^\sigma`$.

We claim that $`\ker N\subseteq D(H)`$. If $`c\in H`$ and $`N(c)=1`$, then [Hilbert 90 for units](grh_gap_hilbert90_unit.md) (a finite ring is Artinian) gives a unit $`g`$ with $`m\mid g-1`$ and $`c\,\sigma(g)=g`$, that is, $`g\in H`$ and $`c=D(g)`$. Therefore

```math
|N(H)|=\frac{|H|}{|\ker N|}\ge\frac{|H|}{|D(H)|}=|\ker D|=|H^\sigma| .
```

Together with $`N(H)\subseteq H^\sigma`$ and finiteness, $`N(H)=H^\sigma`$. By hypothesis $`x`$ is a unit with $`m\mid x-1`$ and $`\sigma(x)=x`$, so $`x\in H^\sigma`$, and there is $`z\in H`$ with $`N(z)=x`$. Then $`m\mid z-1`$ and $`m\mid z^{-1}-1`$, as required.

## Formalization

```lean
lemma exists_norm (h : Finite R ∨ IsProfiniteRing R) (hu : IsUnit x) (hf : σ x = x) (h₁ :
  m ∣ x - 1) : ∃ z : Rˣ, m ∣ z - 1 ∧ m ∣ z⁻¹ - 1 ∧ ∏ i ∈ range p, (σ ^ i) z = x :=
```
