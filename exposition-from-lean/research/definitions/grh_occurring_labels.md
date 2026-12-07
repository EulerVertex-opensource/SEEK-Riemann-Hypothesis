---
type: definition
title: "Primitive labels occurring in the common Hecke eigenspace at a chosen place"
status: draft
depends_on: [grh_is_primitive_label, grh_row_index, grh_principal_rep, grh_space_2, grh_chosen_place, grh_principal_forms, grh_type_kernel, grh_param_w, grh_hecke_operator, grh_label_char, grh_faithful_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.occurringLabels"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "152-153"
  statement_hash: "bf57c83a25fe"
  proof_hash: "1abe393a572c"
uses_definitions: [grh_eigen_part, grh_label_idem]
---

## Statement

Let $`P`$ be a parameter datum and $`D`$ admissible data for $`P`$. Write $`E`$ for its CM field, $`I=I_Y`$ for its [row index set](grh_row_index.md), and $`r=|I|`$. Choose a sign function $`s:I\to\mathbb Z^\times=\{\pm1\}`$ and a [Hermitian space with a chosen adelic point](grh_space_2.md) $`V`$ for $`(E,I,s)`$. Such a space consists of a matrix $`J`$ over $`E`$ indexed by $`I\times I`$ and a point $`a\in\mathrm{GL}_I(\mathbb A_E)`$ for which $`a^*Ja`$, with $`J`$ embedded diagonally in the adèles, equals $`\mathrm{diag}(s)`$ at every infinite place and the identity at every finite place. Fix an arbitrary function $`p:\Sigma_f(E)\times\mathbb N\to\mathbb C`$, where $`\Sigma_f(E)`$ is the set of finite places of $`E`$, the nonzero prime ideals of $`\mathcal O_E`$. Fix $`x=(i,w)`$ with $`i\in\{0,1\}`$ and $`w\in \mathcal P_i`$, the set of [chosen places above](grh_chosen_place.md) $`g_i`$, so the underlying prime ideal $`w`$ contains $`g_i`$ and $`\overline{\pi_G}`$ viewed in $`\mathcal O_E`$. Let $`k_x`$ be the residue field of the completion $`E_w`$ and put $`H_x=\mathrm{GL}_I(k_x)`$.

Let $`M=\mathcal F_D(V)`$ be the space of [forms fixed by the principal level](grh_principal_forms.md), of archimedean type $`e_{l_W,s}`$, the [product kernel](grh_type_kernel.md) of the [doubled row parameter](grh_param_w.md) $`l_W`$; the principal level is the kernel of reduction at the chosen places in the standard finite adelic compact subgroup. Write $`T_{u,j}`$ for the action on $`M`$ of the [Hecke operator](grh_hecke_operator.md) at $`(u,j)`$. This is the prescribed split Hecke operator when $`u\ne\bar u`$ and neither $`u`$ nor $`\bar u`$ is chosen, and is zero otherwise. The common eigenspace is the simultaneous Hecke eigenspace

```math
\mathcal F_D^{\mathrm{eig}}(V,p)=\{y\in M:\ T_{u,j}y=p(u,j)y\text{ for every }(u,j)\in\Sigma_f(E)\times\mathbb N\}.
```

Let $`\rho=\rho_{D,V}`$ be the [residue-group representation](grh_principal_rep.md) of $`\prod_{x'}H_{x'}`$ on $`M`$ through reduction at the chosen places. For $`h\in H_x`$, let $`\iota_x(h)`$ have coordinate $`h`$ at $`x`$ and identity in every other coordinate. Write $`\widetilde\rho_x:\mathbb C[H_x]\to\mathrm{End}_{\mathbb C}(M)`$ for the linear extension of $`h\mapsto\rho(\iota_x(h))`$.

For $`c\in k_x[X]`$, $`c`$ is a label of degree $`r`$ if $`c`$ is monic and squarefree, has degree $`r`$, and has nonzero constant coefficient. Let $`\Xi_c`$ be the class function on $`H_x`$ obtained by evaluating the [label character](grh_label_char.md) of $`c`$, for the character $`\omega_{k_x}`$, on the similarity class of each matrix. Here $`\omega_{k_x}`$ is the [chosen multiplicative character](grh_faithful_char.md): an injective multiplicative character of the algebraic closure of $`k_x`$ into $`\mathbb C`$ whenever one exists, with an arbitrary multiplicative character as the fallback. The idempotent $`e_c`$ is zero if $`c`$ is not a label of degree $`r`$. If it is, then

```math
e_c=\sum_{h\in H_x}\frac{\Xi_c(1)}{|H_x|}\,\overline{\Xi_c(h)}\,[h],
```

where $`[h]`$ is the group algebra basis element for $`h`$. We write $`\mathrm{Lab}_x(V,p)\subseteq k_x[X]`$ for the set of polynomials $`c`$ that are labels of degree $`r`$, are irreducible, have a root in the algebraic closure of $`k_x`$ of multiplicative order $`|k_x|^r-1`$ (that is, are [primitive labels](grh_is_primitive_label.md) of degree $`r`$), and satisfy

```math
\exists y\in \mathcal F_D^{\mathrm{eig}}(V,p)\quad \widetilde\rho_x(e_c)y\ne 0.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L152-L153)

```lean
/-- The primitive labels c of degree the rank of V whose idempotent e_c, acting at the place x
over g, does not kill the p-part of V. -/
def Data.occurringLabels p x := {c | IsPrimitiveLabel (Fintype.card D.RowIndex) c ∧ ∃ y ∈
  D.eigenPart V p, asAlgebraHom ((D.principalRep V).comp (.mulSingle _ x)) (labelIdem _ c) y ≠ 0}
```
