---
type: lemma
title: "Mirabolic invariance implies that $T$ fixes the Fourier-transformed vector"
status: draft
source:
  kind: note
depends_on: [grh_last_row_datum_conj_u0, grh_last_col_datum_ne_zero]
uses_definitions: [grh_mirabolic, grh_fourier_op, grh_lift_gl, grh_weil_data, grh_is_split_level, grh_is_split_level_psi_n, grh_residue_over_n, grh_is_split_level_lift_fn, grh_int_gl_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.mirabolic_fix_fourierOp"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "178-188"
  statement_hash: "fabce56f27eb"
  proof_hash: "7de7bd525a79"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`P`$ be a finite set of finite places of $`E`$, and let $`N`$ be a prime natural number. Assume that $`(P,N)`$ is a [split level](../definitions/grh_is_split_level.md), with split-level data $`\Lambda`$: for every $`w\in P`$, the conjugate place $`\bar w`$ lies outside $`P`$, the residue field at $`w`$ has cardinality $`N`$, and $`N`$ is a uniformizer in $`E_w`$. For every finite place $`w`$ of $`E`$, the prime ideal corresponding to $`w`$ contains $`N`$ if and only if $`w\in P`$ or $`\bar w\in P`$.

Let $`n`$ be a finite index set, put $`I=n\sqcup\{*\}`$, and write $`E_P=\prod_{w\in P}E_w`$, $`\mathcal O_P=\prod_{w\in P}\mathcal O_{E_w}`$, and $`R=\prod_{w\in P}\mathbb Z/N\mathbb Z`$. Write $`G=\mathrm{GL}_I(E_P)`$ and use an overline for entrywise reduction from $`\mathcal O_P`$ to $`R`$ via the residue field identifications. Let $`e_*`$ be the last standard basis vector in $`R^I`$, and let $`K_1(N)\le G`$ be the [mirabolic subgroup](../definitions/grh_mirabolic.md), the image of the subgroup of $`\mathrm{GL}_I(\mathcal O_P)`$ whose reductions fix $`e_*`$. Let $`u_0\in G`$ be diagonal with last entry $`N^{-1}`$ and all other diagonal entries $`1`$ in every component. For each $`y\in R^I`$ with $`y_*=y(*)\in R^\times`$, let $`\kappa_y`$ be the image in $`G`$ of the [chosen integral lift](../definitions/grh_lift_gl.md) $`\widetilde{m_y}`$ of the chosen matrix $`m_y\in\mathrm{GL}_I(R)`$ with last column $`y`$ and last row $`y^{\mathsf T}`$, as in the Fourier operator. For $`t\in R`$, write $`\psi_N(t)=\psi_f(-j\alpha\bar\alpha\,a(t))`$ for the [additive character at level](../definitions/grh_is_split_level_psi_n.md) $`N`$, where $`j,\alpha`$ come from the Weil datum, $`\psi_f`$ is the project's finite adelic additive character, and the [finite adele](../definitions/grh_residue_over_n.md) $`a(t)`$ has component $`\widetilde t_w/N`$ at $`w\in P`$ and zero elsewhere, with $`\widetilde t_w`$ the least nonnegative representative of $`t_w`$. For a complex representation $`\pi`$ of $`G`$ on $`V`$ with action $`\rho`$, let $`\mathsf F_\pi`$ be the [Fourier operator](../definitions/grh_fourier_op.md)

```math
\mathsf F_\pi=\rho(u_0)\sum_{\substack{y\in R^I\\y_*\in R^\times}}\psi_N(y_*)\,\rho(\kappa_y).
```

Let $`\phi\in V`$, let $`T\colon V\to V`$ be complex-linear, and let $`g\in G`$. Assume $`g\in K_1(N)`$ and that for every $`a,b\in G`$ with $`agb\in K_1(N)`$ one has $`\rho(a)T(\rho(b)\phi)=\phi`$. Then $`T(\mathsf F_\pi\phi)=\mathsf F_\pi\phi`$.

## Proof

Put $`x=u_0^{-1}gu_0`$. Since $`K_1(N)`$ is a subgroup, both $`g`$ and $`g^{-1}`$ belong to $`K_1(N)`$. By the [nonvanishing of the last-column indicator on the mirabolic subgroup](grh_last_col_datum_ne_zero.md), the last-column indicator $`\mathbf 1^{\mathrm{col}}_{e_*}`$ is nonzero on both matrices. The [exchange of the last-row and last-column indicators under diagonal rescaling](grh_last_row_datum_conj_u0.md) identifies those values with the last-row indicator $`\mathbf 1^{\mathrm{row}}`$ on $`x`$ and $`x^{-1}`$, respectively, since $`x^{-1}=u_0^{-1}g^{-1}u_0`$. This last-row indicator is the [split-level lift](../definitions/grh_is_split_level_lift_fn.md) $`\mathrm{infl}_\Lambda`$ applied to the indicator of the condition that the last row over $`R`$ equals $`e_*^{\mathsf T}`$. The lift vanishes on matrices with any nonintegral entry. Its nonzero values at $`x`$ and $`x^{-1}`$ therefore show that the underlying matrices of both lie in $`\mathrm{Mat}_I(\mathcal O_P)`$. By the [entrywise criterion for the integral general linear group](../definitions/grh_int_gl_2.md), $`x`$ is the image of some $`k\in\mathrm{GL}_I(\mathcal O_P)`$. Indeed, over $`\mathcal O_P`$ the matrices underlying $`x`$ and $`x^{-1}`$ multiply to the identity in both orders by injectivity of the entrywise inclusion into matrices over $`E_P`$, so the former matrix defines such a $`k`$. Since that inclusion sends $`k`$ to $`x`$, the split-level lift evaluated on the matrix of $`x`$ equals the last-row indicator on the reduced matrix $`\bar k`$. Nonvanishing at $`x`$ thus gives $`e_*^{\mathsf T}\bar k=e_*^{\mathsf T}`$.

Let $`Y=\{y\in R^I:y_*\in R^\times\}`$. The last-row equation gives $`(\bar k y)_*=y_*`$ for all $`y\in R^I`$. Multiplying $`e_*^{\mathsf T}\bar k=e_*^{\mathsf T}`$ on the right by $`\bar k^{-1}`$ gives the same last-coordinate identity for $`\bar k^{-1}`$. Thus $`y\mapsto\bar k y`$ permutes $`Y`$ and preserves the coefficient $`\psi_N(y_*)`$.

Fix $`y\in Y`$ and set $`z=\bar k y`$. Write $`K_y,K_z\in\mathrm{GL}_I(\mathcal O_P)`$ for the integral lifts whose images are $`\kappa_y,\kappa_z`$. Since $`m\mapsto\widetilde m`$ is a section of the reduction and the chosen matrices $`m_y`$, $`m_z`$ have last columns $`y`$, $`z`$, we get $`\bar K_y e_*=y`$ and $`\bar K_z e_*=z`$. Consequently

```math
\overline{K_z^{-1}kK_y}\,e_*=\bar K_z^{-1}\bar k y=\bar K_z^{-1}z=e_*.
```

Take $`a=(u_0\kappa_z)^{-1}`$ and $`b=u_0\kappa_y`$. Then $`agb=\kappa_z^{-1}x\kappa_y`$ is the image of $`K_z^{-1}kK_y`$, so the displayed equation gives $`agb\in K_1(N)`$. The hypothesis on $`T`$, followed by applying $`\rho(a^{-1})`$, yields

```math
T\bigl(\rho(u_0\kappa_y)\phi\bigr)=\rho(u_0\kappa_z)\phi.
```

Expanding the finite sum and using the representation law and the linearity of $`T`$ now gives

```math
\begin{aligned}
T(\mathsf F_\pi\phi)
&=\sum_{y\in Y}\psi_N(y_*)\,T\bigl(\rho(u_0\kappa_y)\phi\bigr)\\
&=\sum_{y\in Y}\psi_N(y_*)\,\rho(u_0\kappa_{\bar k y})\phi\\
&=\sum_{z\in Y}\psi_N(z_*)\,\rho(u_0\kappa_z)\phi
=\mathsf F_\pi\phi.
\end{aligned}
```

The third equality reindexes by the permutation of $`Y`$ and uses $`(\bar k y)_*=y_*`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L178-L188)

```lean
/-- Let g lie in `IsSplitLevel.mirabolic` and let T be a linear endomorphism of π with π(a)Tπ(b)φ =
φ whenever agb lies in `IsSplitLevel.mirabolic`. Then T fixes 𝖥φ, for 𝖥 = `IsSplitLevel.fourierOp`
(Fourier transform followed by u₀). -/
lemma mirabolic_fix_fourierOp (T : π →ₗ[ℂ] π) {g} (G : g ∈ mirabolic) (h : ∀ a b,
  a * g * b ∈ mirabolic → π.ρ a (T (π.ρ b φ)) = φ) : T (fourierOp π φ) = fourierOp π φ := by
  have ⟨k, c, r⟩ := exists_inclGL_eq (g :=
    _ * g * _) ((lastRowDatum_conj_u₀ _).trans_ne (lastColDatum_ne_zero G))
    (by simpa using (lastRowDatum_conj_u₀ _).trans_ne (lastColDatum_ne_zero (inv_mem G)))
  simp [← map_mul, mul_sum, @funext_iff (_ ⊕ _)] at *
  use sum_equiv (toPerm (reductionGL k)) (by simp [c]) fun y a ↦ congrArg₂ _ (by simp [c])
    (π.ρ.inv_apply_eq_iff.1 (h _ _ ⟨(liftGL (exists_GL_last_col_and_row.choose
    (reductionGL k • y)))⁻¹ * k * liftGL (exists_GL_last_col_and_row.choose y), by
    simp [inv_smul_eq_iff, -Units.smul_def, surjInv_eq,
      ← smul_smul]; simp_all [exists_GL_last_col_and_row.choose_spec], by simp [r, mul_assoc]⟩))
```
