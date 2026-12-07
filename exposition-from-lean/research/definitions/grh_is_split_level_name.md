---
type: definition
title: "The split-level naming map on the finite part of the Weil model"
status: draft
depends_on: [grh_is_split_level, grh_vec_to_mat, grh_space_finite_part, grh_space_hom, grh_std_space_2, grh_weil_data, grh_fin_heis_op, grh_name, grh_schrodinger_comb, grh_fin_vec_2, grh_proj_on, grh_heisenberg_comb]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.name"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "414-416"
  statement_hash: "7e4ce13629c4"
  proof_hash: "82f004465a79"
uses_definitions: [grh_eval_places]
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place and with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n'`$ be finite index sets, $`S`$ a finite set of finite places of $`E`$, and $`N\in\mathbb N`$. Assume that $`(S,N)`$ is a [split level](grh_is_split_level.md). Thus for every $`w\in S`$, its conjugate $`\bar w`$ lies outside $`S`$, its residue field has cardinality $`N`$, and $`v_w(N)=\exp(-1)`$ in the normalized multiplicative valuation on the completion $`E_w`$. For every finite place $`w`$, the image of $`N`$ in $`\mathcal O_E`$ lies in the prime ideal corresponding to $`w`$ if and only if $`w\in S`$ or $`\bar w\in S`$.

Write $`I_n`$ and $`I_{n'}`$ for the [definite standard Hermitian spaces](grh_std_space_2.md) with identity Gram matrices and identity adelic frames, and let $`V=\mathrm{Hom}(I_n,I_{n'})`$ be the [Hermitian Hom space](grh_space_hom.md) indexed by $`n'\times n`$. Its Gram matrix and adelic frame are both identities, and all its signs are positive. Write $`\mathcal W_f(V)`$ for the [finite part](grh_space_finite_part.md), the complex subspace of $`\mathcal S(V)`$ spanned by $`\varrho_f(y)\varphi^\circ_V`$ as $`y`$ ranges over $`(\mathbb A_{E,f})^{n'\times n}`$, where $`\mathbb A_{E,f}`$ is the finite adele ring of $`E`$, $`\varrho_f`$ is the [finite adelic Heisenberg operator](grh_fin_heis_op.md) and $`\varphi^\circ_V`$ is the vacuum vector.

We write $`\mathcal N_S`$ for the split-level naming map, the complex-linear map

```math
\mathcal N_S\colon
\left(\mathrm{Mat}_{n'\times n}\!\left(\prod_{w\in S} E_w\right)\to\mathbb C\right)
\longrightarrow \mathrm{End}_{\mathbb C}(\mathcal W_f(V)).
```

The domain consists of all functions, with pointwise complex vector space operations. Given such a function $`F`$, define its pullback to finite adelic vectors by

```math
\Psi_F(y)=F\!\left(\bigl((y_{ij,w})_{w\in S}\bigr)_{i\in n',\,j\in n}\right),
```

where $`y=(y_{ij})_{(i,j)\in n'\times n}`$ and $`y_{ij,w}`$ is the $`w`$-component of the finite adele $`y_{ij}`$. This forms the matrix with row index $`i`$ and column index $`j`$ and applies the evaluation $`a\mapsto a_S`$ entrywise. The endomorphism is defined by

```math
\mathcal N_S(F)(v)=\bigl(\mathcal N_{V,S}(\Psi_F)\bigr)(v),\qquad v\in\mathcal W_f(V),
```

where $`\mathcal N_{V,S}`$ is the [naming map of the space](grh_name.md) $`V`$ at the set of places $`S`$, and the result lies in $`\mathcal W_f(V)`$ because [the naming operator preserves the finite part](../assets/grh_name_mem_finite_part.md).

More explicitly, let $`C^{\mathrm{Sch}}_S`$ be the [Schrödinger combination map](grh_schrodinger_comb.md), the linear map sending a finitely supported coefficient family $`c`$ on finite adelic vectors to the sum of the Schrödinger translates of the indicator of vectors integral on $`S`$, weighted by $`c`$. The definition uses the fixed linear generalized inverse $`G_S`$ given by the existence of a linear generalized inverse, with $`C^{\mathrm{Sch}}_SG_SC^{\mathrm{Sch}}_S=C^{\mathrm{Sch}}_S`$. With $`y_+`$ the component of $`y`$ supported on $`S\cup\bar S`$, the underlying operator formula is

```math
\mathcal N_S(F)(v)=
\sum_{y\in\mathrm{supp}(G_S\Psi_F)}(G_S\Psi_F)(y)\,
\bigl(\varrho_V(\lambda_f(y_+))\circ P^S_V\bigr)(v).
```

Here the [finite-place vector embedding](grh_fin_vec_2.md) $`\lambda_f`$ inserts the finite vector scaled by the Weil-data idele $`\alpha`$ with zero infinite coordinates, $`\varrho_V`$ denotes the Heisenberg action, and $`P^S_V`$ is the [finite-place averaging operator](grh_proj_on.md) used in the [Heisenberg combination map](grh_heisenberg_comb.md) $`C^{\mathrm H}_{V,S}`$. If $`\Psi_F`$ lies in the image of $`C^{\mathrm{Sch}}_S`$, the selected coefficients satisfy $`C^{\mathrm{Sch}}_S(G_S\Psi_F)=\Psi_F`$. Outside that image the same fixed $`G_S`$ supplies the coefficients, with no preimage condition. The construction is complex-linear in $`F`$ and in $`v`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L414-L416)

```lean
/-- The linear map sending a function on n'×n matrices over ∏_{w∈P} E_w to the operator it names
(`Space.name`) on the finite part of Hom(I_n, I_{n'}). -/
def name [h : IsSplitLevel P N] := (by apply LinearMap.mk₂ ℂ fun F v ↦
  ⟨_, name_mem_finitePart P (F ∘ (vecToMat · |>.map (evalPlaces P))) v.2⟩ <;> simp [Pi.add_comp,
  Pi.smul_comp] : _ →ₗ[ℂ] finitePart (hom (stdSpace E n) (stdSpace E n')) →ₗ[ℂ] finitePart _)
```
