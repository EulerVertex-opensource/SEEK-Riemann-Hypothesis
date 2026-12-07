---
type: lemma
title: "Nonvanishing of an adelic coordinate matrix product under a left-inverse condition"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_a, grh_coord_matrix, grh_to_unitary, grh_space_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.mul_coordMatrix_ne_zero"
  module: "Lib.Weil.DualPair.KernelDecay"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/KernelDecay.lean"
  lines: "27-32"
  statement_hash: "0ca33db05a85"
  proof_hash: "72c996d7bf02"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Write $`\mathbb A_{E,f}`$ for its ring of finite adeles and $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$ for its [adele ring](../definitions/grh_a.md). Let $`\iota:E\to\mathbb A_E`$ be the diagonal ring map defined by these embeddings at infinity and the canonical map at the finite places. For a matrix $`Y`$, write $`Y_f`$ for its entrywise projection to the finite adeles and $`Y^*`$ for its conjugate transpose. For a ring homomorphism $`\alpha`$, write $`\alpha_*(Y)`$ for its entrywise action on $`Y`$.

Let $`n,p`$ be finite index sets and $`q`$ an arbitrary index set. Fix signs $`s:n\to\mathbb Z^\times`$ and a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) $`S=(J,x)`$ for $`E`$, $`n`$ and $`s`$. Thus $`J\in\mathrm{Mat}_{n\times n}(E)`$ and $`x\in\mathrm{GL}_n(\mathbb A_E)`$ satisfy $`x^*\iota_*(J)x=J_{s,\mathbb A}`$, where the [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Fix $`g\in G(E,s)`$, the product of the complex unitary groups for $`\mathrm{diag}(s)`$ at the infinite places and the finite adelic unitary group for the identity form. In matrix formulas, regard $`g`$ as its invertible adelic matrix via the [identification](../definitions/grh_to_unitary.md) $`G\xrightarrow{\sim}U(J_{s,\mathbb A})`$. Let $`c\in\mathrm{Mat}_{n\times q}(E)`$, let $`R`$ be a commutative ring with $`1\ne 0`$, and let $`\varphi:\mathbb A_{E,f}\to R`$ be a unital ring homomorphism.

Assume $`c\ne 0`$. Then for every $`X\in\mathrm{GL}_p(\mathbb A_E)`$ and every $`M\in\mathrm{Mat}_{p\times n}(\mathbb A_{E,f})`$, if $`\varphi_*(M)`$ has a left inverse over $`R`$, that is, there exists $`L\in\mathrm{Mat}_{n\times p}(R)`$ with $`L\varphi_*(M)=I_n`$, then
```math
X_f^*\bigl(M\,(g^{-1}x^{-1}\iota_*(c))_f\bigr)\ne 0
```
in $`\mathrm{Mat}_{p\times q}(\mathbb A_{E,f})`$. Here $`g^{-1}x^{-1}\iota_*(c)`$ is the [coordinate matrix](../definitions/grh_coord_matrix.md) $`g^{-1}\tilde c`$.

## Proof

The coordinate matrix is $`(xg)^{-1}\iota_*(c)`$; suppose the displayed product vanishes. Applying $`\varphi`$ entrywise, which preserves matrix products, and cancelling on the left the invertible matrix $`\varphi_*(X_f^*)`$, then $`\varphi_*(M)`$ by means of $`L`$, then the invertible matrix $`\varphi_*(((xg)^{-1})_f)`$, gives $`\eta_*(c)=0`$ for the unital ring homomorphism $`\eta\colon E\to R`$ obtained by composing $`\iota`$, the finite projection and $`\varphi`$. Since $`E`$ is a field and $`R\neq0`$, $`\eta`$ is injective, so $`c=0`$, a contradiction.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/KernelDecay.lean#L27-L32)

```lean
/-- Let c ≠ 0 be an n×q matrix over E, X in GL_p(𝔸), M a p×n finite adelic matrix, left
invertible after a ring map φ: 𝔸_f → R ≠ 0. Then X_f* M (g⁻¹x⁻¹c)_f ≠ 0 for g in G, x the
point of S. -/
lemma Space.mul_coordMatrix_ne_zero (hc : c ≠ 0) (X : GL p (𝔸 E)) {M : Matrix p n _} :
  HasLeftInv (M.map φ) →
  (X.1.map snd)ᴴ * (M * (S.coordMatrix g c).map snd) ≠ 0 := fun ⟨_, h⟩ e ↦ let ψ := φ.comp (.snd ..)
  hc (map_injective (ψ.comp _).injective (mul_right_injective_of_inv _ _ ((S.x * g.toUnitary).map
    ψ).3 (mul_right_injective_of_inv _ _ h (mul_right_injective_of_inv _ _ ((star X).map ψ).4 (by
         simpa [coordMatrix, ← RingHom.coe_snd, -coe_units_inv] using! congr(($e).map φ))))))
```
