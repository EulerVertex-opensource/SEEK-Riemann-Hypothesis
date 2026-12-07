---
type: lemma
title: "Independence of the Evaluated Datum from Level-Coset Representatives"
status: draft
source:
  kind: note
depends_on: [grh_theta_kernel_y_omega_upsilon_y, grh_mem_level_of]
uses_definitions: [grh_evaluated_datum, grh_level_y, grh_translated_upsilon, grh_parameters_2, grh_data_2, grh_data_tame_char, grh_data_level_places, grh_std_space_2, grh_space_y, grh_upsilon_y, grh_lift_weil_fin, grh_chain_char, grh_theta_kernel_y, grh_pair_theta_ker, grh_arrow_product, grh_pair_eval_y, grh_lift_tame, grh_pair_weil, grh_pair_weil_finite]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.evaluatedDatum_out"
  module: "New.Seesaw.UnfoldingStages"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/UnfoldingStages.lean"
  lines: "62-67"
  statement_hash: "5b186b82cf6e"
  proof_hash: "de84ca4717f0"
---

## Statement

Let $`P`$ be a parameter record, let $`D`$ be an admissible datum over $`P`$, and let $`\vartheta\in \mathrm{Tame}(D)`$ be a tame character. Write $`E=E_D`$ and $`I_k=I_{Y,D}(k)`$. For every family $`y=(y_k)_{k\in\mathbb N}`$ with $`y_k\in G_k:=G_f(E,I_k)`$, set $`L_k=K^Y_D(\vartheta,k)`$. Here $`G_k`$ is the unitary group for the identity form over the finite adeles of $`E`$, and $`L_k`$ is the subgroup of the standard lattice stabilizer whose reductions are the identity at every place in $`\mathsf P_D(\vartheta)`$, namely the chosen places above $`g_0,g_1`$ and the places in the set $`Q`$ of $`\vartheta`$. Let $`r_k`$ be the fixed representative for the coset $`y_kL_k`$ in $`G_k/L_k`$, viewed as a set of cosets. Then

```math
\Upsilon^{\mathrm{ev}}(\vartheta,(r_k)_{k\in\mathbb N})
=
\Upsilon^{\mathrm{ev}}(\vartheta,y).
```

This is equality of families indexed by all $`i\in\mathbb N`$. At index $`i`$ the common codomain is

```math
\mathcal W_f(\mathrm{Hom}(S_{2i},S_{2i+1}))\otimes_{\mathbb C}
\mathcal W_f(\mathrm{Hom}(S_{2i+1},S_{2i+2})),
```

where $`S_j=I_{\bullet}(E,I_{X_\bullet}(j))`$ is the standard definite Hermitian space on the basis index set $`I_{X_\bullet}(j)`$, and $`\mathcal W_f`$ is the complex span of the finite Heisenberg translates of the vacuum in the corresponding Weil model.

## Proof

Since $`r_k\in y_kL_k`$, choose $`u_k\in L_k`$ with $`r_k=y_ku_k`$. For each $`j\in\mathbb N`$, write $`V_j=Y^{(D)}(j)`$, $`H_j=\mathrm{Hom}(V_j,V_{j+1})`$, and $`\Upsilon_j=\Upsilon^Y(\vartheta,j)\in\mathcal W_f(H_j)`$. Let $`\rho_j`$ be the rank-twisted finite Weil action on $`\mathcal W_f(H_j)`$ of [Definition A.236](../definitions/grh_lift_weil_fin.md). Its chain character is $`\nu=\mu_D^{\mathrm{ch}}(\vartheta,j+1)=\mu^0_{j+1}\vartheta_{\mathrm{aut}}^{j+1}`$, where $`\vartheta_{\mathrm{aut}}`$ is the underlying automorphic character. For this $`j`$, set

```math
\chi=\nu\,\upsilon_1^{\lfloor |I_j|/2\rfloor},
\qquad
\chi'=\nu\,\upsilon_1^{\lfloor |I_{j+1}|/2\rfloor}.
```

These are the ordered characters used both by $`\rho_j`$ and by $`\mathcal K^Y_{\vartheta,j}`$ ([Theta kernel for consecutive spaces in the Y-chain](../definitions/grh_theta_kernel_y.md)).

Let $`\Omega_j`$ be the representation of $`\mathcal K^Y_{\vartheta,j}`$ and let $`\iota_j\colon\mathcal W_f(H_j)\hookrightarrow\mathcal S(H_j)`$ be the subspace inclusion. For $`a\in G_j`$, $`b\in G_{j+1}`$, and $`v\in\mathcal W_f(H_j)`$, the adelic lifts $`(1,a)`$ and $`(1,b)`$ have determinants $`\delta_f(a)`$ and $`\delta_f(b)`$. In the framed Hom coordinates the induced action is the identity at infinity. At the finite adeles it sends $`X`$ to $`bXa^{-1}`$ and is represented by $`b\otimes(a^{-1})^{\mathsf T}`$. The formulas for the pair theta kernel and its determinant-twisted Weil representation give the first equality below ([Theta kernel for a pair of adelic unitary groups](../definitions/grh_pair_theta_ker.md), [Determinant-twisted Weil representation on the Hom space](../definitions/grh_pair_weil.md)). The finite pair action and its rank twist give the second ([Finite adelic Weil representation of a unitary pair](../definitions/grh_pair_weil_finite.md), [Definition A.236](../definitions/grh_lift_weil_fin.md)).

```math
\begin{aligned}
\Omega_j((1,a),(1,b))\,\iota_j(v)
&=\chi(\delta_f(b))\,\chi'(\delta_f(a))^{-1}
 \,\omega_{H_j}\bigl(1,b\otimes(a^{-1})^{\mathsf T}\bigr)\,\iota_j(v)\\
&=\iota_j\bigl(\rho_j(a,b)v\bigr).
\end{aligned}
```

By [Definition A.324](../definitions/grh_level_y.md) and [Membership in the level subgroup attached to a family of finite places](grh_mem_level_of.md), the elements $`u_j`$ and $`u_{j+1}`$ belong to their standard integral subgroups. Their reductions are $`g_x=1_{I_j}`$ and $`g'_x=1_{I_{j+1}}`$ at each $`w_x`$ in the common family of chosen and twist places. For the first-summand inclusion matrix $`C_{k_{w_x}}`$, one has

```math
g'_x C_{k_{w_x}}=C_{k_{w_x}}=C_{k_{w_x}}g_x.
```

Thus [Determinant-character action on the block-inclusion datum](grh_theta_kernel_y_omega_upsilon_y.md) applies to these elements. Both determinants are $`1`$, so each factor in its scalar is $`\psi^Y_{\vartheta,j,w_x}(1)/\psi^Y_{\vartheta,j,w_x}(1)=1`$. The numerator and denominator are values at the unit $`1`$ of the chain character's multiplicative residue character (Tame residue-field characters of the $`(j+1)`$st lift [↗](../definitions/grh_lift_tame.md)). The product is $`1`$, including for an empty place family. Hence

```math
\Omega_j((1,u_j),(1,u_{j+1}))\,\iota_j(\Upsilon_j)=\iota_j(\Upsilon_j).
```

The action identity above and injectivity of $`\iota_j`$ give $`\rho_j(u_j,u_{j+1})\Upsilon_j=\Upsilon_j`$.

By componentwise multiplication and the representation law ([Definition A.236](../definitions/grh_lift_weil_fin.md)),

```math
\rho_j(r_j,r_{j+1})\Upsilon_j
=\rho_j(y_j,y_{j+1})\rho_j(u_j,u_{j+1})\Upsilon_j
=\rho_j(y_j,y_{j+1})\Upsilon_j.
```

The two ends of this equality are the translated data at $`j`$ for the families $`(r_k)_{k\in\mathbb N}`$ and $`y`$ (Translation of the finite datum $`\Upsilon`$ by the twisted Weil action [↗](../definitions/grh_translated_upsilon.md)). For each $`i\in\mathbb N`$, the equalities at $`j=2i`$ and $`j=2i+1`$ give equal inputs to $`\star_{\mathrm{arr}}`$ in the ambient Weil models. Applying $`\star_{\mathrm{arr}}`$ and then the same map $`\mathrm{ev}_i`$ gives equal evaluated data at $`i`$ by [Definition A.329](../definitions/grh_evaluated_datum.md). Equality at every $`i\in\mathbb N`$ gives equality of the two families.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/UnfoldingStages.lean#L62-L67)

```lean
lemma evaluatedDatum_out : evaluatedDatum ϑ (fun k ↦ (y k : _ ⧸ levelY ϑ k).out) =
  evaluatedDatum ϑ y := by
  choose u e using (QuotientGroup.mk_out_eq_mul (levelY ϑ _) <| y ·)
  simp [funext_iff, evaluatedDatum, translatedUpsilon, e, ← mk_mul_mk]
  congr! <;> simp [thetaKernelY_omega_upsilonY ϑ _ (mem_levelOf.1 (u _).2).2
    (mem_levelOf.1 (u _).2).2 fun _ ↦ (@Matrix.mul_one _ _ _ _ _ (_) _).symm]
```
