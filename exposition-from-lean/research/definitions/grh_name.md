---
type: definition
title: "The naming map from finite adelic functions to operators on the Weil model"
status: draft
depends_on: [grh_heisenberg_comb, grh_schrodinger_comb, grh_weil_data, grh_proj_on, grh_fin_heis_op, grh_fin_vec_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.name"
  module: "Lib.Weil.MixedModel.Names"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/Names.lean"
  lines: "24-24"
  statement_hash: "f42b3ca29b66"
  proof_hash: "62140d1713e1"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a fixed [Weil datum](grh_weil_data.md) $`\mathcal W_E`$ on $`E`$. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times`$, and let $`V`$ be a Hermitian space with a chosen adelic point for $`(E,n,s)`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`a`$ such that $`a^*Ja`$, with $`J`$ embedded in the adeles, is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Write $`\mathcal S(V)`$ for the Banach Weil model attached to $`V`$.

For any set $`S`$ of finite places of $`E`$, put $`X=(\mathbb A_{E,f})^n`$ and let $`\mathbb C^{(X)}`$ be the space of finitely supported complex coefficient functions on $`X`$. Let $`e_T`$ denote the finite adele with component $`1`$ on $`T`$ and $`0`$ elsewhere, acting coordinatewise on $`X`$. Let $`\Lambda_S\subseteq X`$ consist of the vectors integral at every place in $`S`$. The [Schrödinger combination map](grh_schrodinger_comb.md) $`C^{\mathrm{Sch}}_S:\mathbb C^{(X)}\to\mathbb C^X`$ is given by

```math
(C^{\mathrm{Sch}}_Sc)(x)=\sum_{y\in\mathrm{supp}(c)}c(y)\,\chi\!\left(\tfrac12\,\overline y\cdot\bigl(e_S(x+(x+y))\bigr)\right)\mathbf 1_{\Lambda_S}(x+y),
```

where the dot denotes the coordinate dot product and $`\chi(z)=\psi_f(j\alpha\overline\alpha z)`$ uses $`j`$ and the finite idele $`\alpha`$ from the Weil datum. Fix the complex-linear generalized inverse $`G_S:\mathbb C^X\to\mathbb C^{(X)}`$ given by the existence of a linear generalized inverse, so that $`C^{\mathrm{Sch}}_S(G_S(C^{\mathrm{Sch}}_Sc))=C^{\mathrm{Sch}}_Sc`$ for every $`c\in\mathbb C^{(X)}`$. In particular, $`C^{\mathrm{Sch}}_S(G_S\Psi)=\Psi`$ for every $`\Psi`$ in the image of $`C^{\mathrm{Sch}}_S`$.

Let $`P_V^S`$ be the [finite-place averaging operator](grh_proj_on.md), the strong integral of $`y\mapsto\varrho_f(e_{S\cup\overline S}y)`$ against the lattice measure restricted to $`\widehat{\mathcal O}_E^{\,n}`$, where $`\varrho_f`$ is the [finite Heisenberg operator](grh_fin_heis_op.md). For $`u\in X`$, let $`\lambda_f(u)`$, the [finite-place vector embedding](grh_fin_vec_2.md), have zero archimedean part and finite part $`\alpha u`$, and write $`\varrho_V`$ for the Heisenberg action on $`\mathcal S(V)`$.

We write $`\mathcal N_S:\mathbb C^X\to\mathcal L_{\mathbb C}(\mathcal S(V),\mathcal S(V))`$ for the naming map; it is complex-linear, with values in the continuous complex-linear endomorphisms. For every complex-valued function $`\Psi`$ on $`X`$, set $`c=G_S\Psi`$ and define

```math
\mathcal N_S(\Psi)=\sum_{y\in\mathrm{supp}(c)}c(y)\,\bigl(\varrho_V(\lambda_f(e_{S\cup\overline S}y))\circ P_V^S\bigr).
```

That is, $`\mathcal N_S(\Psi)=C^{\mathrm{H}}_{V,S}(G_S\Psi)`$ for the [Heisenberg combination map](grh_heisenberg_comb.md) $`C^{\mathrm{H}}_{V,S}`$. The same fixed $`G_S`$ supplies the coefficients for functions outside the image of $`C^{\mathrm{Sch}}_S`$ as well.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/Names.lean#L24-L24)

```lean
/-- The linear map Ψ ↦ Ψ⊗ from functions on finite adelic vectors to operators on 𝒮(V):
`Space.heisenbergComb` of chosen coefficients c, with `schrodingerComb` c = Ψ when such exist. -/
def name S := V.heisenbergComb S ∘ₗ (exists_generalized_inverse (schrodingerComb S)).choose
```
