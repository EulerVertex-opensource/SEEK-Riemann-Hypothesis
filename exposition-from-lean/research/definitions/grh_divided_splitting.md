---
type: definition
title: "Divided splitting of the coordinates of an auxiliary pair"
status: draft
depends_on: [grh_cm_type_2, grh_aux_pair_2, grh_fits_ranks, grh_schur_det_exp, grh_level_modulus, grh_modulus_generator, grh_modulus_reduction]
tags: [lean, grh-lean]
formal:
  system: lean4
  decl: "DividedSplitting"
  module: "New.Rows.StackedDeterminants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/StackedDeterminants.lean"
  lines: "229-232"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a [CM type](grh_cm_type_2.md), let $`r,n,N,m`$ be finite index sets and $`a`$ an index set. Let $`O`$ be an [auxiliary pair](grh_aux_pair_2.md) for $`(E,r,n)`$, with embedding $`u_O:r\hookrightarrow n`$ and column counts $`k^+_O,k^-_O`$, and let $`z:r\hookrightarrow m`$ be an injection.

*Columns below.* For a finite index set $`b`$ and column counts $`\kappa:V_E^\infty\to(\mathbb N\to\mathbb N)`$, we say that $`\kappa`$ has columns below $`b`$ in $`n`$ if $`n`$ [fits](grh_fits_ranks.md) $`b`$ for $`\kappa`$, using $`b`$ and $`n`$ as constant families of index sets, and the [Schur determinant exponent](grh_schur_det_exp.md) of $`(b,n,\kappa)`$ vanishes; equivalently, $`|b|\le|n|`$ and
```math
\kappa(\tau,h)=0\qquad\text{for every infinite place }\tau\text{ and every }h\in\mathbb N\text{ with }|b|\le h<|n| .
```

*Divided splitting.* A divided splitting $`V`$ of $`O`$ along $`z`$, with blocks $`N,m`$ and divided index set $`a`$, consists of

1. a bijection $`\varepsilon:N\sqcup m\to n`$ with $`\varepsilon(\mathrm{inr}(z(i)))=u_O(i)`$ for every $`i\in r`$;
2. an injection $`f_V:r\hookrightarrow N`$, the fixed embedding;
3. an injection $`d_V:a\hookrightarrow N`$, the divided embedding;
4. the conditions that $`k^+_O`$ has columns below $`N`$ in $`n`$ and $`k^-_O`$ has columns below $`m`$ in $`n`$.

*Associated generator.* Let $`M`$ be the product of the primes at the chosen places of $`O`$, so that $`M`$ is the ideal of the [level modulus](grh_level_modulus.md) $`\mathfrak m_O(1,\mathrm{false})`$, and $`M^2`$ that of $`\mathfrak m_O(2,\mathrm{false})`$, the chosen modulus squared of $`O`$. Let $`\varpi_O\in\mathbb A_{E,f}^\times`$ be the [chosen idelic generator](grh_modulus_generator.md) of $`\mathfrak m_O(1,\mathrm{false})`$; it is integral and equal to $`1`$ at every finite place not dividing $`M`$. Put $`R_0=\mathcal O_E/M^2`$ and let $`\bar\varpi\in R_0`$ be the image of $`\varpi_O`$ under the reduction map $`\widehat{\mathcal O}_E\to R_0`$ of the modulus $`\mathfrak m_O(2,\mathrm{false})`$. This residue $`\bar\varpi`$ (the generator residue of $`V`$) depends only on $`O`$.

## Formalization

```lean
abbrev HasColumnsBelow n N [Fintype n] [Fintype N] (kp : Φ → _) := FitsRanks N n kp ∧
  schurDetExp N n kp = 0

structure DividedSplitting (z : r ↪ m) extends ε : N ⊕ m ≃ n where
  ε_ι i : ε (inr (z i)) = O.incl i
  (fixedEmb : r ↪ N) (dividedEmb : a ↪ N) low : HasColumnsBelow n N O.colsPlus ∧
    HasColumnsBelow n m O.colsMinus

def AuxPair.genIdele := (O.levelModulus 1 false).generator

abbrev genResidue (_ : DividedSplitting N m a O z) := O.chosenModulusSq.reduction O.genIntAdele
```
