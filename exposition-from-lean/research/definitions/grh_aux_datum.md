---
type: definition
title: "Auxiliary finite datum on the Hermitian space of homomorphisms"
status: draft
depends_on: [grh_vacuum_datum, grh_std_space_2, grh_res_det_datum, grh_level_residue_at, grh_weil_data, grh_aux_pair_2, grh_is_conj_apart, grh_has_weight, grh_vac_elem, grh_fin_heis_op, grh_modulus_lift_fn, grh_vec_to_mat, grh_name, grh_schrodinger_comb, grh_heisenberg_comb, grh_proj_on, grh_fin_vec_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.auxDatum"
  module: "New.Rows.StackedDeterminants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/StackedDeterminants.lean"
  lines: "146-147"
  statement_hash: "1190285d0b56"
  proof_hash: "ecdff3386bb0"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`r`$ and $`n`$ be finite index sets and let $`O`$ be an [auxiliary pair](grh_aux_pair_2.md) for $`(E,r,n)`$. Its level-place data consist of finite chosen and twist index sets $`I_{\mathrm{ch}}`$ and $`I_{\mathrm{tw}}`$, chosen places $`w^{\mathrm{ch}}\colon I_{\mathrm{ch}}\to\Sigma_f`$ and twist places $`w^{\mathrm{tw}}\colon I_{\mathrm{tw}}\to\Sigma_f`$, where $`\Sigma_f`$ is the set of finite places of $`E`$, and the condition that the combined family is [conjugate-apart](grh_is_conj_apart.md): it is injective and no place in it is the conjugate of another. Here finite places are the nonzero prime ideals of $`\mathcal O_E`$. The other fields of $`O`$ are a sign vector $`\varepsilon_O\colon r\to\mathbb Z^\times`$, a Hermitian space $`W`$ with those signs and an adelic frame, an injection $`u_O\colon r\hookrightarrow n`$, a numbering $`\mathrm{ord}\colon r\to\mathbb N`$, and two column-count functions on pairs of an infinite place and a natural-number height, with values in $`\mathbb N`$. The pair also carries a continuous circle-valued character $`\mu`$ of the norm-one adeles, trivial on rational points, an integer weight at each infinite place, and a multiplicative residue character $`\psi_w\colon k_w\to\mathbb C`$ at each finite place $`w`$. It is required that $`\mu`$ [has these weights and tame residue characters](grh_has_weight.md), that $`\psi_w=1`$ at places outside the two families, and that $`|r|<|n|`$. Here $`k_w`$ is the residue field of the local integers at $`w`$, and a multiplicative residue character takes the value $`0`$ at $`0`$.

Let $`I_n`$ be the [standard definite Hermitian space](grh_std_space_2.md), with identity Gram matrix and identity adelic frame. Set $`V=\mathrm{Hom}(W,I_n)`$ with index set $`n\times r`$. Its Gram matrix is $`1_n\otimes(J_W^{-1})^{\mathsf T}`$, its adelic frame is $`1_n\otimes(x_W^{-1})^{\mathsf T}`$, and its sign at $`(a,b)`$ is $`\varepsilon_O(b)`$. Write $`\varphi^\circ_V`$ for the [vacuum element](grh_vac_elem.md) in the Weil model $`\mathcal S(V)`$. The finite part $`\mathcal W_f(V)`$ is the complex span of $`\varrho_f(y)\varphi^\circ_V`$ over all $`y\in (\mathbb A_{E,f})^{n\times r}`$, where $`\varrho_f`$ is the [finite Heisenberg operator](grh_fin_heis_op.md) of $`V`$.

Let $`M=\prod_{i\in I_{\mathrm{ch}}}w^{\mathrm{ch}}_i`$ and $`Q=\prod_{j\in I_{\mathrm{tw}}}w^{\mathrm{tw}}_j`$, as products of prime ideals, and take the modulus $`\mathfrak m=M^2Q`$. Let $`D`$ be its set of prime divisors and $`R=\mathcal O_E/\mathfrak m`$. For $`w`$ in either family and $`A\in\mathrm{Mat}_{n\times r}(R)`$, write $`A_w`$ for the entrywise image of $`A`$ under the [quotient-to-residue-field map](grh_level_residue_at.md) $`R\to k_w`$ induced by reduction at $`w`$. Over each $`k_w`$, let $`U_w`$ be the inclusion matrix whose column $`b\in r`$ is the standard basis vector indexed by $`u_O(b)`$. Define $`\Psi\colon\mathrm{Mat}_{n\times r}(R)\to\mathbb C`$ by

```math
\Psi(A)=
\begin{cases}
\displaystyle\prod_{j\in I_{\mathrm{tw}}}\psi_{w^{\mathrm{tw}}_j}\!\left(\det\bigl((A_{w^{\mathrm{tw}}_j})_{u_O(a),b}\bigr)_{a,b\in r}\right),
 & A_{w^{\mathrm{ch}}_i}=U_{w^{\mathrm{ch}}_i}\text{ for every }i\in I_{\mathrm{ch}},\\[4pt]
0, & \text{otherwise}.
\end{cases}
```

Thus $`\Psi`$ is the [residue determinant function](grh_res_det_datum.md) $`\Psi_O`$ applied to the family of reductions $`(A_{w_i})_i`$. The empty product and the determinant of the empty square matrix are both $`1`$. For a finite adelic vector $`x`$ indexed by $`n\times r`$, define $`F(x)=0`$ if some entry of $`x`$ fails to be integral at a place of $`D`$. Otherwise multiply each entry by the finite adelic idempotent that is $`1`$ on $`D`$ and $`0`$ elsewhere, apply the reduction map $`\mathrm{red}_{\mathfrak m}`$ to each resulting integral adele, arrange the residues as an $`n`$-by-$`r`$ matrix, and apply $`\Psi`$ to that matrix. Thus $`F=\mathrm{infl}_{\mathfrak m}(\Psi\circ\mathrm{vec}^{-1})`$ is the [inflation](grh_modulus_lift_fn.md) of $`\Psi\circ\mathrm{vec}^{-1}`$, where $`\mathrm{vec}^{-1}`$ [arranges a function on index pairs as a matrix](grh_vec_to_mat.md).

We write $`\Upsilon_O`$ for the auxiliary datum, the element of $`\mathcal W_f(V)`$ with underlying vector

```math
\mathcal N_D(F)\,\varphi^\circ_V.
```

Here $`\mathcal N_D`$ is the [naming map](grh_name.md). It applies the fixed linear generalized inverse of the [Schrödinger combination map](grh_schrodinger_comb.md) $`C^{\mathrm{Sch}}_D`$ to $`F`$, then applies the [Heisenberg combination map](grh_heisenberg_comb.md) $`C^{\mathrm{H}}_{V,D}`$ to the resulting finitely supported coefficients. The generalized inverse $`G`$ of the Schrödinger combination map $`L=C^{\mathrm{Sch}}_D`$ satisfies $`LGL=L`$. The Heisenberg combination forms the corresponding finite linear combination of operators, each given by the [finite-place averaging operator](grh_proj_on.md) $`P^D_V`$ followed by the Heisenberg action at the coefficient index restricted to $`D\cup\overline D`$ and inserted by the [finite-place vector embedding](grh_fin_vec_2.md) $`\lambda_f`$. Thus $`\Upsilon_O`$ is the [vacuum datum](grh_vacuum_datum.md) $`\Psi\otimes\varphi^\circ`$, and its membership in $`\mathcal W_f(V)`$ comes from the fact that [the naming operator preserves the finite part](../assets/grh_name_mem_finite_part.md).


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/StackedDeterminants.lean#L146-L147)

```lean
/-- The finite datum on Hom(W, I_n): the vector named from the vacuum by the function
`AuxPair.resDetDatum` of reductions at the places of M and Q. -/
def auxDatum := delta% vacuumDatum O.W (stdSpace ..) (O.levelModulus 2)
  (O.resDetDatum fun i ↦ ·.map (levelResidueAt i))
```
