---
type: definition
title: "Cokernel annihilation at a letter by a power of the prime and the chart element"
status: draft
depends_on: [grh_pairing_side, grh_lift_ideal, grh_ext_lattice, grh_proj_triv, grh_letter_teich, grh_with_exponents, grh_std_exponent, grh_kisin_loc_ainf, grh_letter_part, grh_step_back, grh_jump_lattice_value_at]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.KillsCokernel"
  module: "New.Lift.CokernelKillers"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/CokernelKillers.lean"
  lines: "68-68"
  statement_hash: "48883d7acc51"
  proof_hash: "6dc1a116dba5"
uses_definitions: []
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for $`\Gamma`$. Write $`f`$ for the positive integer of the chart, $`A_{\inf}=W(\mathcal O_C^\flat)`$, and $`R_k\subseteq A_{\inf}`$ for the image of the chart map $`W(\mathbb F_{p^f})[[X]]\to A_{\inf}`$. Let $`E\in R_k`$ be the chart element, the image of $`X^e A+p`$, where $`e`$ and the unit power series $`A`$ are the chart data. Let $`O`$ be a coefficient datum for $`k`$, consisting of a $`p`$-adic integer ring with a chosen element $`\zeta`$ satisfying $`\zeta^{p^f-1}=1`$. Let $`S`$ be a [pairing side](grh_pairing_side.md) over $`O`$, with jump lattice $`Y`$, lattice $`C`$, and $`O`$-linear map $`\alpha\colon C\to Z^1_f(Y)`$ to the crystalline cocycles of $`Y`$. The jump sets $`U_i`$ of $`Y`$ contain $`0`$ at every letter.

For a letter $`i\in\mathbb F_{p^f}^{\times}`$ and natural numbers $`\kappa,s`$, we say that $`p^\kappa E^s`$ kills the cokernel at the letter $`i`$ if the image of $`p^\kappa E^s`$ under the inclusion $`R_k\hookrightarrow A_{\inf}`$ belongs to the [lifting ideal](grh_lift_ideal.md) $`I_{0,0}(i)`$ of $`S`$. Equivalently, writing $`m`$ for that image, the condition is

```math
mT_i\subseteq \pi_W(M_i).
```

Here $`L^{\mathrm{ext}}_S`$ is the [extension](grh_ext_lattice.md) of the trivial lattice $`C`$ by $`Y`$ defined by $`\alpha`$, with the letter jump sets of $`S`$, and $`\pi_W`$ is the scalar extension to $`W(C^\flat)`$ of its [projection](grh_proj_triv.md) $`\pi_S`$ onto $`C`$ with trivial $`\Gamma`$-action and jump set $`\{0\}`$ at each letter. The tensor products used here are over $`\mathbb Z_p`$, and $`C^\flat`$ denotes the fraction field of $`\mathcal O_C^\flat`$. The module $`T_i`$ is the image under the letter projector of the $`A_{\inf}`$-span of the tensors $`1\otimes c`$ for $`c\in C`$ inside $`W(C^\flat)\otimes_{\mathbb Z_p} C`$. For $`q=p^f-1`$, the projector is the average $`q^{-1}\sum_{n=0}^{q-1}([i]^{-1}\zeta)^n`$, with $`[i]`$ the [Teichmüller lift](grh_letter_teich.md) and $`q^{-1}`$ taken in $`\mathbb Z_p`$.

The module $`M_i`$ is the [letter submodule with prescribed de Rham exponents](grh_with_exponents.md) $`X^{c}_{i}(L^{\mathrm{ext}}_S)`$ for the [standard exponent](grh_std_exponent.md) $`c(a,u)=-u\,\mathbf 1_{a\ge 0}`$ at level $`0`$. It consists of the elements $`x`$ in the intersection of the [saturated Kisin module](grh_kisin_loc_ainf.md) $`\mathfrak M_{\inf}^{\mathrm{loc}}(L^{\mathrm{ext}}_S)`$ and the [letter eigensubmodule](grh_letter_part.md) $`(W(C^\flat)\otimes_{\mathbb Z_p}L^{\mathrm{ext}}_S)^{\zeta=[i]}`$ such that for every $`a\in\mathbb N`$, every $`u\in U_{i^{p^{-a}}}`$, and every form $`\mu`$ of type $`u`$ at the letter $`i^{p^{-a}}`$ (the letter $`i`$ [stepped back](grh_step_back.md) $`a`$ times under Frobenius), the [value](grh_jump_lattice_value_at.md) $`(\mu\circ\varphi^{-a})(x)`$ belongs to the Hodge filtration at index $`-u`$. This is the standard exponent at level $`0`$ for every $`a`$, including $`a=0`$. The maps defining $`T_i`$ and $`\pi_W(M_i)`$ are viewed as $`A_{\inf}`$-linear by restriction of scalars. The lift ideal $`I_{0,0}(i)`$ is the sum of the zero ideal $`(0)`$ and the colon ideal $`\{b\in A_{\inf}: bT_i\subseteq\pi_W(M_i)\}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/CokernelKillers.lean#L68-L68)

```lean
/-- p^κE^s kills the cokernel at the letter i: it multiplies the letter-i part of A_inf ⊗ C into
the image of the extension's module of standard exponents of level 0. -/
def KillsCokernel (S : PairingSide O) i (κ s : ℕ) := ↑(p ^ κ * k.E ^ s) ∈ S.liftIdeal 0 0 i
```
