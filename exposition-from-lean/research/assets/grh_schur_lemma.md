---
type: lemma
title: "Schur’s lemma for twisted translations of theta functions"
status: draft
source:
  kind: note
depends_on: [grh_finrank_sq_eq_rel_index]
uses_definitions: [grh_theta_shift_end, grh_riemann_form, grh_theta_space, grh_real_complex_form_dual_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsAppellHumbert.schur_lemma"
  module: "Lib.Shimura.ComplexTheta.ThetaDimension"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/ComplexTheta/ThetaDimension.lean"
  lines: "212-214"
  statement_hash: "b72584496ecd"
  proof_hash: "d45cb9e97ec3"
---

## Statement

Let $`V`$ be a finite-dimensional complex normed vector space and let $`L\subseteq V`$ be a discrete $`\mathbb Z`$-submodule whose real span is $`V`$. Let $`B\colon V\times V\to\mathbb C`$ be a continuous form, real-linear in its first argument and complex-linear in its second, and let $`\chi\colon V\to\mathbb C`$. Let $`E_B`$ be the real bilinear [Riemann form](../definitions/grh_riemann_form.md)

```math
E_B(u,v)=\frac{\mathrm{Im}(B(u,v)-B(v,u))}{2\pi}.
```

Assume that $`\mathrm{Re} B(u,v)=\mathrm{Re} B(v,u)`$ for all $`u,v\in V`$, that $`|\chi(\ell)|=1`$ for every $`\ell\in L`$, and that for every $`\ell\in L`$ and every $`m\in L`$,

```math
\chi(\ell+m)=\chi(\ell)\chi(m)\exp\bigl(\pi i E_B(m,\ell)\bigr).
```

Assume also that $`E_B(u,iu)>0`$ for every nonzero $`u\in V`$. Let $`\Theta_L(B,\chi)`$ be the [theta space](../definitions/grh_theta_space.md), the complex vector space of entire functions $`f\colon V\to\mathbb C`$ satisfying, for every $`\ell\in L`$ and every $`z\in V`$,

```math
f(z+\ell)=\chi(\ell)\exp\bigl(B(\ell,z)+\tfrac12 B(\ell,\ell)\bigr)f(z).
```

Let $`L^\perp=\{a\in V\mid E_B(a,\ell)\in\mathbb Z\text{ for every }\ell\in L\}`$ be the [dual lattice](../definitions/grh_real_complex_form_dual_lattice.md). For $`a\in L^\perp`$, let $`\mathrm{sh}^B_a`$ be the [twisted translation](../definitions/grh_theta_shift_end.md), the endomorphism of $`\Theta_L(B,\chi)`$ given by

```math
(\mathrm{sh}^B_af)(z)=\exp\bigl(-B(a,z)-\tfrac12 B(a,a)\bigr)f(z+a).
```

For every complex-linear endomorphism $`Q`$ of $`\Theta_L(B,\chi)`$, if $`\mathrm{sh}^B_aQ=Q\mathrm{sh}^B_a`$ for every $`a\in L^\perp`$, then there exists $`c\in\mathbb C`$ such that $`Q=c\,\mathrm{id}_{\Theta_L(B,\chi)}`$.

## Proof

By Frobenius' dimension formula for theta functions, the twisted translations $`\mathrm{sh}^B_a`$ with $`a\in L^\perp`$ span $`\mathrm{End}_{\mathbb C}(\Theta_L(B,\chi))`$. Hence $`Q`$ commutes with every endomorphism of $`\Theta_L(B,\chi)`$, and the centre of the endomorphism algebra of a vector space consists of the scalars.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/ComplexTheta/ThetaDimension.lean#L212-L214)

```lean
/-- Schur's lemma: for Appell–Humbert data with positive Riemann form, an endomorphism of the
space of theta functions that commutes with the twisted translations by the dual lattice is
a scalar. -/
lemma IsAppellHumbert.schur_lemma {Q : End ℂ (B.thetaSpace χ)} (h : ∀ a,
  Commute (thetaShiftEnd a) Q) : ∃ c : ℂ, Q = c • 1 := (Algebra.IsCentral.mem_center_iff ℂ).1
  (Subring.mem_center_iff.2 (Commute.span_left (by aesop) · (finrank_sq_eq_relIndex.1.ge ⟨⟩)))
```
