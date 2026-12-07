---
type: lemma
title: "Common Hecke scalars for a prescribed spherical eigensystem at a split place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_spherical_with, grh_hecke_split]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_heckeSplit_eq_smul"
  module: "Lib.Weil.Unramified.SphericalHecke"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/SphericalHecke.lean"
  lines: "255-258"
  statement_hash: "0d2a2c335658"
  proof_hash: "f4329199d479"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, and let $`W`$ be a complex vector space with a representation $`\pi`$ of the finite adelic unitary group $`G_f(E,n)=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=1\}`$. Let $`w`$ be a finite place of $`E`$ with $`\bar w\ne w`$. Write $`T_{w,i}`$ for the [Hecke operator at the split place](../definitions/grh_hecke_split.md) $`w`$ attached to $`\pi`$, for each $`i\in\mathbb N`$. Let $`K_w`$ denote the integral subgroup supported at $`w`$ and $`\bar w`$, consisting of elements of the standard compact subgroup $`K_0`$ whose components away from $`w`$ and $`\bar w`$ are the identity. With $`q_w`$ the residue-field cardinality at $`w`$, put

```math
P_w(X)=\sum_{i=0}^{|n|}(-X)^i q_w^{\binom{i}{2}}T_{w,i}\qquad(X\in\mathbb C).
```

For every function $`p\colon\mathbb C\to\mathbb C`$, there exists a function $`t\colon\mathbb N\to\mathbb C`$ such that every $`y\in W`$ fixed by $`K_w`$ and satisfying $`P_w(X)y=p(X)y`$ for every $`X\in\mathbb C`$ also satisfies $`T_{w,i}y=t(i)y`$ for every $`i\in\mathbb N`$.

## Proof

The set $`N`$ of endomorphisms $`A`$ of $`W`$ for which some scalar $`c`$ satisfies $`Ay=cy`$ for every $`K_w`$-fixed $`y`$ with $`P_w(X)y=p(X)y`$ for all $`X`$ is a linear subspace containing every $`P_w(X)`$. Since $`P_w(X)`$ is a polynomial in $`X`$ of degree at most $`|n|`$ with coefficients $`(-1)^iq_w^{\binom i2}T_{w,i}`$, Lagrange interpolation at $`|n|+1`$ distinct points writes each $`T_{w,i}`$ with $`i\le|n|`$ as a linear combination of values $`P_w(X)`$, and $`T_{w,i}=0`$ for $`i>|n|`$ because the double coset of level $`i`$ is then empty. Hence every $`T_{w,i}`$ lies in $`N`$, and choosing its scalar gives $`t(i)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/SphericalHecke.lean#L255-L258)

```lean
/-- At a split place w, for every p there are scalars t_i such that each vector y with Hecke
eigensystem p at w satisfies T_{w,i} y = t_i y for all i. -/
lemma exists_heckeSplit_eq_smul p : ∃ t : ℕ → ℂ, ∀ y, IsSphericalWith π hw p y → ∀ i,
  heckeSplit π hw i y = t i • y := (skolem.1 (heckeSplit_mem_of_heckePolyOp ((LinearMap.id.smulRight
  (@Subtype.val _ (IsSphericalWith π hw p))).range.comap (.pi (.applyₗ ·.1))) fun T ↦
  ⟨_, funext (·.2.2 T |>.symm)⟩)).imp (by simp_all [funext_iff, -IsSphericalWith])
```
