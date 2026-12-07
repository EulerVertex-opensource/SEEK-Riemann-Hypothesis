---
type: definition
title: "Stabilizer of a Bessel frame vector at a chosen place"
status: draft
depends_on: [grh_g_res, grh_id_or_inv_adjoint, grh_lat_middle, grh_lat_middle_gram, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.vectorFixer"
  module: "New.Filling.CrudeBoundDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/CrudeBoundDefs.lean"
  lines: "27-29"
  statement_hash: "2ebc8f4cb07d"
  proof_hash: "4c3be25943b7"
uses_definitions: [grh_incl_matrix]
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, let $`\mathfrak{s}=(\rho,\kappa,k_0)`$ be a shape with $`\rho\in\mathbb N`$, $`\kappa`$ finite and $`k_0\in\kappa`$, and let $`S`$ be filling data for $`E`$ and $`\mathfrak{s}`$, with prime $`N`$. Write $`\mathcal P_i`$ for the set of chosen places of $`S`$ over the $`i`$-th level prime, for $`i\in\{0,1\}`$. For a finite place $`u`$, let $`k_u`$ be the residue field of the completion $`E_u`$. The full Bessel basis index set is $`I=\{0,\ldots,\rho-1\}\sqcup((\kappa\sqcup\{z\})\sqcup\{0,\ldots,\rho-1\})`$. The [residue group](grh_g_res.md), with componentwise multiplication, is

```math
\mathsf G_S=\prod_{j\in\{0,1\}}\prod_{u\in \mathcal P_j}\mathrm{GL}_{I}(k_u),
```

where $`\mathrm{GL}_{I}(k_u)`$ consists of invertible matrices with rows and columns indexed by $`I`$.

Fix $`i\in\{0,1\}`$ and $`w\in \mathcal P_i`$. The input $`d=(\varepsilon,v)`$ consists of a Boolean $`\varepsilon`$ and a nonzero coordinate vector $`v\colon\{0,\ldots,\rho\}\to k_w`$. Let $`f\colon\{0,\ldots,\rho\}\to I`$ send each index $`a<\rho`$ to the corresponding index in the first summand and send the last index $`\rho`$ to $`z`$ in the middle summand. The frame inclusion matrix $`C_w=P_f`$ has column $`e_{f(a)}`$ at index $`a`$, where $`e_{f(a)}`$ is the corresponding standard basis vector of $`k_w^I`$. Thus the vector specified by $`v`$ is $`x=C_wv=\sum_{a=0}^{\rho}v(a)e_{f(a)}`$ in $`k_w^I`$.

Let $`T_w=T^{\mathrm{lat}}_{S,k_w}`$ be the [middle Gram matrix in the lattice basis](grh_lat_middle.md), namely the [lattice-basis middle Gram matrix](grh_lat_middle_gram.md) $`T^{\mathrm{lat}}_{\mathfrak s}(N)`$ with $`N`$ replaced by its image in $`k_w`$. The invertible full Gram matrix $`J_w=J_{T_w}`$, the [split Gram matrix](grh_split_gram.md) with middle block $`T_w`$, pairs the two outer blocks by identity matrices:

```math
J_w=\begin{pmatrix}0&0&I_\rho\\0&T_w&0\\I_\rho&0&0\end{pmatrix}.
```

For $`g\in\mathrm{GL}_{I}(k_w)`$, set

```math
A_{\varepsilon,w}(g)=\begin{cases}
g & \text{if }\varepsilon=\mathrm{false},\\
J_w^{-1}(g^{\mathsf T})^{-1}J_w & \text{if }\varepsilon=\mathrm{true}.
\end{cases}
```

This is the [identity or inverse-adjoint automorphism](grh_id_or_inv_adjoint.md) selected by $`\varepsilon`$. The true branch represents the action at the conjugate place $`\bar w`$ by the inverse adjoint in the chosen $`w`$-component. Both branches in the formula act on column vectors over $`k_w`$. We write $`\mathrm{Fixer}_S(w,d)`$ for the subgroup of $`\mathsf G_S`$ that is the inverse image of the stabilizer of $`x`$ under the group homomorphism $`s\mapsto A_{\varepsilon,w}(s_{i,w})`$. Explicitly,

```math
\mathrm{Fixer}_S(w,d)=\bigl\{s\in \mathsf G_S\mid A_{\varepsilon,w}(s_{i,w})C_wv=C_wv\bigr\}.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/CrudeBoundDefs.lean#L27-L29)

```lean
/-- At the chosen place w, the component s_w (its inverse adjoint if d.1 is true, that is,
modulo w̄) fixes the nonzero vector of the span of the frame with coordinates d.2. -/
def Filling.vectorFixer {i} (w : S.chosenPlaces i) (d : _ × {v : _ → ResField w.1 // v ≠ 0}) :=
  (MulAction.stabilizer _ (inclMatrix _ 𝔰.besselFrame *ᵥ d.2.1)).comap (.mk' (fun s : S.GRes ↦
  S.idOrInvAdjoint d.1 (s i w)) (by simp))
```
