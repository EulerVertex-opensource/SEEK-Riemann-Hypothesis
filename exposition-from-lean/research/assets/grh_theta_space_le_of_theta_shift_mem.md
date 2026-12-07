---
type: lemma
title: "The dual-lattice translates of a nonzero theta function span the theta space"
status: draft
source:
  kind: note
depends_on: [lib_theta_group_irreducible, grh_finrank_sq_eq_rel_index]
uses_definitions: [grh_riemann_form, grh_theta_space, grh_real_complex_form_dual_lattice, grh_theta_shift, grh_theta_shift_end]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "IsAppellHumbert.thetaSpace_le_of_thetaShift_mem"
  module: "Lib.Shimura.ComplexTheta.ThetaDimension"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/ComplexTheta/ThetaDimension.lean"
  lines: "204-207"
  statement_hash: "576ac7a04c54"
  proof_hash: "5c6a2c7d8d39"
---

## Statement

Let $`V`$ be a finite-dimensional complex normed vector space and $`L\subseteq V`$ a full-rank lattice, meaning a discrete $`\mathbb Z`$-submodule whose real span is $`V`$. Let $`B\colon V\to V\to\mathbb C`$ be continuous and real-linear in its first argument as a map into the space of continuous complex-linear functionals on $`V`$. Let $`E_B`$ be its [Riemann form](../definitions/grh_riemann_form.md):

```math
E_B(u,v)=\frac{\mathrm{Im}(B(u,v)-B(v,u))}{2\pi}.
```

Let $`\chi\colon V\to\mathbb C`$. Assume that $`\mathrm{Re} B`$ is symmetric on $`V`$, that $`|\chi(l)|=1`$ for every $`l\in L`$, and that for every $`l,m\in L`$,

```math
\chi(l+m)=\chi(l)\chi(m)\exp\bigl(\pi i E_B(m,l)\bigr).
```

Assume also that $`E_B(u,iu)>0`$ for every nonzero $`u\in V`$. Let $`\Theta_L(B,\chi)`$ be the [theta space](../definitions/grh_theta_space.md), the complex subspace of all functions $`g\colon V\to\mathbb C`$ that are complex differentiable everywhere and satisfy, for every $`l\in L`$ and $`z\in V`$,

```math
g(z+l)=\chi(l)\exp\bigl(B(l,z)+B(l,l)/2\bigr)g(z).
```

Let $`L^\perp=\{a\in V:E_B(a,l)\in\mathbb Z\text{ for every }l\in L\}`$ be the [dual lattice](../definitions/grh_real_complex_form_dual_lattice.md) and, for $`a\in V`$, let $`\mathrm{sh}^B_a`$ be the [twisted translation](../definitions/grh_theta_shift.md) on functions:

```math
(\mathrm{sh}^B_a g)(z)=\exp\bigl(-B(a,z)-B(a,a)/2\bigr)g(z+a).
```

If $`f\in\Theta_L(B,\chi)`$ and $`f\ne 0`$, then for every complex linear subspace $`S\subseteq\mathbb C^V`$, the condition $`\mathrm{sh}^B_a f\in S`$ for all $`a\in L^\perp`$ implies $`\Theta_L(B,\chi)\subseteq S`$.

## Proof

This is the cited [irreducibility of the theta group representation](../library/birkenhake_complex_abelian_varieties/assets/lib_theta_group_irreducible.md), used through its form in the present normalization, [the spanning of the endomorphisms by twisted translations](grh_finrank_sq_eq_rel_index.md); that result has the same hypotheses on $`(V,L,B,\chi)`$, and its proof explains the passage from the classical factor of automorphy to $`(B,\chi)`$ and from the theta group to the operators $`\mathrm{sh}^B_a`$, $`a\in L^\perp`$.

The space $`\Theta_L(B,\chi)`$ is finite-dimensional, so there is a linear functional $`\lambda`$ on it with $`\lambda(f)=1`$. Let $`g\in\Theta_L(B,\chi)`$. The endomorphism $`A_g(u)=\lambda(u)\,g`$ of $`\Theta_L(B,\chi)`$ is, by that result, a finite linear combination $`\sum_ac_a\mathrm{sh}^B_a`$ of [twisted translations](../definitions/grh_theta_shift_end.md) with $`a\in L^\perp`$, which are the restrictions of the operators $`\mathrm{sh}^B_a`$ on functions. Applying it to $`f`$,

```math
g=A_g(f)=\sum_ac_a\mathrm{sh}^B_af\in S,
```

since each $`\mathrm{sh}^B_af`$ lies in $`S`$ and $`S`$ is a linear subspace. Hence $`\Theta_L(B,\chi)\subseteq S`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/ComplexTheta/ThetaDimension.lean#L204-L207)

```lean
/-- Irreducibility: for Appell–Humbert data with positive Riemann form, a complex space of
functions that contains all twisted translates, by the dual lattice, of one non-zero theta
function contains every theta function.

Known result: Frobenius' dimension formula and irreducibility of the theta group. -/
lemma IsAppellHumbert.thetaSpace_le_of_thetaShift_mem (hf : f ∈ B.thetaSpace χ) (h : f ≠ 0) S (H :
  ∀ a ∈ B.dualLattice, B.thetaShift a f ∈ S) : B.thetaSpace χ ≤ S := (Projective.exists_dual_eq_one
  ℂ h).elim fun ℓ E g m ↦ by simpa [E] using! mem_span.1 (eq_top_iff'.1 finrank_sq_eq_relIndex.1
  ((ℓ.domRestrict _).smulRight ⟨g, m⟩)) ((S.submoduleOf _).comap (.applyₗ ⟨f, hf⟩)) (by aesop)
```
