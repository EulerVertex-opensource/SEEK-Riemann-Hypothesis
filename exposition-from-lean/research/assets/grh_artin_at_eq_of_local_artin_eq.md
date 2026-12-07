---
type: lemma
title: "Local Artin symbol at any place over w determines the corresponding Artin map value in the abelianisation of Γ"
status: draft
source:
  kind: note
depends_on: [lib_local_reciprocity_functoriality, grh_local_artin_adele_norm]
uses_definitions: [grh_local_artin, grh_artin_at, grh_place_over]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "IsPlaceOver.artinAt_eq_of_localArtin_eq"
  module: "Lib.ClassField.Local.ArtinMapAtPlace"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Local/ArtinMapAtPlace.lean"
  lines: "163-170"
  statement_hash: "650b59db6c3a"
  proof_hash: "6df4be50e4e9"
---

## Statement

Let $`K`$ be a number field and $`\Omega`$ a fixed algebraic closure of $`\mathbb Q`$, with $`K`$ embedded in $`\Omega`$ through the algebra structure. Let $`\Gamma`$ be a profinite group acting on $`\Omega`$ as the Galois group of $`\Omega/K`$, with open stabilisers. Let $`w`$ be a finite place of $`K`$. Let $`A`$ be a valuation subring of $`\Omega`$ lying over $`w`$, meaning that for every integer $`a`$ of $`K`$, $`\lvert a\rvert_A<1`$ if and only if $`a`$ lies in $`w`$. Write $`D_A`$ for the decomposition group of $`A`$, the stabiliser of $`A`$ in $`\Gamma`$. Let $`x\in K_w^\times`$, where $`K_w`$ is the completion of $`K`$ at $`w`$. Let $`g\in D_A`$. Suppose the [local Artin map](../definitions/grh_local_artin.md) $`\mathrm{Art}_{K_w,A}`$ at $`A`$ sends $`x`$ to the class of $`g`$ in the topological abelianisation $`D_A^{\mathrm{ab}}`$ of $`D_A`$. Then the [Artin map](../definitions/grh_artin_at.md) $`\mathrm{Art}_w`$ for $`\Gamma`$ sends $`x`$ to the class of $`g`$, viewed as an element of $`\Gamma`$, in $`\Gamma^{\mathrm{ab}}=\Gamma/\overline{[\Gamma,\Gamma]}`$, the topological abelianisation of $`\Gamma`$.

## Proof

The [functoriality of the local reciprocity map](../library/serre_local_fields/assets/lib_local_reciprocity_functoriality.md) under conjugation is what makes $`\mathrm{Art}_w`$ independent of the choice of the valuation subring above $`w`$; in this project it is available as [the norm compatibility of local Artin maps](grh_local_artin_adele_norm.md), which we apply to pass from the given $`A`$ to the [chosen valuation subring](../definitions/grh_place_over.md) $`A_w`$ used in the definition of $`\mathrm{Art}_w`$.

Both $`A_w`$ (by its choice) and $`A`$ lie over $`w`$, so by Galois transitivity there is $`t\in\Gamma`$ with $`tA_w=A`$. Apply the norm compatibility with $`\Gamma'=\Gamma`$, $`k=K`$ with the identity structure map, $`j(z)=t\cdot z`$, and $`\psi\colon\Gamma\to\Gamma`$ given by $`\gamma\mapsto t^{-1}\gamma t`$. The equivariance identity $`t\cdot(t^{-1}\gamma t\cdot z)=\gamma\cdot(t\cdot z)`$ holds for every $`\gamma\in\Gamma`$ and $`z\in\Omega`$, and $`t`$ fixes $`K`$. The place below $`w`$ is $`w`$, the pulled-back subring is $`j^{-1}(A)=t^{-1}A=A_w`$, and the local norm $`K_w^\times\to K_w^\times`$ is the identity, because the norm of the finite adele ring of $`K`$ over itself is the identity. The first assertion of the cited result turns $`\mathrm{Art}_{K_w,A}(x)=[g]`$ into $`\mathrm{Art}_{K_w,A_w}(x)=[t^{-1}gt]`$ in $`D_{A_w}^{\mathrm{ab}}`$. By [definition](../definitions/grh_artin_at.md), $`\mathrm{Art}_w(x)`$ is the class of $`t^{-1}gt`$ in $`\Gamma^{\mathrm{ab}}`$, which is the class of $`g`$ because $`\Gamma^{\mathrm{ab}}`$ is abelian.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Local/ArtinMapAtPlace.lean#L163-L170)

```lean
/-- For A lying over w, if the local Artin symbol of x is the class of g in the abelianised
decomposition group of A, then `artinAt` sends x to the class of g in the abelianisation of Γ. -/
lemma artinAt_eq_of_localArtin_eq {x} {g : decompGroup Γ A} (hg : localArtin Γ A w x = g) :
  artinAt Γ w x = g := by
  choose t e using h.exists_smul Γ w.isPlaceOver_placeOver
  rw! [artinAt, ← e, smul_eq_comap]
  exact .trans (by exact congrArg _ (.trans (congrArg _ (Units.ext (by
    simpa [finAdeleIncl] using! congr($(adeleNorm_finAdeleIncl K K (locIdele w x)) w).symm)))
    ((h.localArtin_adeleNorm
    (MulAut.conj t).toMonoidHom _ (by simp [mul_smul])).1 hg))) (mul_inv_cancel_comm ↑t _)
```
