---
type: lemma
title: "Local primitivity wherever the adelic lift is nonzero"
status: draft
source:
  kind: note
depends_on: [grh_modulus_residue_reduction]
uses_definitions: [grh_modulus_lift_fn, grh_loc_int_2, grh_modulus_places, grh_modulus_residue]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isPrimitiveMatrix_of_liftFn_ne_zero"
  module: "Lib.Weil.DualPair.ModularDataDecay"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/ModularDataDecay.lean"
  lines: "39-47"
  statement_hash: "d7a292169fec"
  proof_hash: "01b6d1748389"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak m`$ be a nonzero ideal of $`\mathcal O_E`$ such that no finite place and its complex conjugate both divide $`\mathfrak m`$. Let $`N,N'`$ be finite index sets, let $`\iota`$ be an arbitrary index set, and fix an $`N'\times N`$ matrix $`e=(e_{ab})`$ with entries in $`\iota`$ and a function $`\Psi\colon(\iota\to\mathcal O_E/\mathfrak m)\to\mathbb C`$. Assume that for every $`y\colon\iota\to\mathcal O_E/\mathfrak m`$ with $`\Psi(y)\ne0`$, the matrix $`(y(e_{ab}))`$ has a left inverse over $`\mathcal O_E/\mathfrak m`$.

Write $`P=\mathrm{places}(\mathfrak m)=\{v\text{ a finite place of }E\mid\mathfrak m\subseteq v\}`$, the set of finite places dividing $`\mathfrak m`$, and let $`1_P`$ be the finite adele with component $`1`$ on $`P`$ and $`0`$ elsewhere. The [inflation](../definitions/grh_modulus_lift_fn.md) $`\mathrm{infl}_{\mathfrak m}(\Psi)`$ at $`x\colon\iota\to\mathbb A_{E,f}`$ is zero unless every $`1_Px(j)`$ lies in the ring $`\widehat{\mathcal O}_E`$ of integral finite adeles. When they all do, its value is $`\Psi(j\mapsto\mathrm{red}_{\mathfrak m}(1_Px(j)))`$, where $`\mathrm{red}_{\mathfrak m}`$ is the chosen reduction map of $`\mathfrak m`$.

For every finite place $`w\in P`$ and every $`x\colon\iota\to\mathbb A_{E,f}`$ with $`\mathrm{infl}_{\mathfrak m}(\Psi)(x)\ne0`$, the matrix $`X=(x(e_{ab})_w)`$ over the completion $`E_w`$ is primitive relative to its valuation ring $`\mathcal O_w`$. That is, all entries of $`X`$ lie in $`\mathcal O_w`$, and there exists an $`N\times N'`$ matrix $`B`$ with entries in $`\mathcal O_w`$ such that $`BX=I_N`$.

## Proof

Since $`\mathrm{infl}_{\mathfrak m}(\Psi)(x)\ne0`$, the definition of the inflation implies that $`1_Px(j)\in\widehat{\mathcal O}_E`$ for all $`j\in\iota`$ and $`\Psi(y)\ne0`$ for $`y(j)=\mathrm{red}_{\mathfrak m}(1_Px(j))`$, so $`(y(e_{ab}))`$ has a left inverse $`L`$ over $`\mathcal O_E/\mathfrak m`$ satisfying $`L(y(e_{ab}))=I_N`$. Because $`w\in P`$, the idempotent $`1_P`$ has $`w`$-component $`(1_P)_w=1`$, so $`(1_Px(j))_w=(1_P)_wx(j)_w=x(j)_w`$ for all $`j`$; as $`1_Px(j)\in\widehat{\mathcal O}_E`$, this gives $`x(j)_w\in\mathcal O_w`$ for all $`j`$, and hence $`X`$ is integral over $`\mathcal O_w`$. Moreover, since $`w\in P`$ and each cutoff entry $`1_Px(e_{ab})`$ lies in $`\widehat{\mathcal O}_E`$, the [compatibility of modulus reduction with reduction](grh_modulus_residue_reduction.md) at $`w`$ applies to $`1_Px(e_{ab})`$ and shows that the [residue map](../definitions/grh_modulus_residue.md) $`\mathrm{red}^{\mathfrak m}_w\colon\mathcal O_E/\mathfrak m\to k_w`$ sends $`y(e_{ab})=\mathrm{red}_{\mathfrak m}(1_Px(e_{ab}))`$ to the residue of $`(1_Px(e_{ab}))_w=x(e_{ab})_w`$ in $`k_w`$. Applying the ring homomorphism $`\mathrm{red}^{\mathfrak m}_w`$ entrywise to $`L(y(e_{ab}))=I_N`$ therefore gives a left inverse over $`k_w`$ for the reduction of $`X`$ modulo $`w`$. Lifting it to a matrix $`B'`$ over $`\mathcal O_w`$, the square matrix $`B'X`$ reduces to $`I_N`$, so it is invertible over the local ring $`\mathcal O_w`$, and $`B=(B'X)^{-1}B'`$ satisfies $`BX=I_N`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/ModularDataDecay.lean#L39-L47)

```lean
/-- Suppose Ψ(y) ≠ 0 forces the matrix of entries of y arranged by e to have a left inverse
modulo 𝔪. Then wherever the adelic lift of Ψ is nonzero, the matrix so arranged is primitive
over O_w at each w dividing 𝔪. -/
lemma isPrimitiveMatrix_of_liftFn_ne_zero {ι Ψ} (e : Matrix n' n ι) (l : ∀ y, Ψ y ≠ 0 →
  HasLeftInv (e.map y)) ⦃w x⦄ (o : w ∈ 𝔪.places) (h : 𝔪.liftFn Ψ x ≠ 0) :
  IsPrimitiveMatrix (LocInt w).1 ((e.map x).map (evalAt w)) := ((dite_ne_right_iff.1 h).imp
  fun _ ↦ l _).elim fun i ⟨L, l⟩ ↦ ⟨by solve_by_elim [idem_mul_mem_Ô.1], _, .symm
  ⟨by simpa [o] using! Matrix.map_mul.symm.trans congr(Matrix.map $((Matrix.mul_assoc ..).trans
        (isUnit_of_mapMatrix (residue _) (M :=
  L.map (surjInv residue_surjective ∘ modulusResidue _ o) * e.map
  fun j ↦ ⟨_, mem_Ô.1 (i j) w⟩) (by simpa [comp_def, surjInv_eq] using! congr(IsUnit (Matrix.map $l
  (modulusResidue _ o))))).val_inv_mul) (LocInt w).subtype), by simp [IsIntMatrix]⟩⟩
```
