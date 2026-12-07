---
type: definition
title: "Isometric transport of triangle forms by successive passage to opposite Hermitian spaces"
status: draft
depends_on: [grh_tri_form, grh_form_neg_equiv, grh_grid_space, grh_grid_index, grh_space_neg, grh_norm_neg_one_idele, grh_grid_param, grh_row_parameter, grh_ds_kernel, grh_formal_degree, grh_ds_coeff, grh_g_neg]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.triNegEquiv"
  module: "New.Exchange.TriangleArrows"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/TriangleArrows.lean"
  lines: "63-64"
  statement_hash: "d39b33f7adf8"
  proof_hash: "478c5529e869"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter package, let $`D`$ be admissible data for $`P`$ with CM field $`E`$, and fix $`z\in\{\mathrm{false},\mathrm{true}\}`$. For each $`q\in\mathbb N`$, let $`S_q=V^{(q)}_z(0,0)`$ be the framed [Hermitian space](grh_grid_space.md) over $`E`$ at grid node $`(0,0)`$ with offset $`q`$. In the triangle this is position $`(q,0)`$. Its finite [index set](grh_grid_index.md) $`N=I_z(0,0)`$ is independent of $`q`$. If $`s_q`$ is its sign vector, then $`S_{q+1}=S_q^-`$, the [negation](grh_space_neg.md) of $`S_q`$, and $`s_{q+1}=-s_q`$. The opposite-space operation negates the Hermitian matrix and multiplies the adelic frame by the scalar idele $`\varepsilon_{\mathbb A}`$, the [chosen idele of norm](grh_norm_neg_one_idele.md) $`-1`$.

At each infinite place $`w`$ of $`E`$, put $`\ell_{q,w}=l^{q}_{z,0,0}(w)`$, the [doubled Harish–Chandra parameter](grh_grid_param.md), and $`\lambda_{q,w}=\ell_{q,w}/2`$. Let $`\delta=0`$ for false and $`\delta=1`$ for true, and let $`r`$ be the row rank of $`D`$. Under the base indexing $`a\in\mathrm{Fin}(r+\delta)`$, its value is $`2l^{\mathrm{row}}_w(a)+\delta`$, where $`l^{\mathrm{row}}_w`$ is the [row parameter](grh_row_parameter.md). Thus the integer parameter is unchanged at each step. Let $`\mathcal F_q=\mathcal F^{\triangle}_{z,q,0}`$ be the complex vector space of [forms at the triangle position](grh_tri_form.md) $`(q,0)`$: the bounded functions on $`G(E,s_q)`$ that are automorphic for $`S_q`$, equipped with the Petersson norm. The type condition is $`R_\infty(e_q)F=F`$ (right convolution) whenever $`e_q`$ is integrable, where the archimedean kernel is
```math
e_q(x)=\prod_{w\mid\infty}e_{\lambda_{q,w}}(x_w)=\prod_{w\mid\infty}\deg_{\lambda_{q,w}}\,\overline{\psi_{\lambda_{q,w}}(x_w)},
```
with the [discrete-series kernel](grh_ds_kernel.md) $`e_\lambda`$, the [formal degree](grh_formal_degree.md) $`\deg_\lambda`$ and the [normalized coefficient](grh_ds_coeff.md) $`\psi_\lambda`$.

For every $`i\in\mathbb N`$, we write $`y\mapsto y^{(i)}`$ for the complex-linear isometric isomorphism $`\mathcal F_0\to\mathcal F_i`$ defined below. Let $`\gamma_q\colon G(E,s_q)\to G(E,s_{q+1})`$, $`g\mapsto g^-`$, be the [group identification under reversal of all signs](grh_g_neg.md), which acts as the identity on the underlying matrices. The one-step isomorphism $`F\mapsto F^-`$ for $`(S_q,\ell_q)`$, the [isometric equivalence of forms on a space and its opposite](grh_form_neg_equiv.md), sends $`F\in\mathcal F_q`$ to $`F^-=F\circ\gamma_q^{-1}\in\mathcal F_{q+1}`$. The defining recursion is
```math
y^{(0)}=y,\qquad y^{(q+1)}=\bigl(y^{(q)}\bigr)^{-}\quad(q\in\mathbb N).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/TriangleArrows.lean#L63-L64)

```lean
/-- For each i, the linear isometric isomorphism from forms at (0,0) to forms at (i,0), composed
of i passages to the opposite hermitian space. -/
def triNegEquiv : ∀ i, D.TriForm z 0 0 ≃ₗᵢ[ℂ] D.TriForm z i 0 := Nat.rec (.refl ..) fun _ ↦
  (·.trans (formNegEquiv ..))
```
