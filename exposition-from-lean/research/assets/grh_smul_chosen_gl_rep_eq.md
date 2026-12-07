---
type: lemma
title: "Action of an integral adelic element through its chosen residue blocks"
status: draft
source:
  kind: note
depends_on: [grh_level_space_level_of_apply, grh_reduce_family_lift_residue]
uses_definitions: [grh_chosen_gl_rep, grh_first_block_hom, grh_lift_residue, grh_aux_pair_2, grh_place_at, grh_level_rep, grh_incl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.smul_chosenGLRep_eq"
  module: "New.SiegelWeil.AuxPairVanishing"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/SiegelWeil/AuxPairVanishing.lean"
  lines: "37-49"
  statement_hash: "5ffe1448608c"
  proof_hash: "2400aab31297"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, let $`r`$ and $`n`$ be finite index sets, and let $`O`$ be an [auxiliary pair](../definitions/grh_aux_pair_2.md) for $`(E,r,n)`$ with injection $`u_O\colon r\hookrightarrow n`$. Write $`I_{\mathrm{ch}}`$ and $`I_{\mathrm{tw}}`$ for the index sets of the chosen and twist places of $`O`$, and $`J=I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}`$. For $`j\in J`$, let $`w_j`$ be the [level place](../definitions/grh_place_at.md) of $`O`$ at $`j`$, let $`F_j`$ be its residue field, and put $`\psi_j=\psi^O_{w_j}`$, the residue character of $`O`$ at $`w_j`$. Write $`P_j`$ for the $`n\times r`$ inclusion matrix $`P_{u_O}`$ over $`F_j`$, whose column indexed by $`a\in r`$ is $`e_{u_O(a)}`$. In subscripts and products, $`I_{\mathrm{ch}}`$ and $`I_{\mathrm{tw}}`$ are identified with their images in $`J`$.

Let $`G_f`$ be the finite adelic unitary group for the identity hermitian form on the coordinates indexed by $`n`$, let $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$, where $`\widehat{\mathcal O}_E`$ is the ring of everywhere integral finite adeles, and let $`\mathrm{red}_{\mathbf w}\colon K_0\to\prod_{j\in J}\mathrm{GL}_n(F_j)`$ be the simultaneous reduction at the family $`\mathbf w=(w_j)_{j\in J}`$. The auxiliary residue subgroup $`H`$ consists of families $`h`$ such that $`h_j P_j=P_j`$ for $`j\in I_{\mathrm{ch}}`$ and $`(h_j)_{u_O(a),b}=0`$ for $`j\in I_{\mathrm{tw}}`$, $`a\in r`$, and $`b\notin u_O(r)`$. Its character is

```math
\chi(h)=\prod_{j\in I_{\mathrm{tw}}}\psi_j^{-1}\!\left(\det h_j[u_O,u_O]\right),
```

where $`h_j[u_O,u_O]`$ denotes the submatrix indexed by $`u_O`$ in both coordinates. The level subgroup is $`K=\mathrm{red}_{\mathbf w}^{-1}(H)`$ inside $`K_0`$, with character $`\chi\circ\mathrm{red}_{\mathbf w}`$. Here $`\psi_j^{-1}`$ is the inverse multiplicative character, which on $`F_j^\times`$ takes reciprocal values.

Let $`V`$ be a complex vector space and $`\pi`$ a complex-linear representation of $`G_f`$ on $`V`$. Take $`y`$ in the level subspace, so $`\pi(h)y=\chi(\mathrm{red}_{\mathbf w}(h))y`$ for every $`h\in K`$. Let $`\rho_{O,\pi}`$ be the [determinant-twisted action of the chosen residue groups](../definitions/grh_chosen_gl_rep.md) $`\prod_{j\in I_{\mathrm{ch}}}\mathrm{GL}_r(F_j)`$ on this subspace. For $`k\in K_0`$, $`\tau\in\prod_{j\in J}\mathrm{GL}_n(F_j)`$, and $`s\in\prod_{j\in J}\mathrm{GL}_r(F_j)`$, suppose $`\mathrm{red}_{\mathbf w}(k)=\tau`$ and

```math
\tau_j P_j=P_j s_j\quad(j\in I_{\mathrm{ch}}),\qquad
\tau_j^{\mathsf T}P_j=P_j s_j^{\mathsf T}\quad(j\in I_{\mathrm{tw}}).
```

Then the following equality holds in $`V`$:

```math
\left(\prod_{j\in J}\psi_j^{-1}(\det s_j)\right)\rho_{O,\pi}\bigl((s_j)_{j\in I_{\mathrm{ch}}}\bigr)y=\pi(k)y.
```

## Proof

Set $`S=\mathrm{diag}_{u_O}((s_j)_{j\in I_{\mathrm{ch}}},1)`$, the [first-block homomorphism](../definitions/grh_first_block_hom.md) for the injection $`u_O`$. Thus $`S_j`$ acts by $`s_j`$ on the coordinates indexed by $`u_O`$ and by the identity on the complementary coordinates for $`j\in I_{\mathrm{ch}}`$, and $`S_j=1`$ for $`j\in I_{\mathrm{tw}}`$. The places in the auxiliary pair are apart: they are distinct and no place in the family is the conjugate of any place in the family. The family is finite, so the [chosen lift](../definitions/grh_lift_residue.md) $`\ell=\widetilde S_{\mathbf w}\in K_0`$ of $`S`$ is defined. By [the reduction of the chosen residue lift](grh_reduce_family_lift_residue.md), its reduction is $`S`$. Set $`d=\ell^{-1}k`$ and $`x=S^{-1}\tau`$. Since reduction is a group homomorphism, $`\mathrm{red}_{\mathbf w}(d)=x`$.

For $`j\in I_{\mathrm{ch}}`$, the extended matrix intertwining the coordinate inclusion gives $`S_j P_j=P_j s_j`$. Consequently

```math
x_j P_j=S_j^{-1}\tau_j P_j=S_j^{-1}P_j s_j=P_j.
```

This is the chosen-place stabilizer condition by the description of the stabilizer of a matrix's indexed column family. For $`j\in I_{\mathrm{tw}}`$, we have $`x_j=\tau_j`$. Transposing the hypothesis gives $`P_j^{\mathsf T}\tau_j=s_j P_j^{\mathsf T}`$. If $`b\notin u_O(r)`$, column $`b`$ of $`P_j^{\mathsf T}`$ is zero. The $`(a,b)`$ entry of the left side is $`(\tau_j)_{u_O(a),b}`$, so these entries vanish for all $`a\in r`$. This is the twist-place condition by the entrywise characterization of the range parabolic subgroup. Moreover, $`P_j^{\mathsf T} P_j=1`$ because the columns of $`P_j`$ are distinct standard basis vectors. Right multiplication by $`P_j`$ therefore gives $`x_j[u_O,u_O]=P_j^{\mathsf T}\tau_j P_j=s_j`$.

We have shown that $`x\in H`$. [The action on the level space through reduction](grh_level_space_level_of_apply.md), applied to $`d`$ and $`x`$, now gives

```math
\pi(d)y=\chi(x)y=\left(\prod_{j\in I_{\mathrm{tw}}}\psi_j^{-1}(\det s_j)\right)y.
```

Since $`k=\ell d`$, multiplicativity of $`\pi`$ and complex linearity of $`\pi(\ell)`$ give

```math
\pi(k)y=\left(\prod_{j\in I_{\mathrm{tw}}}\psi_j^{-1}(\det s_j)\right)\pi(\ell)y.
```

By the definitions of $`\rho_{O,\pi}`$ and of the [representation on a level space](../definitions/grh_level_rep.md), the underlying vector of $`\rho_{O,\pi}((s_j)_{j\in I_{\mathrm{ch}}})y`$ is

```math
\left(\prod_{j\in I_{\mathrm{ch}}}\psi_j(\det s_j)\right)\pi(\ell)y.
```

Each $`s_j`$ is invertible, so $`\det s_j\in F_j^\times`$ and $`\psi_j(\det s_j)\ne 0`$ by multiplicativity on units. Multiplying the last formula by $`\prod_{j\in J}\psi_j^{-1}(\det s_j)`$ cancels the chosen-place factors and leaves exactly the twist-place product in the formula for $`\pi(k)y`$. All products over empty index sets have value $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/SiegelWeil/AuxPairVanishing.lean#L37-L49)

```lean
/-- Let k ∈ K₀ have reductions τ_j with ι×ι block s_j and ι-columns (at M), ι-rows (at Q) zero
outside that block. On y of the pair's level and character, π(k)y is ∏_j ψ_j⁻¹(det s_j)
times `AuxPair.chosenGLRep` of (s_j)_{j∈M} applied to y. -/
lemma AuxPair.smul_chosenGLRep_eq {V} [AddCommGroup V] [Module ℂ V] {π :
  Representation ℂ _ V} y {k τ} (s : ∀ _, GL r _) (e : reduceFamily O.placeAt k = τ) (H : ∀ j,
  cond j.isLeft (τ j).1 (τ j).1ᵀ * inclMatrix _ O.incl = inclMatrix _ O.incl * cond
  j.isLeft (s j).1 (s j).1ᵀ) : (∏ j, (O.ψ _)⁻¹ (s j).1.det) • (O.chosenGLRep π (s <| .inl ·) y).1 =
  π k y := set_option backward.isDefEq.respectTransparency false in (smul_smul ..).trans (by
  let S := firstBlockHom _ O.incl (s <| .inl ·)
  have := by simpa [entrywise] using (H <| .inr ·)
  have T j : S (.inr j) = 1 := rfl
  simpa [*, MulChar.inv_apply_eq_inv', submatrix, MulChar.apply_eq_zero_iff] using! congr(π
    (liftResidue S) $(levelSpace_levelOf_apply y.2 ((liftResidue S)⁻¹ * k) ⟨S⁻¹ * τ,
    Sum.rec (by simpa [↓mem_stabilizer_col_iff, S, firstBlockHom, -inclMatrix,
    inv_mul_eq_iff_eq_mul_of_invertible] using (H <| .inl ·)) (by simp +contextual
    [mem_rangeParabolic_iff, *, eq_comm])⟩ (by simp [reduceFamily_liftResidue, e]))).symm)
```
