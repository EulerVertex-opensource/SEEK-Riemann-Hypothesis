---
type: lemma
title: "Operator-norm decay of the normalized Flensted–Jensen coefficient"
status: draft
source:
  kind: note
depends_on: [grh_sq_le_norm_det_block_diag_part, grh_norm_ds_coeff_sq_mul_det_pow_le_one]
uses_definitions: [grh_ds_coeff, grh_flensted_jensen]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "norm_dsCoeff_le_pow"
  module: "Lib.DiscreteSeries.FlenstedJensen.PsiDecay"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/PsiDecay.lean"
  lines: "52-54"
  statement_hash: "c76439e328f3"
  proof_hash: "4ddb1c59f967"
---

## Statement

Let $`I`$ be a finite index set, let $`\varepsilon\colon I\to\mathbb Z^\times=\{1,-1\}`$, and let $`l\colon I\to\mathbb Z`$ and $`h\in\mathbb R`$. Assume that $`l`$ is injective, that $`l_i+|I|-1`$ is even for every $`i\in I`$, and that $`2h\le |l_i-l_j|`$ whenever $`\varepsilon_i\ne\varepsilon_j`$. For every $`c\in\mathbb N`$ with $`c\le h`$ under the natural embedding into $`\mathbb R`$, and every $`g\in U(J)`$, where $`J=\mathrm{diag}(\varepsilon)`$ and $`U(J)=\{g\in\mathrm{GL}_I(\mathbb C):g^*Jg=J\}`$, assume that $`I`$ is nonempty. Then

```math
|\psi_\lambda(g)|\le \left(\frac{2}{\|g\|_{2\to2}}\right)^c.
```

Here $`\lambda=l/2`$ and $`\psi_\lambda(g)=\mathrm{FJ}_\lambda(A,A^{-1}g)`$ is the [normalized Flensted–Jensen coefficient](../definitions/grh_ds_coeff.md), where $`\mathrm{FJ}_\lambda`$ is the [normalized Flensted–Jensen integral](../definitions/grh_flensted_jensen.md) and $`A=\mathrm{pr}_{\mathfrak k_{\mathbb C}}(g)`$ is the block-diagonal part of $`g`$, obtained by keeping $`g_{ij}`$ when $`\varepsilon_i=\varepsilon_j`$ and replacing every other entry by zero. The norm $`\|g\|_{2\to2}`$ is the operator norm on $`\mathbb C^I`$ with its Euclidean norm.

## Proof

Set $`s=\|g\|_{2\to2}`$, $`D=|\det A|`$, and $`x=|\psi_\lambda(g)|`$. Since $`I`$ is nonempty, there is a coordinate unit vector $`e_i`$ in $`\mathbb C^I`$. Invertibility gives $`ge_i\ne0`$, so $`s\ge\|ge_i\|_2>0`$. The [determinant bound for the sign-block diagonal part](grh_sq_le_norm_det_block_diag_part.md) gives

```math
0<\left(\frac{s}{2}\right)^2\le D.
```

In particular, $`A`$ is invertible. Taking the $`c`$th power preserves this inequality because the bases are nonnegative and $`c`$ is a natural number. This also holds for $`c=0`$, when both powers equal $`1`$. Multiplying by $`x^2\ge0`$ and applying the [determinant decay of the Flensted–Jensen coefficient](grh_norm_ds_coeff_sq_mul_det_pow_le_one.md) with the given gap and the hypothesis $`c\le h`$ yields

```math
x^2\left(\frac{s}{2}\right)^{2c}\le x^2D^c\le1.
```

Dividing by the positive factor $`(s/2)^{2c}`$ gives $`x^2\le (2/s)^{2c}`$. Both $`x`$ and $`(2/s)^c`$ are nonnegative, and squaring is strictly increasing on the nonnegative reals. Hence $`x\le (2/s)^c`$, as claimed.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/PsiDecay.lean#L52-L54)

```lean
/-- For a parameter l = 2λ of gap h, a natural number c ≤ h and g in U(diag ε): |ψ_λ(g)| ≤
(2/‖g‖)^c, with the operator norm. -/
lemma norm_dsCoeff_le_pow [Nonempty n] : ‖l.dsCoeff g‖ ≤ (2 / ‖g.1.1‖) ^ c := by grw [← sq_le_sq₀,
          pow_right_comm, ← inv_div, inv_pow, sq_le_norm_det_blockDiagPart] <;> simp [field,
  norm_dsCoeff_sq_mul_det_pow_le_one hg hc]
```
