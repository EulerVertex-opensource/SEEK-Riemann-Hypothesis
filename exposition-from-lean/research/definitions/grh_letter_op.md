---
type: definition
title: "The letter endomorphism of a jump lattice"
status: draft
depends_on: [grh_letter_teich, grh_mul_zeta, grh_in_class]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.letterOp"
  module: "Lib.PadicHodge.WachGamma.KisinModuleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/KisinModuleDefs.lean"
  lines: "272-272"
  statement_hash: "7946b78cfde7"
  proof_hash: "41ae223f6836"
uses_definitions: []
---

## Statement

Let $`p`$ be a prime natural number, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for $`\Gamma`$. Write $`f`$ for the positive integer parameter of $`k`$, let $`\mathcal O^\flat`$ be the tilt of the ring of integers of $`C_p`$, and put $`C^\flat=\mathrm{Frac}(\mathcal O^\flat)`$ and $`W=W(C^\flat)`$, the ring of $`p`$-typical Witt vectors. The letters of $`k`$ form the group $`\mathbb F_{p^f}^{\times}`$, where $`\mathbb F_{p^f}=\{x\in\mathcal O^\flat:x^{p^f}=x\}`$.

Fix coefficient data $`(\mathcal O,\zeta)`$ for $`k`$. Here $`\mathcal O`$ is a characteristic-zero discrete valuation ring with a specified $`\mathbb Z_p`$-algebra structure, finite and free over $`\mathbb Z_p`$ and with finite quotients by nonzero ideals, and $`\zeta\in\mathcal O`$ satisfies $`\zeta^{p^f-1}=1`$. Let $`L`$ be a jump lattice over these coefficient data and write $`T`$ for its underlying finite free $`\mathcal O`$-module. The lattice carries a compatible $`\mathbb Z_p`$-module structure and an $`\mathcal O`$-linear representation of $`\Gamma`$. Its jump data are finite sets of integers $`U(i)`$ indexed by letters and $`J(\gamma)`$ indexed by $`\mathbb Z_p`$-algebra maps $`\gamma:\mathcal O\to C_p`$. The lattice [lies in the class](grh_in_class.md) $`(F,\bot,J)`$, where $`F`$ is the image of the top filter of $`\Gamma'`$ under the inclusion $`\Gamma'\hookrightarrow\Gamma`$, $`\bot`$ is the polynomial predicate that is everywhere false, and $`\Gamma'`$ is the subgroup of the chart. The jump data also satisfy $`J(\gamma)\subseteq U(i)`$ whenever $`\gamma(\zeta)=\theta([i])`$, with the value of Fontaine’s map $`\theta`$ viewed in $`C_p`$.

For a letter $`i\in\mathbb F_{p^f}^{\times}`$, let $`[i]`$ be its [Teichmüller lift](grh_letter_teich.md) viewed in the chart ring $`S_k`$. Let $`\iota_k:S_k\to W`$ be the inclusion into $`A_{\inf}=W(\mathcal O^\flat)`$ followed by the Witt-vector map induced by $`\mathcal O^\flat\hookrightarrow C^\flat`$. On the ambient module $`M_L=W\otimes_{\mathbb Z_p}T`$, we write $`[i]^{-1}\zeta`$ for the letter endomorphism, the $`W`$-linear endomorphism defined by

```math
[i]^{-1}\zeta=\iota_k\bigl([i^{-1}]\bigr)\,\bigl(1\otimes m_\zeta\bigr),
\qquad m_\zeta(t)=\zeta t.
```

Thus on a pure tensor it sends $`w\otimes t`$ to $`\bigl(\iota_k([i^{-1}])w\bigr)\otimes(\zeta t)`$. The inverse $`i^{-1}`$ is taken in the group of letters, and $`m_\zeta`$ is the [multiplication](grh_mul_zeta.md) by $`\zeta`$ on $`T`$. Since the Teichmüller map is multiplicative and sends $`1`$ to $`1`$, $`\iota_k([i^{-1}])`$ is the unit inverse of $`\iota_k([i])`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/KisinModuleDefs.lean#L272-L272)

```lean
/-- The endomorphism ω(i)⁻¹ζ of W(C^♭) ⊗ L, with ζ acting through L and ω(i), the Teichmüller
lift of the letter i, as a scalar. -/
def letterOp := k.letterTeich i⁻¹ • L.mulZeta.wittMap
```
