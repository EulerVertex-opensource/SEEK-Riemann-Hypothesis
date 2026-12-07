---
type: definition
title: "Vacuum datum for the block inclusion from $Y_j$ to $Y_{j+1}$"
status: draft
depends_on: [grh_vacuum_datum, grh_space_y, grh_data_u1d52a, grh_incl_y, grh_data_tame_char, grh_data_t, grh_name, grh_schrodinger_comb, grh_heisenberg_comb, grh_fin_heis_op]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.upsilonY"
  module: "New.Seesaw.GradingsOfY"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GradingsOfY.lean"
  lines: "37-38"
  statement_hash: "ff5085edeb2e"
  proof_hash: "6f33ba325fd0"
uses_definitions: [grh_incl_matrix, grh_parameters_k, grh_cm_type_2, grh_theta_kernel_y]
---

## Statement

Let $`P`$ be a parameter record, $`D`$ admissible data for $`P`$, $`\vartheta`$ a [tame character](grh_data_tame_char.md) of $`D`$ with finite place set $`Q`$, and $`j\in\mathbb N`$. Let $`K\subset\mathbb C`$ be the [imaginary quadratic field](grh_parameters_k.md) of $`P`$, and let $`E=E(P,s)`$ be the CM field of $`D`$, where $`s`$ is the exponent of $`D`$. Use the [CM type](grh_cm_type_2.md) that selects at each infinite place of $`E`$ the embedding inducing that place and [restricting to the given inclusion](../assets/grh_phi_algebra_map.md) of $`K`$ in $`\mathbb C`$. Use the [Weil datum attached](../assets/grh_gap_inst_weil_data_e.md) to $`E(P,s)`$ for the vacuum, the naming operator, and the finite part throughout, as in the [theta kernel for the pair](grh_theta_kernel_y.md) $`Y_j,Y_{j+1}`$. Let $`I_k`$ be the basis index set of the [framed Hermitian space](grh_space_y.md) $`Y_k`$. The recursion $`I_{j+1}=I_j\sqcup\{0,\ldots,t-1\}`$, with $`t=5r`$ the [auxiliary rank](grh_data_t.md), gives the [first-summand inclusion](grh_incl_y.md) $`\iota_j:I_j\hookrightarrow I_{j+1}`$. Put $`V=\mathrm{Hom}(Y_j,Y_{j+1})`$, with index set $`I_{j+1}\times I_j`$, Gram matrix $`J_{Y_{j+1}}\otimes(J_{Y_j}^{-1})^{\mathsf T}`$, adelic frame $`x_{Y_{j+1}}\otimes(x_{Y_j}^{-1})^{\mathsf T}`$, and signs given by the products of the two spaces’ signs.

Let $`\mathfrak m=\mathfrak m_{\vartheta,1}`$ be the [level modulus](grh_data_u1d52a.md), whose ideal is the product of the chosen prime ideals above $`g_0`$ and $`g_1`$ and the prime ideals in $`Q`$. Let $`R_{\mathfrak m}=\mathcal O_E/\mathfrak m`$ and $`S=\{w\text{ finite}:\mathfrak m\subseteq w\}`$. Let $`B=P_{\iota_j}\in\mathrm{Mat}_{I_{j+1}\times I_j}(R_{\mathfrak m})`$ be the matrix of $`\iota_j`$, so $`B_{a,b}=1`$ if $`a=\iota_j(b)`$ and $`B_{a,b}=0`$ otherwise. Thus $`B`$ is the block column with identity above zero. Define $`\Psi`$ on matrices of this size over $`R_{\mathfrak m}`$ by $`\Psi(B)=1`$ and $`\Psi(A)=0`$ for every $`A\ne B`$.

For a finite adelic vector $`z`$ indexed by $`I_{j+1}\times I_j`$, define $`\widetilde\Psi(z)=0`$ if any coordinate fails to be integral at a place in $`S`$. Otherwise multiply each coordinate by the adelic idempotent that is $`1`$ on $`S`$ and $`0`$ elsewhere, apply the chosen reduction map $`\mathrm{red}_{\mathfrak m}`$ from integral finite adeles to $`R_{\mathfrak m}`$ coordinatewise, and apply $`\Psi`$ to the resulting matrix.

We write $`\Upsilon^Y_{\vartheta,j}`$ for the element of $`\mathcal W_f(V)`$ whose underlying vector is

```math
\mathcal N_S(\widetilde\Psi)(\varphi^\circ_V).
```

This is the [vacuum datum](grh_vacuum_datum.md) of $`\Psi`$. Here $`\varphi^\circ_V`$ is the vacuum in the Weil model $`\mathcal S(V)`$, given by the Gaussian times the twisted lattice indicator. The operator $`\mathcal N_S(F)`$ is the [naming map](grh_name.md): it applies the chosen linear generalized inverse of the [Schrödinger combination map](grh_schrodinger_comb.md) $`C^{\mathrm{Sch}}_S`$ to $`F`$ and sends the resulting finitely supported coefficients through the [Heisenberg combination map](grh_heisenberg_comb.md) $`C^{\mathrm H}_{V,S}`$. The finite part $`\mathcal W_f(V)`$ is the complex span of $`\varrho_f(z)\varphi^\circ_V`$ over all finite adelic vectors $`z`$ on the index set of $`V`$, where $`\varrho_f`$ is the [finite Heisenberg operator](grh_fin_heis_op.md). Taking $`z=0`$ gives the vacuum itself among these generators, so [the vacuum lies in the finite part](../assets/grh_vac_elem_mem_finite_part.md). Hence $`\Upsilon^Y_{\vartheta,j}`$ belongs to $`\mathcal W_f(V)`$ because [the naming operator preserves the finite part](../assets/grh_name_mem_finite_part.md).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GradingsOfY.lean#L37-L38)

```lean
/-- The finite datum on Hom(Y_j, Y_{j+1}) named, on the vacuum, by the indicator of the block
inclusion (1;0) modulo the product of the chosen places and those of Q. -/
def Data.upsilonY := delta% vacuumDatum (D.spaceY j) (D.spaceY _) (D.𝔪 ϑ 1)
  (Pi.single (inclMatrix _ (D.inclY j)) 1)
```
