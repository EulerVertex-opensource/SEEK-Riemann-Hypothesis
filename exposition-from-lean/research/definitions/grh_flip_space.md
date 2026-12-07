---
type: definition
title: "Opposite Hermitian space with its adelic point"
status: draft
depends_on: [grh_space_2, grh_flip_idele, grh_norm_neg_one, grh_std_form_2, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "flipSpace"
  module: "Lib.Weil.DualPair.Flip"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/Flip.lean"
  lines: "60-63"
  statement_hash: "36477138f30e"
  proof_hash: "d7c61f076d0a"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Let $`a`$ be a finite index set, let $`t\colon a\to\mathbb Z^\times=\{1,-1\}`$, and let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md) of sign pattern $`t`$. Thus $`J`$ is an $`a\times a`$ matrix over $`E`$, $`x\in\mathrm{GL}_a(\mathbb A_E)`$, and $`x^*J_{\mathbb A}x=J_{t,\mathbb A}`$. Here $`J_{\mathbb A}`$ is the entrywise image of $`J`$ in the adeles using the chosen embeddings at infinity and the canonical map to the finite adeles. The superscript $`*`$ denotes conjugate transpose. The [standard form](grh_std_form_2.md) $`J_{t,\mathbb A}`$ is $`\mathrm{diag}(t)`$ at every infinite place and the identity matrix on the finite part.

Let $`\alpha\in\mathbb A_{E,f}^\times`$ be the finite idele in the Weil datum, and let $`\varepsilon`$ be the [chosen unit of norm](grh_norm_neg_one.md) $`-1`$ of the subring of finite adeles integral at every finite place. Viewed in $`\mathbb A_{E,f}^\times`$, it satisfies $`\overline\varepsilon\varepsilon=-1`$. Write $`u`$ for the idele with component $`1`$ at every infinite place and finite component $`\overline\varepsilon\,\overline\alpha\,\alpha^{-1}`$. Equivalently, $`u=\overline{\mathfrak f_{\varepsilon,1}}`$, the conjugate of the [flip idele](grh_flip_idele.md), where conjugation is complex conjugation at infinity and the involution induced by CM conjugation on the finite adeles.

We write $`V^-`$ for the opposite Hermitian space of $`V`$, the space of sign pattern $`-t`$, with $`(-t)(i)=-t(i)`$ for each $`i\in a`$. Its matrix is $`-J`$ and its adelic point is $`x'=(u1_a)x`$, with $`u1_a`$ the invertible scalar matrix and $`1_a`$ the identity matrix. Its Gram condition is the identity

```math
(x')^*(-J)_{\mathbb A}x'=-\overline u u\,J_{t,\mathbb A}=J_{-t,\mathbb A}.
```

Indeed, $`\overline u u`$ is $`1`$ at infinity and $`-1`$ on the finite part, since the factors involving $`\alpha`$ cancel and $`\overline\varepsilon\varepsilon=-1`$. Thus the new Gram matrix has diagonal $`-t`$ at every infinite place and is the identity on the finite part.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/Flip.lean#L60-L63)

```lean
/-- The opposite space of V = (J, x): matrix −J, opposite signs, point x scaled by the idele (1,
c̄ᾱ/α), c the fixed finite idele with c̄c = −1. -/
@[simps -isSimp] noncomputable def flipSpace : Space E _ (-t) := ⟨-V.J, .scalar _
  (star (flipIdele Weil.normNegOne 1)) * V.x, by simp [Matrix.map_neg, V.gram_point, stdForm,
            ← smul_eq_diagonal_mul, ← diagonal_smul]; grind [star_normNegOne_mul_self, star_mul,
  star_one, α.mul_inv]⟩
```
