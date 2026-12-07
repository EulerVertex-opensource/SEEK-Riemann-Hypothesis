---
type: definition
title: "Subspace of forms with prescribed Hecke eigenvalues at a finite place"
status: draft
depends_on: [grh_hecke_split, lib_unitary_group_hermitian_adelic, lib_spherical_hecke_operators_gln, grh_weyl_index, grh_emb_fin, grh_weight_rep, grh_hecke_gl]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "eigenformsAt"
  module: "Lib.Adelic.CuspForms.BaseLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/BaseLevel.lean"
  lines: "48-49"
  statement_hash: "d29db9caaf06"
  proof_hash: "f8140cb7dd77"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and let $`n`$ be a finite index set. Let $`V=(J,x)`$ be a definite Hermitian space with a point. Its data satisfy $`J\in\mathrm{Mat}_{n\times n}(E)`$ and $`x\in\mathrm{GL}_n(\mathbb A_E)`$, with $`x^*J_{\mathbb A_E}x=I_n`$ at every place, where $`J_{\mathbb A_E}`$ is the adelic image of $`J`$. Let $`\kappa=(a,e)`$ be a weight, where $`a(u,j)\in\mathbb N`$ gives the column multiplicity at each infinite place $`u`$ and height index $`j\in\mathbb N`$, and $`e(u)\in\mathbb Z`$ gives the determinant exponent. Fix a finite place $`w`$ of $`E`$ and a function $`t:\mathbb N\to\mathbb C`$.

Write $`M=\mathcal A_\kappa(V)`$. This is the complex space of functions from the finite adelic unitary group $`G_f=U(I_n)(\mathbb A_{E,f})`$ to the coordinate space $`\mathbb C^{I_{n,a}}`$, where $`I_{n,a}`$ is the [index set of families of standard fillings](grh_weyl_index.md), that have open right stabilizer and satisfy $`f((x^{-1}\gamma x)_fg)=\rho^V_{a,e}(\gamma)f(g)`$ for every $`\gamma\in U(J)(E)`$ and $`g\in G_f`$. Here $`(x^{-1}\gamma x)_f`$ is the [finite part](grh_emb_fin.md) of $`x^{-1}\gamma x`$, and $`\rho^V_{a,e}`$ is the [weight representation](grh_weight_rep.md) of $`V`$. Let $`\pi`$ be the right translation action on $`M`$, given by $`(\pi(k)f)(g)=f(gk)`$.

Let $`K_{0,w}`$ be the subgroup of the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) $`K_0`$ consisting of elements whose components away from $`w`$ and its complex conjugate $`\bar w`$ are the identity. If $`w\ne\bar w`$, let $`T_{w,j}=(\pi\circ\iota_w)(T_j)`$ be the Hecke operator on $`M`$ obtained by applying the [local Hecke operator](grh_hecke_gl.md) to the representation $`\pi\circ\iota_w`$ of $`\mathrm{GL}_n(E_w)`$, where $`\iota_w`$ is the split-place homomorphism. For every $`j\in\mathbb N`$, take $`T_j=\mathbf 1_{D_{w,j}}`$, where the [valuation locus](grh_hecke_split.md) $`D_{w,j}`$ consists of the $`g\in\mathrm{GL}_n(E_w)`$ for which $`g`$ and $`\varpi g^{-1}`$ have integral entries and $`\mathrm{ord}_w(\det g)=j`$. Here $`\varpi`$ is a uniformizer of the completion $`E_w`$, $`\mathrm{ord}_w(\varpi)=1`$, and $`K_w=\mathrm{GL}_n(\mathcal O_w)`$ for its ring of integers $`\mathcal O_w`$. If $`|n|>0`$ and $`j\le |n|`$, this locus is the [basic double coset](../library/bump_automorphic_forms_representations/definitions/lib_spherical_hecke_operators_gln.md) $`K_w\varpi^{(j)}K_w`$, where $`\varpi^{(j)}`$ is diagonal with $`j`$ entries equal to $`\varpi`$ and the rest equal to $`1`$. If $`|n|=j=0`$, the unique empty matrix is the identity and has determinant $`1`$, so $`D_{w,0}=K_w=\{I\}`$. For $`j>|n|`$, the locus is empty and hence $`T_{w,j}=0`$, since membership would give a $`j`$-dimensional kernel for the reduction of $`g`$ on a space of dimension $`|n|`$.

We write $`\mathcal A_\kappa(V)_{w,t}`$ for the complex subspace of $`M`$ defined by

```math
\mathcal A_\kappa(V)_{w,t}=
\begin{cases}
\{f\in M : \pi(k)f=f\ \text{for every }k\in K_{0,w},\ \text{and }T_{w,j}f=t(j)f\ \text{for every }j\in\mathbb N\}, & w\ne\bar w,\\
M, & w=\bar w.
\end{cases}
```

The Hecke equations range over all natural numbers, and the zero form is included.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/BaseLevel.lean#L48-L49)

```lean
/-- The forms that, if w is split, are spherical at w with T_{w,j} f = t_j f for all j; all
forms if w is not split. -/
def eigenformsAt w (t : ℕ → ℂ) := ⨅ hw, sphericalAt (V.formTranslation κ) w ⊓ ⨅ j,
  (heckeSplit (V.formTranslation κ) (w := w) hw j).eqLocus (t j • .id)
```
