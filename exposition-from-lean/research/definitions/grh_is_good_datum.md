---
type: definition
title: "Good translation data for a twisted theta-lift chain"
status: draft
depends_on: [grh_data_twist, grh_admissible_translations, grh_data_n_2, grh_data_x_2, grh_data_lift_kernel, grh_translate_datum, grh_chain_comb, grh_chain2, grh_data_u3f1, grh_is_admissible_coeffs, grh_is_jointly_invariant, grh_pair_translates, grh_proj_on_fin_part, grh_pi_places, grh_int_vacuum, grh_column_level, grh_last_entry, grh_weyl_index, grh_residue_over_n]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.IsGoodDatum"
  module: "New.Columns.ChainValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ChainValuation.lean"
  lines: "275-279"
  statement_hash: "df2dded3a9f5"
  proof_hash: "839d766566e6"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record, $`D\in\mathrm{Data}(P)`$ an admissible datum, and $`\vartheta\in\mathrm{Twist}`$ a [twist](grh_data_twist.md) for $`D`$. Thus $`\vartheta`$ is a weight-zero automorphic character of $`U(1)`$ whose tame residue-field characters are nontrivial exactly on a finite set $`Q`$ of finite places of the CM field $`E`$ of $`D`$. The set $`Q`$ is disjoint from its conjugate, and $`L=\prod_{w\in Q}Nw`$ is coprime to $`g_0g_1N`$, where $`Nw`$ is the absolute norm of $`w`$, $`g_0,g_1`$ are the level primes of $`D`$, and $`N`$ is the [chosen level prime](grh_data_n_2.md). The empty product is $`1`$.

For each $`j\in\mathbb N`$, let $`X_j`$ be the basis index set at stage $`j`$ with its distinguished last index. Let $`\mathcal T=\prod_{j\in\mathbb N}\mathbb A_{E,f}^{X_{j+1}\times X_j}`$ be the set of tuples of finite adelic matrices, and let $`\Psi:\mathcal T\to\mathbb C`$ be finitely supported, with support $`F=\{t\in\mathcal T:\Psi(t)\ne0\}`$. Put $`q=LN`$, let $`x`$ be the [scale](grh_data_x_2.md) of $`D`$, the exponential of the stored logarithm $`\log x`$, let $`m`$ be the number of theta lifts, and put $`b=\varrho+1`$, where $`\varrho=\max(\lfloor m/2\rfloor-1,0)`$ is the [truncated half-count of lifts](grh_data_u3f1.md).

Write $`V_j`$ for the Hermitian Hom space from the standard definite space on $`X_j`$ to the one on $`X_{j+1}`$, and $`S_j`$ for its finite part, the complex span of the finite Heisenberg translates of the vacuum. Write $`H_j(z)`$ for the finite Heisenberg operator on $`S_j`$ with matrix parameter $`z`$. For $`t\in\mathcal T`$, let $`u_j(t)=H_j(t_j)\theta^{\mathrm{vac}}_{V_j}`$ be the [finite Heisenberg translate of the normalized vacuum](grh_translate_datum.md), where $`\theta^{\mathrm{vac}}_{V_j}`$ is the [normalized vacuum](grh_int_vacuum.md) of $`V_j`$. Let $`\mathcal K^X_{\vartheta,j}`$ be the [theta kernel](grh_data_lift_kernel.md) from stage $`j`$ to stage $`j+1`$, using the tame character underlying the twist. Its level is the [column congruence subgroup](grh_column_level.md) $`K^{\mathrm{col}}_j`$, its action on $`S_j`$ is $`\omega_j`$, and its lift with datum $`s\in S_j`$ is the complex-linear map $`\ell_j(s):A_j\to A_{j+1}`$. Here $`A_j`$ is the space of smooth algebraic forms on the standard definite unitary space on $`X_j`$ of weight $`(\kappa,e_j)`$, with $`\kappa`$ the column multiplicities of $`D`$ and $`e_j`$ the [determinant exponent](grh_last_entry.md) at stage $`j`$.

We say that $`\Psi`$ is a good datum for $`\vartheta`$ if the following three conditions hold.

1. The coefficients are [admissible](grh_is_admissible_coeffs.md); this consists of three conditions. For every $`t\in F`$, every $`j\in\mathbb N`$, and every finite place $`w\nmid q`$ of $`E`$, every entry of $`\gamma t_j`$ is integral at $`w`$, where $`\gamma`$ is the image of the level element $`\pi_G`$ in $`E`$; that is, the components of $`t`$ are [admissible translations](grh_admissible_translations.md). For every $`t\in\mathcal T`$, every rational prime $`p`$ coprime to $`L`$, and every unital ring homomorphism $`\iota:\mathbb C\to\mathbb C_p`$, one has $`\|\iota(\Psi(t))\|_p\le1`$. If $`Q=\varnothing`$, then for every field automorphism $`\sigma`$ of $`\mathbb C`$,

   $`\displaystyle \sum_{t\in F}|\sigma(\Psi(t))|\le\exp(x^{60}).`$

2. The family is [jointly invariant](grh_is_jointly_invariant.md). Let $`T_0=\mathbb C`$ and $`T_{j+1}=S_j\otimes_{\mathbb C}T_j`$. For a family $`s=(s_j)_{j\in\mathbb N}`$ with $`s_j\in S_j`$, define $`\mathrm{pure}_0(s)=1`$ and $`\mathrm{pure}_{j+1}(s)=s_j\otimes\mathrm{pure}_j(s)`$. Put $`W_m=\{f:I_{X_m,\kappa}\to\mathbb C\}`$, with $`I_{X_m,\kappa}`$ the [Weyl index set](grh_weyl_index.md). For every family $`a=(a_j)_{j\in\mathbb N}`$ with $`a_j\in K^{\mathrm{col}}_j`$, if $`a_j=1`$ for all $`j\ge m`$, then for every complex-linear map $`\beta:T_m\to W_m`$,

   $`\displaystyle \sum_{t\in F}\Psi(t)\,\beta\!\left(\mathrm{pure}_m\big((\omega_j(a_j,a_{j+1})u_j(t))_{j\in\mathbb N}\big)\right) =\sum_{t\in F}\Psi(t)\,\beta\!\left(\mathrm{pure}_m\big((u_j(t))_{j\in\mathbb N}\big)\right).`$

3. The chain identity at $`N`$ holds. Let $`\mathcal P_\pi`$ be the set of [finite places dividing the chosen](grh_pi_places.md) $`\pi`$, where $`\pi\bar\pi=N`$. Let $`v_j(t)`$ be the image of $`u_j(t)`$ under the [projection onto the vacuum above](grh_proj_on_fin_part.md) $`\mathcal P_\pi`$, restricted to the finite part. This is the restriction to $`S_j`$ of the mean of the finite Heisenberg operators over the standard integral adelic lattice, with translation parameters restricted to the places in $`\mathcal P_\pi\cup\overline{\mathcal P_\pi}`$.

   For each $`i\in\mathbb N`$, define the paired datum $`B_i(t)\in S_{2i}\otimes_{\mathbb C}S_{2i+1}`$, the [sum of paired translates](grh_pair_translates.md) of the family $`v(t)`$, by

   $`\displaystyle B_i(t)=\sum_{y:X_{2i+1}\to(\mathcal P_\pi\to\mathbb Z/N\mathbb Z)} H_{2i}(C_y)v_{2i}(t)\otimes H_{2i+1}(R_y)v_{2i+1}(t).`$

   For $`c\in X_{2i+1}`$, let $`a_y(c)\in\mathbb A_{E,f}`$ be the [finite adele with components](grh_residue_over_n.md) $`\widetilde{y(c)(w)}/N`$ at the places $`w\in\mathcal P_\pi`$ and zero elsewhere. The matrix $`C_y`$ has last-column entry $`-a_y(c)`$ in row $`c\in X_{2i+1}`$ and zero entries in every other column. The matrix $`R_y`$ has last-row entry $`-\overline{a_y(c)}`$ in column $`c\in X_{2i+1}`$ and zero entries in every other row. This is a sum over all residue families, with no normalization factor.

   Let $`U_i:S_{2i}\otimes_{\mathbb C}S_{2i+1}\to\mathrm{Hom}_{\mathbb C}(A_{2i},A_{2i+2})`$ be the linear map given on pure tensors by $`U_i(s\otimes s')=\ell_{2i+1}(s')\circ\ell_{2i}(s)`$. For every $`\phi\in A_0`$, the required equality in $`A_{2b}`$ is

   $`\displaystyle \sum_{t\in F}\Psi(t)\,\big(\ell_{2b-1}(u_{2b-1}(t))\circ\cdots\circ\ell_0(u_0(t))\big)(\phi) =\sum_{t\in F}\Psi(t)\,\big(U_{b-1}(B_{b-1}(t))\circ\cdots\circ U_0(B_0(t))\big)(\phi).`$


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ChainValuation.lean#L275-L279)

```lean
/-- Ψ is a finite combination of tuples in `Data.admissibleTranslations` for q = N∏_{w∈Q} Nw, with
coefficients integral away from ∏ Nw, of total size at most exp(x^60) if Q is empty, jointly
invariant, whose chain of 2(ϱ+1) lifts equals the paired chain with data `Data.pairTranslates` of
the projections `Space.projOnFinPart`. -/
structure IsGoodDatum (ϑ : D.Twist) (Ψ) extends IsAdmissibleCoeffs
  (admissibleTranslations (ϑ.levelNorm * D.N)) ϑ.levelNorm 1 (ϑ.Q = ∅) (.exp (D.x ^ 60)) Ψ where
  joint_invariant : IsJointlyInvariant (D.liftKernel ϑ) D.m Ψ.support (Ψ · • .id) translateDatum
  chain_at_N φ : chainComb ϑ Ψ translateDatum _ φ = Ψ.sum fun x ↦ (· • chain₂ (D.liftKernel ϑ)
    (D.pairTranslates (projOnFinPart _ D.piPlaces <| D.translateDatum x ·)) (D.ϱ + 1) φ)
```
