---
type: definition
title: "Weil data on a CM number field"
status: draft
depends_on: [grh_stably_unram, grh_splitting_char]
uses_definitions: [grh_af]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "WeilData"
  module: "Lib.General.NumberTheory.UpsilonValues"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/UpsilonValues.lean"
  lines: "30-37"
  statement_hash: "63db1e4d4b1f"
  proof_hash: "f7a7c4d2afa1"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, given by a choice of complex embedding $`\Phi_w:E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$. Write $`\mathbb A_{E,f}`$ for the finite adele ring, $`\mathbb A_E^\times`$ for the idele group, and $`\widehat{\mathcal O}_E`$ for the subring of finite adeles integral at every finite place. A Weil datum on $`E`$, denoted $`\mathcal W_E`$, consists of the following data and conditions.

- The field $`E`$ contains a primitive root of unity of order $`5040=7!`$.
- A [splitting character](grh_splitting_char.md) $`\upsilon:\mathbb A_E^\times\to\mathrm U(1)`$ is a continuous group homomorphism trivial on the principal ideles. For every idele $`x`$, it satisfies $`\upsilon(\bar x)=\upsilon(x)^{-1}`$. For every idele $`x`$ whose finite part lies in $`\widehat{\mathcal O}_E^\times`$, it satisfies

  $`\displaystyle \upsilon(x)=\prod_{w\,\mathrm{infinite}}\frac{x_w}{|x_w|},`$

  where $`x_w\in\mathbb C^\times`$ is the infinite component at $`w`$.
- An element $`j\in E`$ satisfies $`\bar j=-j`$ and $`\mathrm{Im}\Phi_w(j)>0`$ for every infinite place $`w`$. In particular, $`j\ne 0`$.
- A finite idele $`\alpha\in\mathbb A_{E,f}^\times`$ satisfies, at every finite place $`w`$,

  $`\displaystyle v_w\bigl((j\alpha\bar\alpha)_w\bigr)=\mathrm{exp}(m_w),`$

  where $`j`$ is embedded diagonally, $`m_w`$ is the exponent of the prime ideal corresponding to $`w`$ in the different of $`E/\mathbb Q`$, and $`v_w`$ is the multiplicative valuation on $`E_w`$. Here $`\mathrm{exp}(n)`$ denotes the value corresponding to $`n`$ in the multiplicative copy of $`\mathbb Z`$, with a uniformizer having value $`\mathrm{exp}(-1)`$.
- The element $`(1-j^{-1})/2`$ is integral over $`\mathbb Z`$.
- For every finite place $`w`$ fixed by complex conjugation, $`\upsilon`$ takes the value $`-1`$ on the idele whose component at $`w`$ is the chosen uniformizer of $`E_w`$ and whose components at all other places are $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/UpsilonValues.lean#L30-L37)

```lean
/-- Weil data on a stably unramified E: ȷ = −ȷ̄ in E with Im τȷ > 0 and (1 − ȷ⁻¹)/2 integral, a
finite idele α making Ô self-dual for ψ_f(ȷαᾱzu), and a splitting character υ equal to −1 at
uniformisers of places w = w̄. -/
class WeilData extends StablyUnram E, SplittingChar E where
  j : E
  star_j : star j = -j
  im_pos w : 0 < (Φ w j).im
  α : (𝔸f E)ˣ
  self_dual w : v ((j * α.1 * star ↑α) w) = .exp (multiplicity w.1 (differentIdeal ℤ _))
  isIntegral_traceOne : IsIntegral ℤ ((1 - j⁻¹) / 2)
  υ_inert w : star w = w → υ.atUnif w = -1
```
