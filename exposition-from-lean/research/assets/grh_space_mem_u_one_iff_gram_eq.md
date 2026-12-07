---
type: lemma
title: "Unitary membership and equality of Gram matrices over a CM field"
status: draft
source:
  kind: note
depends_on: [grh_gram_x_fin, grh_mem_u, grh_gram_inv_of_gram_eq, grh_gram_mul_of_gram_eq, grh_map_conj_transpose_mul_mul]
uses_definitions: [grh_space_2, grh_to_fin_gl, grh_space_x_fin]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Space.mem_U_one_iff_gram_eq"
  module: "Lib.LocalGL.TraceFormula.TraceComparison"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/TraceFormula/TraceComparison.lean"
  lines: "69-72"
---

## Statement

Let $`V`$ be a [Hermitian space](../definitions/grh_space_2.md) over a CM field $`E`$ with Gram matrix $`J = V.J`$. Write $`x_f = V.\mathrm{xFin} \in \mathrm{GL}_n(\mathbb{A}_f(E))`$ for the [finite-adelic projection](../definitions/grh_space_x_fin.md) of $`V.x`$. It satisfies the [finite-adelic Gram identity](../assets/grh_gram_x_fin.md) $`x_f^* J x_f = I`$. Let $`y \in \mathrm{GL}_n(\mathbb{A}_f(E))`$, $`z \in \mathrm{GL}_n(E)`$, and $`\beta \in M_n(E)`$ satisfy $`y^* \beta y = I`$ (where $`\beta`$ is embedded in $`M_n(\mathbb{A}_f(E))`$). Then

```math
x_f^{-1} \cdot \mathrm{toFinGL}(z) \cdot y \in U(I) \iff z^* J z = \beta,
```

where $`\mathrm{toFinGL}`$ is the [diagonal embedding into the finite adeles](../definitions/grh_to_fin_gl.md) and $`U(I)=\{g\in\mathrm{GL}_n(\mathbb{A}_f(E))\mid g^*g=I\}`$.

## Proof

By the [unitary membership criterion](../assets/grh_mem_u.md), $`x_f^{-1} \mathrm{toFinGL}(z) y \in U(I)`$ holds if and only if $`(x_f^{-1} \mathrm{toFinGL}(z) y)^* (x_f^{-1} \mathrm{toFinGL}(z) y) = I`$. The [Gram identity for inverses](../assets/grh_gram_inv_of_gram_eq.md) gives $`(x_f^{-1})^* x_f^{-1} = J`$ from $`x_f^* J x_f = I`$. Applying the [Gram identity for products](../assets/grh_gram_mul_of_gram_eq.md) twice gives $`y^* \mathrm{toFinGL}(z)^* J \mathrm{toFinGL}(z) y`$ for the Gram matrix of the product. Since $`y^* \beta y = I`$ and $`y`$ is invertible, cancelling $`y^*`$ on the left and $`y`$ on the right shows that this equals $`I`$ if and only if $`\mathrm{toFinGL}(z)^* J \mathrm{toFinGL}(z) = \beta`$ in $`M_n(\mathbb{A}_f(E))`$. The [entrywise transport identity](../assets/grh_map_conj_transpose_mul_mul.md) identifies the left-hand side with the entrywise image of $`z^* J z`$. By injectivity of $`E \hookrightarrow \mathbb{A}_f(E)`$, this finite-adelic equality is equivalent to $`z^* J z = \beta`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/TraceFormula/TraceComparison.lean#L69-L72)

```lean
lemma mem_U_one_iff_gram_eq {y z β} (k : y.1ᴴ * .map β (algebraMap ..) * y.1 = 1) :
  V.xFin⁻¹ * toFinGL z * y ∈ U 1 ↔ z.1ᴴ * V.J * z.1 = β := by erw [mem_U, gram_mul_of_gram_eq
  (gram_mul_of_gram_eq (gram_inv_of_gram_eq gram_xFin) rfl) rfl, ← k, y.mul_left_inj,
  (star y).mul_right_inj, ← map_conjTranspose_mul_mul] <;> simp [← ext_iff, -Matrix.map_mul]
```
