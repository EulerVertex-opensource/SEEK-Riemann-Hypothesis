---
type: lemma
title: "The Fourier operator preserves the space of stage-zero columns"
status: draft
source:
  kind: note
depends_on: [grh_at_places_conj_mem_mirabolic, grh_mirabolic_fix_fourier_op, grh_mem_column_level, grh_mem_chosen_level_of_supported_on, grh_nat_cast_mem, grh_last_col_datum_conj_ne_zero_iff, grh_last_col_datum_ne_zero, grh_embed_gl_mem_supported_on, grh_mem_kf_iff, grh_mem_pi_places, grh_pi_mul_star]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_column, grh_fourier_op, grh_non_induced_rep, grh_conj_embed_gl, grh_parameters_2, grh_data_2, grh_data_e, grh_data_n_2, grh_non_induced_places, grh_is_split_level, grh_data_x, grh_data_stage, grh_data_kappa, grh_weyl_index, grh_weight_rep, grh_column_level, grh_pi_places, grh_data_pi, grh_diag_point_n, grh_is_split_level_psi_n, grh_mirabolic, grh_int_gl_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.fourierOp_mem_column"
  module: "New.Seesaw.LiftCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/LiftCharacters.lean"
  lines: "112-123"
  statement_hash: "48036a393c8f"
  proof_hash: "390a02e4b5ad"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$. Let $`E`$ be the [CM field](../definitions/grh_data_e.md) of $`D`$ and $`N`$ the [prime level](../definitions/grh_data_n_2.md) chosen by $`D`$. Fix an $`N`$-adic place of $`\mathbb C`$, given by a ring homomorphism $`\iota_N\colon\mathbb C\to\mathbb C_N`$. For each infinite place $`\tau`$ of $`E`$, let $`w_\tau`$ be the finite place induced by $`\iota_N\circ\Phi_\tau`$, where $`\Phi_\tau`$ is the chosen complex embedding at $`\tau`$. Let $`S_N=\{\overline{w_\tau}:\tau\text{ an infinite place of }E\}`$ be the set of [conjugates of the induced places](../definitions/grh_non_induced_places.md). Assume that $`S_N`$ is a [split level](../definitions/grh_is_split_level.md) of norm $`N`$. Thus $`S_N`$ is disjoint from its conjugate $`\overline{S_N}`$, each place in $`S_N`$ has residue field of cardinality $`N`$ and uniformizer $`N`$, and the places dividing $`N`$ are exactly $`S_N\cup\overline{S_N}`$.

Let $`I_{X_0}=\mathrm{Fin}(n_0-1)\sqcup\{*\}`$ be the stage-zero [basis index set](../definitions/grh_data_x.md), where $`\mathrm{Fin}(n_0-1)=\{0,\dots,\max(n_0-1,0)-1\}`$, $`n_0`$ is the rank of $`D`$ at stage $`0`$, and $`*`$ is the last index. Let $`\mathcal A^{\mathrm{sm}}_0`$ be the [space of smooth algebraic forms](../definitions/grh_data_stage.md) of weight $`(\kappa,0)`$ on the standard definite unitary space indexed by $`I_{X_0}`$, where $`\kappa`$ is the [column count](../definitions/grh_data_kappa.md) of $`D`$. These are functions on the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) $`G_f=G_f(E,I_{X_0})`$ of the identity form with values in $`\mathbb C^{I_{n,\kappa}}`$, where $`I_{n,\kappa}`$ is the [Weyl index set](../definitions/grh_weyl_index.md) for $`n=I_{X_0}`$, with open right stabilizer and satisfying $`\phi(\gamma_f x)=\rho(\gamma)\phi(x)`$ for $`\gamma`$ in the rational unitary group of the identity form and $`x\in G_f`$, where $`\gamma_f`$ is the finite adelic image of $`\gamma`$ and $`\rho=\rho^{V}_{\kappa,0}`$ is the [weight representation](../definitions/grh_weight_rep.md) for the indicated weight and the standard space $`V`$. Write $`R(h)\phi(x)=\phi(xh)`$ for right translation. Let $`K^{\mathrm{col}}_0`$ be the [column congruence subgroup](../definitions/grh_column_level.md) at stage $`0`$ and let $`\mathcal C_D`$ be its fixed subspace, the [space of level-invariant columns](../definitions/grh_column.md).

Put $`H=\mathrm{GL}_{I_{X_0}}(\prod_{w\in S_N} E_w)`$ and write $`\iota_{S_N}\colon H\to G_f`$ for the split-level homomorphism. Let $`\mathcal P_\pi`$ be the set of [places dividing](../definitions/grh_pi_places.md) the [chosen algebraic integer](../definitions/grh_data_pi.md) $`\pi`$ with $`\pi\bar\pi=N`$. Let $`d=d_{N,0}`$ be the [diagonal finite adelic unitary element at level](../definitions/grh_diag_point_n.md) $`N`$, the image under $`\iota_{S_N}`$ of the matrix whose $`w`$-component is $`\mathrm{diag}(1,\ldots,1,N)`$ for $`w\in S_N\cap\mathcal P_\pi`$ and the identity for $`w\in S_N\setminus\mathcal P_\pi`$. Then $`\Pi(a)=R(d\iota_{S_N}(a)d^{-1})`$ is the [right-translation representation at the non-induced places](../definitions/grh_non_induced_rep.md) $`\pi^{\mathrm{nonind}}_0`$ on $`\mathcal A^{\mathrm{sm}}_0`$.

Let $`F=\mathsf F_\Pi`$ be the [Fourier operator](../definitions/grh_fourier_op.md) of $`\Pi`$. More explicitly, set $`A=(\mathbb Z/N\mathbb Z)^{S_N}`$ and let $`u_0`$ have component $`\mathrm{diag}(1,\ldots,1,N^{-1})`$ at every $`w\in S_N`$. For $`y\in A^{I_{X_0}}`$ with $`y_*`$ a unit of $`A`$, let $`M_y\in H`$ be the chosen integral invertible lift, used in the definition of the Fourier operator, of the chosen residue matrix with last row and last column both given by $`y`$. Then

```math
F=\Pi(u_0)\sum_{\substack{y\in A^{I_{X_0}}\\y_*\in A^\times}}\psi_N(y_*)\,\Pi(M_y),
```

where $`\psi_N`$ is the [additive character at level](../definitions/grh_is_split_level_psi_n.md) $`N`$ on $`A`$, defined using the prescribed Weil data of $`E`$. For every $`\phi\in\mathcal A^{\mathrm{sm}}_0`$, if $`\phi\in\mathcal C_D`$, then $`F\phi\in\mathcal C_D`$.

## Proof

Let $`\phi\in\mathcal C_D`$ and fix $`k\in K^{\mathrm{col}}_0`$. Write $`J(a)=d\iota_{S_N}(a)d^{-1}`$ for $`a\in H`$, the [conjugated split-place homomorphism](../definitions/grh_conj_embed_gl.md), and let $`x\mapsto x_{S_N}`$, $`G_f\to H`$, be the component homomorphism at the places of $`S_N`$. Put $`g=(d^{-1}kd)_{S_N}`$. Let $`K_1(N)`$ be the [mirabolic congruence subgroup](../definitions/grh_mirabolic.md), the subgroup of integral invertible matrices in $`H`$ with last column congruent to the last standard basis vector $`e_*`$ modulo $`N`$. By [the diagonal conjugation of the column-level subgroup into the local mirabolic subgroup](grh_at_places_conj_mem_mirabolic.md), $`g\in K_1(N)`$. Apply [the mirabolic invariance criterion for the Fourier operator](grh_mirabolic_fix_fourier_op.md) with $`T=R(k)`$. It suffices to show that for every $`a,b\in H`$ with $`agb\in K_1(N)`$ one has $`\Pi(a)R(k)\Pi(b)\phi=\phi`$.

Fix such $`a,b`$, and put $`h=J(a)kJ(b)k^{-1}`$. Since $`x\mapsto(\iota_{S_N}(x))_{S_N}`$ is the identity because restriction to the split places recovers the original matrix, multiplication of the local components gives

```math
(d^{-1}hd)_{S_N}=agb g^{-1}.
```

The right-hand side belongs to $`K_1(N)`$ by subgroup closure, and so does its inverse $`(d^{-1}h^{-1}d)_{S_N}`$. Also, [the support of the split-level embedding](grh_embed_gl_mem_supported_on.md) shows that $`J(a)`$ and $`J(b)`$ have identity component outside $`S_N\cup\overline{S_N}`$, since $`d`$ is itself in the image of $`\iota_{S_N}`$. At each such place the components of $`k`$ and $`k^{-1}`$ cancel in $`h`$. Thus $`h`$ is supported on $`S_N\cup\overline{S_N}`$.

For each of $`h`$ and $`h^{-1}`$, apply [the nonvanishing of the last-column indicator on the mirabolic subgroup](grh_last_col_datum_ne_zero.md) to its conjugated component in $`K_1(N)`$ and then use the forward direction of [the local valuation criterion for the conjugated last-column indicator](grh_last_col_datum_conj_ne_zero_iff.md). For $`h`$, this gives entrywise integrality of $`h_w`$ for all $`w\in S_N`$ and the last-row congruence to the identity row for $`h_w`$ whenever $`w\in S_N\cap\mathcal P_\pi`$. For $`h^{-1}`$, it gives entrywise integrality of $`(h^{-1})_w`$ for all $`w\in S_N`$. Its condition at the conjugate place also gives the last-row congruence for $`h_{\bar w}`$ whenever $`w\in S_N`$ and $`\bar w\in\mathcal P_\pi`$. In these congruences each last-row entry of the difference from the identity has multiplicative valuation at most $`\mathrm{exp}(-1)`$.

For $`w\in S_N`$, the valuations just checked show that $`h_w`$ and $`(h^{-1})_w`$ have entries in $`\mathcal O_{E_w}`$. Let $`c_w\colon E_w\to E_{\bar w}`$ be the map induced by CM conjugation, applied entrywise to matrices. The unitary equation $`h^*=h^{-1}`$ for the identity form gives

```math
h_{\bar w}=c_w\bigl((h^{-1})_w\bigr)^{\mathsf T},\qquad (h^{-1})_{\bar w}=c_w(h_w)^{\mathsf T}.
```

Since $`c_w`$ preserves the valuation, both matrices have entries in $`\mathcal O_{E_{\bar w}}`$. Outside $`S_N\cup\overline{S_N}`$, the component of $`h`$ is the identity by support, so its inverse is also the identity. Thus at every finite place $`u`$, the [entrywise criterion for the integral general linear group](../definitions/grh_int_gl_2.md) gives $`h_u\in\mathrm{GL}_{I_{X_0}}(\mathcal O_{E_u})`$. By the [place-by-place membership criterion](grh_mem_kf_iff.md), $`h`$ belongs to the [integral adelic subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) $`K_0`$. Every $`w\in S_N`$ divides $`N`$, since [the level belongs to every prime ideal in the split set](grh_nat_cast_mem.md). Hence [integral unitary elements supported at the level prime lie in the chosen congruence subgroup](grh_mem_chosen_level_of_supported_on.md), so $`h`$ is in the chosen level. To check the other condition in [the local criterion for membership in the column level](grh_mem_column_level.md), take any $`u\in\mathcal P_\pi`$. By the [membership criterion for places dividing](grh_mem_pi_places.md) $`\pi`$, the prime ideal $`\mathfrak p_u`$ contains $`\pi`$. Hence it contains $`\pi\bar\pi`$, which equals $`N`$ by the [product formula for the chosen integer and its conjugate](grh_pi_mul_star.md). The split-level property for $`S_N`$ then gives $`u\in S_N`$ or $`\bar u\in S_N`$. The congruence from $`h`$ applies in the first case, and the congruence at the conjugate place from $`h^{-1}`$ applies in the second, with $`w=\bar u`$. This proves the required last-row condition at every $`u\in\mathcal P_\pi`$, so $`h\in K^{\mathrm{col}}_0`$.

Now $`hk=J(a)kJ(b)`$ lies in $`K^{\mathrm{col}}_0`$. By the right translation representation law and the $`K^{\mathrm{col}}_0`$-invariance of $`\phi`$,

```math
\Pi(a)R(k)\Pi(b)\phi=R(J(a)kJ(b))\phi=R(hk)\phi=\phi.
```

This verifies the hypothesis of the mirabolic invariance criterion, which yields $`R(k)F\phi=F\phi`$. Since $`k`$ was arbitrary in $`K^{\mathrm{col}}_0`$, $`F\phi`$ belongs to $`\mathcal C_D`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/LiftCharacters.lean#L112-L123)

```lean
/-- The operator F = `IsSplitLevel.fourierOp` of the representation `Data.nonInducedRep` on smooth
forms of stage 0 sends columns to columns. -/
lemma Data.fourierOp_mem_column {φ} (r : φ ∈ D.Column) :
  fourierOp (D.nonInducedRep 0) φ ∈ D.Column := fun k ↦ have G := D.atPlaces_conj_mem_mirabolic k
  by refine (mirabolic_fix_fourierOp (π :=
    D.nonInducedRep 0) (smoothFormRep _ _ k) G fun a b e ↦ have := mul_mem e (inv_mem G)
    Iff.mpr ?_ ((fun B C o ↦ r (⟨D.conjEmbedGL 0 a * k * D.conjEmbedGL 0 b * k.1⁻¹,
      D.mem_columnLevel.2 ⟨D.mem_chosenLevel_of_supportedOn l.natCast_mem
      ⟨(mem_Kf_iff_of_supportedOn o).2 fun w h ↦ mem_intGL.2 ⟨(B w h).1, (C w h).1⟩, o⟩, fun w x ↦
      ((l.4 w).1 (D.isSplitLevel_piPlaces.natCast_mem _ x)).rec (B w · |>.2.2 x) fun y ↦
      star_star w ▸ (C _ y).2.1 (by simpa)⟩⟩ * k)) ((D.lastColDatum_conj_ne_zero_iff _).1
      (lastColDatum_ne_zero ?_)) ((D.lastColDatum_conj_ne_zero_iff (_ * _)⁻¹).1
      (lastColDatum_ne_zero (inv_mem_iff.1 ?_))) ?_)).trans ?_ <;> simp_all [conjEmbedGL,
    mem_supportedOn.1 (embedGL_mem_supportedOn _), mul_assoc]
```
