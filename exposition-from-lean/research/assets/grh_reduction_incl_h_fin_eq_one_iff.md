---
type: lemma
title: "Identity reduction before and after the lattice-basis inclusion"
status: draft
source:
  kind: note
depends_on: [grh_incl_h_fin_mem_lat_stabilizer, grh_forall_incl_h_fin_sub_one_iff, grh_reduce_at_eq_zero]
uses_definitions: [grh_incl_h_fin, grh_middle_base_change, grh_filling_reduction, grh_reduce_at]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.reduction_inclHFin_eq_one_iff"
  module: "New.Filling.LatticeChart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LatticeChart.lean"
  lines: "67-72"
  statement_hash: "60027e7e27ee"
  proof_hash: "ff9d7806171a"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Fix a filling datum $`S`$ over $`E`$ of shape $`\mathfrak s`$. Write $`A=\mathbb A_{E,f}`$ for the finite adele ring, $`\widehat{\mathcal O}_E`$ for its everywhere integral subring, and $`I_{\mathrm{Bessel}}=\{0,\dots,\varrho-1\}\sqcup(\kappa\sqcup\{*\})\sqcup\{0,\dots,\varrho-1\}`$ for the full lattice-basis index set. An element $`h`$ of the finite adelic unitary group of the identity form on $`A^\kappa`$ is viewed in $`G^{\mathrm{lat}}_f`$ through the [finite adelic inclusion](../definitions/grh_incl_h_fin.md), which acts on the $`\kappa`$-summand and fixes the complementary basis vectors in the standard basis, with the result expressed in the lattice basis. Let $`K^{\mathrm{lat}}`$ be the lattice stabilizer, the subgroup of $`G^{\mathrm{lat}}_f`$ consisting of matrices in $`\mathrm{GL}_{I_{\mathrm{Bessel}}}(\widehat{\mathcal O}_E)`$ in that basis.

Take $`h\in G_f(E,\kappa)=\{g\in\mathrm{GL}_\kappa(A):g^*g=I_\kappa\}`$ and assume that its image in $`G^{\mathrm{lat}}_f`$ lies in $`K^{\mathrm{lat}}`$. For every $`i\in\{0,1\}`$ and every $`w\in\mathcal P_i`$, the $`(i,w)`$ component $`\mathrm{red}(h)_{i,w}`$ of the reduction of the image of $`h`$ is the identity in $`\mathrm{GL}_{I_{\mathrm{Bessel}}}(k_w)`$ if and only if the reduction $`\mathrm{red}_w(h)`$ is the identity in $`\mathrm{GL}_\kappa(k_w)`$. Both reductions are entrywise, and the stabilizer hypothesis supplies the membership $`h\in K_0(E,\kappa)=G_f(E,\kappa)\cap\mathrm{GL}_\kappa(\widehat{\mathcal O}_E)`$ needed for the latter reduction.

## Proof

Fix $`i`$ and $`w`$ as in the statement. Write $`v_w`$ for the multiplicative valuation on the completion $`E_w`$ and $`\mathcal O_w`$ for its valuation ring. By the [lattice stabilizer criterion for the finite adelic unitary embedding](grh_incl_h_fin_mem_lat_stabilizer.md), the stabilizer hypothesis puts $`h`$ in the congruence subgroup defined using the $`\widehat{\mathcal O}_E`$-span of $`\bar\pi`$ and the selected row $`k_0`$. Membership in that subgroup includes membership in $`\mathrm{GL}_\kappa(\widehat{\mathcal O}_E)`$, so $`h\in K_0(E,\kappa)`$.

By the entrywise criterion for a matrix to map to the identity and the description of the kernel of reduction at a place, an integral invertible matrix reduces to the identity at $`w`$ exactly when each entry of its difference from the identity has $`w`$-component of valuation strictly less than $`1`$. Let $`p=\bar\pi`$, and write $`a\mapsto a^\star`$ for the involution induced by CM conjugation on adeles and finite places. Put $`B=B^{\mathrm{lat}}(p)^{-1}|_{X_0}`$, the [middle base-change matrix](../definitions/grh_middle_base_change.md), and $`D=\mathrm{diag}_{k_0}((p^{-1})^\star)`$, the diagonal scaling at $`k_0`$. Applying the [entrywise predicates for the finite adelic lattice embedding](grh_forall_incl_h_fin_sub_one_iff.md) with the predicate $`x\mapsto v_w(x_w)<1`$, which holds at zero, shows that the reduction of the image of $`h`$ is the identity exactly when every entry of $`B(h-I_\kappa)D`$ has $`w`$-component of valuation strictly less than $`1`$.

The residue-field cardinality at $`w`$ is $`g_i`$, and $`g_i\neq N`$; both are requirements of the filling datum. The conjugate place $`w^\star`$ has the same residue-field cardinality by invariance of the norm of a finite place under complex conjugation. At each of $`w`$ and $`w^\star`$, the alternative in the filling requirement $`v_w(\bar\pi_w)=1\lor(q_w=N\land v_{w^\star}(\bar\pi_{w^\star})=1)`$ that requires residue-field cardinality $`N`$ is therefore impossible. Thus $`v_w(p_w)=v_{w^\star}(p_{w^\star})=1`$. The adelic involution sends the component at $`w^\star`$ to the component at $`w`$ via the local conjugation map, which preserves valuation by invariance of the valuation under complex conjugation. It follows that both $`p_w`$ and $`(p^\star)_w`$ are units of $`\mathcal O_w`$. Evaluation commutes with inversion on adelic units by the description of the components of an inverse finite idele, and conjugation also commutes with inversion.

By the definitions of the middle base change and of $`\mathrm{diag}_{k_0}`$, the top $`\kappa`$-by-$`\kappa`$ block of $`B`$ is the diagonal matrix with entry $`p^\star`$ at $`k_0`$ and $`1`$ elsewhere. Its extra row has the single possibly nonzero entry $`-p^{-1}`$ in column $`k_0`$. Consequently $`B_w`$ has entries in $`\mathcal O_w`$, $`D_w`$ is invertible over $`\mathcal O_w`$, and the top block of $`B_w`$ is $`D_w^{-1}`$. Set $`M=h_w-I_\kappa`$, which has entries in $`\mathcal O_w`$. If $`M`$ reduces to zero, then $`B_w M D_w`$ reduces to zero because all three matrices are integral. Conversely, if $`B_w M D_w`$ reduces to zero, then its top block $`D_w^{-1} M D_w`$ reduces to zero. The reductions of $`D_w`$ and $`D_w^{-1}`$ are inverse matrices, so multiplying the reduced top block by them on the left and right, respectively, shows that $`M`$ reduces to zero. Since reduction to zero for a local integral entry is equivalent to valuation strictly less than $`1`$, this gives the required equivalence.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LatticeChart.lean#L67-L72)

```lean
lemma reduction_inclHFin_eq_one_iff h i w : S.reduction ⟨_, h⟩ i w = 1 ↔
  Kf.reduceAt w ⟨k, (S.inclHFin_mem_latStabilizer.1 h).1⟩ = 1 := by
  repeat erw [intGL.map_eq_one]
  simp_rw [reduceAt_eq_zero]
  erw [S.forall_inclHFin_sub_one_iff fun x ↦ Valued.v (x w) < 1] <;> simp [S.chosenPlaces_q i,
    (N_split ..).resolve_right, v_inv, apply_ite, ite_apply, -Matrix.one_apply]; tauto
```
