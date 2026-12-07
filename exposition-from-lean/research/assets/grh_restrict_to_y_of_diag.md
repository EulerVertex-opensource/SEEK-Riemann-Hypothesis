---
type: lemma
title: "A diagonal gauge bound transfers to the restriction to $Y_m$"
status: draft
source:
  kind: note
depends_on: [grh_weyl_gauge_smul, grh_int_valuation_pi, grh_is_split_level_pi_places]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_pi_places, grh_data_n_2, grh_gauge_le, grh_restrict_to_y, grh_border_u, grh_branching, grh_data_e, grh_branch_exp, grh_data_phi, grh_block_scalar, grh_parameters_2, grh_data_2, grh_init_index, grh_data_y, grh_last_entry, grh_alg_form, grh_weyl_rep, grh_columns_y, grh_last_index_equiv]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.GaugeLe.restrictToY_of_diag"
  module: "New.Seesaw.LiftCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/LiftCharacters.lean"
  lines: "20-33"
  statement_hash: "7d33e34070a8"
  proof_hash: "f432db3a1bef"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$. Let $`E`$ be the [CM field](../definitions/grh_data_e.md) of $`D`$, let $`m`$ be the number of lifts of $`D`$, write $`X=I_{X_m}=\mathrm{Fin}(n_m-1)\sqcup\{*\}`$, where $`\mathrm{Fin}(n_m-1)`$ is the set of [initial basis indices](../definitions/grh_init_index.md), and write $`Y=I_{Y_m}`$ for the [index set at stage](../definitions/grh_data_y.md) $`m`$. For a finite index set $`I`$, write $`G_f(I)`$ for the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), the group of invertible $`I`$-indexed matrices over the finite adeles of $`E`$ satisfying $`g^*g=1`$, where $`g^*`$ is conjugate transpose. Let $`p\in\mathbb N`$ be prime and fix a $`p`$-adic place $`\iota_p\colon\mathbb C\to\mathbb C_p`$.

For each infinite place $`\tau\in\Phi`$ of $`E`$, let $`\Phi_\tau\colon E\to\mathbb C`$ be the chosen CM-type embedding. Write $`\mathfrak P_\tau`$ for the finite place induced by $`\iota_p\circ\Phi_\tau`$. Let $`\sigma_\tau=\iota_p\circ\overline{\Phi}_\tau`$ be the weight embedding, $`\sigma_\tau(x)=\iota_p(\Phi_\tau(\bar x))`$, and let $`M_\tau`$ denote entrywise application of the extension $`\hat\sigma_\tau`$ of $`\sigma_\tau`$ to the finite adeles. This extension evaluates an adele at the finite place of $`\sigma_\tau`$ and then applies the continuous extension of $`\sigma_\tau`$ to that completion. Let $`N`$ be the [chosen prime level](../definitions/grh_data_n_2.md), let $`\mathcal P_\pi`$ be the set of [places dividing](../definitions/grh_pi_places.md) the chosen algebraic integer $`\pi`$, and define

```math
u_\tau=\begin{cases}N&\text{if }\overline{\mathfrak P_\tau}\in \mathcal P_\pi,\\1&\text{otherwise}.\end{cases}
```

Suppose $`d\in G_f(X)`$ satisfies, for every $`\tau`$,

```math
M_\tau(d)=\mathrm{diag}(I_{\mathrm{Fin}(n_m-1)},u_\tau)\quad\text{in }\mathrm{GL}_X(\mathbb C_p).
```

Then for every $`c\in\mathbb R`$ and every $`\varphi\in\mathcal A^{\mathrm{sm}}_{\kappa,e_m}(X)`$, where $`\kappa`$ is the column count of $`D`$ and $`e_m`$ is the [determinant exponent](../definitions/grh_last_entry.md) at stage $`m`$, one has: if the [Weyl gauge](../definitions/grh_gauge_le.md) of $`\varphi`$ at $`d`$ is bounded by $`c`$, then the Weyl gauge of $`\mathrm{Res}^{X_m}_{Y_m}\varphi`$ at $`1`$ is bounded by $`c`$. In symbols,

```math
\Bigl(\forall g,\ \lVert\varphi(g)\rVert_{\iota_p,gd}\le c\Bigr)\ \Longrightarrow\ \Bigl(\forall g,\ \lVert(\mathrm{Res}^{X_m}_{Y_m}\varphi)(g)\rVert_{\iota_p,g}\le c\Bigr).
```

Here $`\mathcal A^{\mathrm{sm}}_{a,e}(I)`$ is the space of [algebraic forms](../definitions/grh_alg_form.md) on the standard definite unitary group with index set $`I`$ and weight $`(a,e)`$. Its elements are functions on $`G_f(I)`$ with values in the complex Weyl coordinate space of weight $`(a,e)`$, with open right stabilizer and the prescribed rational unitary equivariance. For a form $`f`$ of weight $`(a,e)`$, the Weyl gauge of $`f`$ at $`d_0`$ is bounded by $`c`$ when for every $`g\in G_f(I)`$,

```math
\left\|\rho_{a,e}\bigl((M_\tau((gd_0)^{-1}))_\tau\bigr)\,\iota_p(f(g))\right\|_\infty\le c,
```

where $`\rho_{a,e}`$ is the [determinant-twisted Weyl representation](../definitions/grh_weyl_rep.md), $`\iota_p`$ acts coordinatewise, and the norm is the $`p`$-adic supremum norm on the Weyl coordinates. The [normalized restriction](../definitions/grh_restrict_to_y.md) $`\mathrm{Res}^{X_m}_{Y_m}\varphi`$ has index set $`Y`$ and weight $`(c_Y,e_m)`$, where $`c_Y`$ is the [column count for the weight](../definitions/grh_columns_y.md) on $`Y_m`$. At $`g\in G_f(Y)`$ it evaluates $`\varphi`$ at the [block embedding](../definitions/grh_border_u.md) $`B(g)=\mathrm{diag}(g,1)`$, using the [chosen bijection](../definitions/grh_last_index_equiv.md) $`Y\simeq\mathrm{Fin}(n_m-1)`$ to reindex the first block, applies the integral [branching matrix](../definitions/grh_branching.md) $`A=A^{\mathrm{br}}`$, and multiplies by $`\prod_\tau\Phi_\tau(\bar\pi)^{-e^{\mathrm{br}}_\tau}`$, where $`e^{\mathrm{br}}_\tau\in\mathbb Z`$ is the [branching exponent](../definitions/grh_branch_exp.md).

## Proof

First compare the scalar in the restriction with the scalar contributed by the last diagonal block. By the complex conjugation of the finite place induced by an embedding, the place induced by $`\sigma_\tau`$ is $`v_\tau=\overline{\mathfrak P_\tau}`$. At a place $`v_\tau\in\mathcal P_\pi`$, the normalized multiplicative valuation of $`\pi`$ is $`\exp(-1)`$ by [the valuation](grh_int_valuation_pi.md) of $`\pi`$ at a finite place containing it, since $`\mathcal P_\pi`$ consists of the prime divisors of $`\pi`$. The valuation of $`N`$ at the same place is also $`\exp(-1)`$, by the split-level conditions for $`\mathcal P_\pi`$ from [the split-level property of the primes dividing](grh_is_split_level_pi_places.md) $`\pi`$. The restriction of the completion valuation and the completion valuation on algebraic integers identify the completion valuations on these elements with their valuations in $`E`$. At a place $`v_\tau\notin\mathcal P_\pi`$, the nonzero algebraic integer $`\pi`$ is a local unit, since its principal ideal has exponent zero at that place. Its valuation is therefore $`1`$, the valuation of $`u_\tau=1`$ in this case. Thus $`\pi`$ and $`u_\tau`$ have the same valuation in $`E`$ at $`v_\tau`$ in both cases. The equivalence of the pullback valuation with the valuation at the induced place identifies equality of these valuations with equality of the $`p`$-adic norms after applying $`\sigma_\tau`$. In particular,

```math
|\iota_p(\Phi_\tau(\bar\pi))|_p=|u_\tau|_p.
```

Put $`\alpha=\prod_\tau\sigma_\tau(\pi)^{-e^{\mathrm{br}}_\tau}`$ and $`s=\prod_\tau u_\tau^{-e^{\mathrm{br}}_\tau}`$ in $`\mathbb C_p^\times`$. These products use integer powers of nonzero elements, since $`\pi\ne0`$ and $`N`$ is prime. The preceding equality and multiplicativity give $`|\alpha|_p=|s|_p`$.

Now assume that the Weyl gauge of $`\varphi`$ at $`d`$ is bounded by $`c`$, and fix $`g\in G_f(Y)`$. Set $`z=\iota_p(\varphi(B(g)))`$ coordinatewise, $`y_\tau=M_\tau(g^{-1})`$, and $`x_\tau=M_\tau((B(g)d)^{-1})`$. Since the general linear group maps preserve products and inverses, the diagonal hypothesis gives

```math
x_\tau=M_\tau(d)^{-1}M_\tau(B(g)^{-1})=\mathrm{diag}(y_\tau,u_\tau^{-1}),
```

with the first block reindexed along the chosen bijection $`Y\simeq\mathrm{Fin}(n_m-1)`$. The determinant of $`M_\tau(d)`$ is $`u_\tau`$, so the last block is exactly the inverse determinant used in the branching step. Write $`\rho_X`$ and $`\rho_Y`$ for the Weyl representations at the two weights in the statement, and write $`A_p`$ for $`A`$ with entries mapped into $`\mathbb C_p`$. The equivariance condition in the definition of $`A^{\mathrm{br}}`$, applied over $`\mathbb C_p`$ with last-block scalars $`u_\tau^{-1}`$, gives

```math
A_p\rho_X(x)=s\,\rho_Y(y)A_p.
```

By the formula for $`\mathrm{Res}^{X_m}_{Y_m}`$, applying $`\iota_p`$ coordinatewise to its value at $`g`$ gives $`\alpha A_p z`$. This follows by applying the ring homomorphism to the finite coordinate sums and using that it fixes the integer coefficients of $`A`$. Hence the gauge of the restriction at $`g`$ is

```math
\|\rho_Y(y)(\alpha A_pz)\|_\infty
=|\alpha|_p\,\|\rho_Y(y)A_pz\|_\infty
=\|A_p\rho_X(x)z\|_\infty.
```

The second equality uses $`|\alpha|_p=|s|_p`$ and the equivariance identity. Each entry of $`A_p`$ has norm at most $`1`$, since integers have norm at most $`1`$ in an ultrametric field. In each row, the ultrametric triangle inequality bounds the norm of the sum by the largest norm of its summands. Thus the sup-norm bound for matrix–vector multiplication yields

```math
\|A_p\rho_X(x)z\|_\infty\le\|\rho_X(x)z\|_\infty\le c.
```

The last inequality is the assumed gauge bound evaluated at $`B(g)`$, with gauge argument $`B(g)d`$. Since $`g`$ was arbitrary and $`g\cdot1=g`$, the Weyl gauge of $`\mathrm{Res}^{X_m}_{Y_m}\varphi`$ at $`1`$ is bounded by $`c`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/LiftCharacters.lean#L20-L33)

```lean
lemma Data.GaugeLe.restrictToY_of_diag {d : Gf _ _} (hs : ∀ τ, .map (adeleExtension (weightEmbedding
  ιₚ τ)) d.1 = diagGL (ite ·.isLeft 1 (ite (star (inducedPlace τ) ∈ D.piPlaces) (.mk0 ↑D.N out) 1)))
  {c φ} (h : GaugeLe d c φ) : GaugeLe 1 c (D.restrictToY φ) := fun g ↦
  ((one_mul _).trans_le (h (D.borderU g))).trans' (Eq.trans_le (by
  erw [mulVec_mulVec, D.branching.2.1 _ _ fun τ ↦ (d.1.map (adeleExtension (weightEmbedding ιₚ
    τ))).det⁻¹, smul_mulVec, ← mulVec_mulVec, Units.smul_def, norm_smul, weylGauge_smul]
  use congr($(?_) * ‖_ *ᵥ $(funext (by simp [mulVec_eq_sum]))‖)
  simpa [hs, apply_ite, @starRingEnd_apply D.E, branchExp] using congr(∏ τ :
    D.Φ, $((isEquiv_placeOfEmb
    (weightEmbedding ιₚ τ)).eq_iff (s := ite _ D.N 1) |>.2 (by split <;> simp_all
    [inducedPlace, placeOfEmb_comp_star, ← v_algebraMap_eq_valuation, v_algebraMap_eq_intValuation,
    intValuation_pi, D.isSplitLevel_piPlaces.3, piPlaces])).1⁻¹ ^ D.branchExp τ)
  simp [← map_inv, ← ext_iff, borderU, PolyRep.blockScalar, hs _ ▸ map_inv ..])
    (norm_mulVec_le (by simp [IsUltrametricDist.norm_intCast_le_one]) _))
```
