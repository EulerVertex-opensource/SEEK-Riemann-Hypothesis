---
type: lemma
title: "Adjoint identity for the Hecke polynomial at a split place"
status: draft
source:
  kind: note
depends_on: [grh_hecke_split_adjoint]
uses_definitions: [grh_hecke_poly_op, grh_hecke_split]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "heckePolyOp_adjoint"
  module: "Lib.Weil.Unramified.SphericalHecke"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/SphericalHecke.lean"
  lines: "232-235"
  statement_hash: "1d00d2d602dc"
  proof_hash: "a96a1ae9043f"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, and let $`W`$ and $`W'`$ be complex vector spaces. Write $`G_f(E,n)`$ for the finite adelic unitary group of the identity form on matrices indexed by $`n`$. Fix a complex-linear representation $`\pi`$ of $`G_f(E,n)`$ on $`W`$, a finite place $`w`$ of $`E`$, a vector $`y\in W`$, a complex-linear representation $`\pi'`$ of $`G_f(E,n)`$ on $`W'`$, and a unital ring endomorphism $`\sigma\colon\mathbb C\to\mathbb C`$. Assume $`w`$ is split, meaning that its conjugate $`\bar w`$ differs from $`w`$.

Let $`Z`$ be a complex vector space, let $`z\in W'`$, and let $`B\colon W\times W'\to Z`$ be additive and $`\sigma`$-semilinear in its first argument and complex-linear in its second. Assume that $`y`$ and $`z`$ are spherical at $`w`$ in their respective representations, $`y\in W^{K_w}`$ and $`z\in W'^{K_w}`$, meaning that they are fixed by the subgroup $`K_w`$ of $`G_f(E,n)`$. This is the subgroup of $`K_0`$ (the [integral subgroup](../definitions/grh_kf.md) of $`G_f(E,n)`$) whose components away from $`w`$ and $`\bar w`$ are the identity. Assume that $`B(\pi(g)x,\pi'(g)x')=B(x,x')`$ for every $`g\in G_f(E,n)`$, $`x\in W`$, and $`x'\in W'`$.

For a split finite place $`v`$ and a representation $`\rho`$, write $`\mathcal H_{\rho,v}(X)`$ for the [Hecke polynomial operator](../definitions/grh_hecke_poly_op.md)

```math
\mathcal H_{\rho,v}(X)=\sum_{i=0}^{|n|}(-X)^i q_v^{\binom{i}{2}}T_{v,i}^{\rho},
```

where $`q_v`$ is the residue-field cardinality viewed in $`\mathbb C`$ and $`T_{v,i}^{\rho}`$ is the [Hecke operator at the split place](../definitions/grh_hecke_split.md) $`v`$ with index $`i`$. Then for every $`X\in\mathbb C`$,

```math
B\bigl(\mathcal H_{\pi,w}(X)y,z\bigr)=B\bigl(y,\mathcal H_{\pi',\bar w}(\sigma(X))z\bigr).
```

## Proof

The vector $`\mathcal H_{\pi,w}(X)y`$ is the sum of $`c_iT_{w,i}^{\pi}y`$ with $`c_i=(-X)^iq_w^{\binom i2}`$. By semilinearity, $`B`$ turns $`c_i`$ into $`\sigma(c_i)=(-\sigma(X))^iq_{\bar w}^{\binom i2}`$, using $`q_{\bar w}=q_w`$, and the adjointness of Hecke operators at conjugate split places on spherical vectors moves each $`T_{w,i}^{\pi}`$ to $`T_{\bar w,i}^{\pi'}`$ in the second argument.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/SphericalHecke.lean#L232-L235)

```lean
/-- Let w be split and B a G_f-invariant pairing of π and π', σ-semilinear in the first
variable. On vectors spherical at w, the adjoint of the Hecke polynomial H_w(X) is
H_{w̄}(σX): B(H_w(X)y, z) = B(y, H_{w̄}(σX)z). -/
lemma heckePolyOp_adjoint (hw : w.IsSplit) {Z} [AddCommGroup Z] [Module ℂ Z] {z} (B :
  W →ₛₗ[σ] W' →ₗ[ℂ] Z) (hy : y ∈ sphericalAt π w) (hz : z ∈ sphericalAt π' w) (hB : ∀ g x y,
  B (π g x) (π' g y) = B x y) X : B (heckePolyOp π hw X y) z =
  B y (heckePolyOp π' hw.star (σ X) z) := by simp [← heckeSplit_adjoint (π := π), *]
```
