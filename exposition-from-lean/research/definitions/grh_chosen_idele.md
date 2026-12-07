---
type: definition
title: "The chosen finite idele attached to the conjugate of πG"
status: draft
depends_on: [grh_modulus_generator, grh_pi_g_bar, grh_is_chosen]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.chosenIdele"
  module: "New.Trace.GoodIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodIdempotent.lean"
  lines: "54-55"
  statement_hash: "710a72cf6ba0"
  proof_hash: "0a707d5c616f"
---

## Statement

Let $`P`$ be a parameter record and $`D`$ an admissible data record for $`P`$. Let $`K`$ be the imaginary quadratic field of $`P`$, let $`E`$ be the field attached to $`P`$ at the tower exponent of $`D`$, and put $`R=\mathcal O_E`$. Let $`a=\overline{\pi_G}`$ be the [complex conjugate of the image](grh_pi_g_bar.md) of $`\pi_G\in\mathcal O_K`$ in $`R`$, and put $`I=(a)\subseteq R`$. Write $`\mathfrak p_w`$ for the nonzero prime ideal corresponding to a finite place $`w`$ of $`E`$, and $`\bar w`$ for its conjugate. The modulus $`\mathfrak m`$ used below has ideal $`I`$, and it is required that $`I\ne(0)`$ and that for every finite place $`w`$, $`I\subseteq\mathfrak p_w`$ implies $`I\nsubseteq\mathfrak p_{\bar w}`$. The nonzero condition follows from $`\pi_G\overline{\pi_G}=g_0g_1`$ and the primality of both factors. The conjugate-place condition holds because the conjugate of a [chosen place](grh_is_chosen.md) [is not chosen](../assets/grh_not_star.md), since $`I\subseteq\mathfrak p_w`$ is equivalent to $`a\in\mathfrak p_w`$.

Let $`\widehat R`$ be the subring of the finite adele ring $`\mathbb A_{E,f}`$ consisting of adeles integral at every finite place. We write $`\varpi_{\bar G}`$ for the unit $`t\in\mathbb A_{E,f}^{\times}`$ given by the [idele generator](grh_modulus_generator.md) $`t_{\mathfrak m}`$ of this modulus. Specifically, reduction modulo a nonzero ideal and its finite idelic generator first supplies a chosen reduction map $`\rho:\widehat R\to R/I`$ extending the quotient map on diagonally embedded elements of $`R`$, with $`\ker\rho=I\widehat R`$. For that chosen $`\rho`$, the idele generator $`t=t_{\mathfrak m}`$ is the idele witness from the same existence statement. Its underlying adele lies in $`\widehat R`$, and $`t_w=1`$ at every finite place with $`I\nsubseteq\mathfrak p_w`$. For every $`x\in\widehat R`$, $`\rho(x)=0`$ if and only if $`t^{-1}x\in\widehat R`$, so $`t\widehat R=I\widehat R`$. At every finite place $`w`$, the additive order of $`t_w`$, normalized to give a local uniformizer order $`1`$, is the multiplicity of $`\mathfrak p_w`$ in $`I`$. Finally, for every $`y\in\mathbb A_{E,f}`$, the condition $`cy\in\widehat R`$ for every $`c\in I`$ is equivalent to $`ty\in\widehat R`$, with $`c`$ acting through the diagonal embedding.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodIdempotent.lean#L54-L55)

```lean
/-- A chosen finite idele generating the ideal of π̄₀π̄₁ = `Data.piGBar` in Ô, with component 1
at every place not dividing π̄₀π̄₁. -/
def chosenIdele :=
  Modulus.generator ⟨span {D.piGBar}, by simp, by simpa [IsChosen] using fun _ ↦ IsChosen.not_star⟩
```
