---
type: definition
title: "A chosen lift of the rational root-of-unity character"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "epsPow"
  module: "Lib.PadicHodge.PeriodRings.Ainf"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/PeriodRings/Ainf.lean"
  lines: "60-63"
  statement_hash: "adc53649cb3b"
  proof_hash: "2d2530d10e6d"
---

## Statement

Let $`p\in\mathbb N`$ be prime. Let $`\mathbb C_p`$ be the field of $`p`$-adic complex numbers, let $`\mathcal O_C`$ be its ring of integers, and let $`\mathcal O^\flat=\varprojlim_{x\mapsto x^p}\mathcal O_C/p\mathcal O_C`$. Write $`x^\sharp\in\mathcal O_C`$ for the untilt of $`x\in\mathcal O^\flat`$.

Choose a ring isomorphism $`\iota_p\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_p`$; it exists by the isomorphism theorem for algebraically closed fields of characteristic zero of equal cardinality, since $`\mathbb C`$ and $`\overline{\mathbb Q}_p`$ have the same cardinality. Let $`j_p\colon\overline{\mathbb Q}_p\to\mathbb C_p`$ be the canonical algebra map. The character used in the definition is

```math
a(s)=j_p\bigl(\iota_p(\exp(2\pi i s))\bigr),\qquad s\in\mathbb Q,
```

where $`s`$ is viewed as a complex number in the exponential. It satisfies $`a(0)=1`$, $`a(s+t)=a(s)a(t)`$, and $`a(1)=1`$. We write $`s\mapsto\varepsilon^s`$ for the monoid homomorphism supplied for this $`a`$ by lifting a rational character to the integral tilt. Its domain is the additive group $`(\mathbb Q,+)`$, written multiplicatively, and its codomain is the multiplicative monoid of $`\mathcal O^\flat`$. Its identity and multiplication laws and its defining lift condition are

```math
\varepsilon^0=1,\qquad \varepsilon^{s+t}=\varepsilon^s\varepsilon^t,\qquad (\varepsilon^s)^\sharp=a(s)\quad\text{in }\mathbb C_p,
```

where the last equality uses the inclusion $`\mathcal O_C\hookrightarrow\mathbb C_p`$. For each $`s=m/n`$ in lowest terms with $`n>0`$, $`(\varepsilon^s)^\sharp`$ has multiplicative order $`n`$. Indeed, for a positive integer $`k`$, injectivity of $`j_p`$ and $`\iota_p`$ gives $`a(s)^k=1`$ exactly when $`ks\in\mathbb Z`$, or equivalently when $`n\mid k`$. Thus integer exponents, including $`s=0`$, give untilts of order $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/PeriodRings/Ainf.lean#L60-L63)

```lean
/-- The map s ↦ ε^s: a chosen homomorphism from ℚ to the multiplicative monoid of O^♭ with
(ε^s)^♯ a primitive root of unity of order the denominator of s. -/
def epsPow :=
  (exists_tilt_lift_of_character ⟨⟨(algebraMap _ _ <| (IsAlgClosed.ringEquiv_of_equiv_of_charZero
  (mk_complex ▸ cantor _) (Quotient.exact (@mk_complex_eq_mk_padicAlgCl p _))).some <|
  exp <| 2 * Real.pi * I * ·.toAdd), by simp⟩, by simp [mul_add, exp_add]⟩ (by simp)).choose
```
