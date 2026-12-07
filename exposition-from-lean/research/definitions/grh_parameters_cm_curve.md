---
type: definition
title: "Chosen CM datum for a scaling of the ring of integers"
status: draft
depends_on: [grh_parameters_2, grh_cm_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.cmCurve"
  module: "New.Curve.PeriodDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/PeriodDefs.lean"
  lines: "33-34"
  statement_hash: "d0e8e924f342"
  proof_hash: "8b3e5681d369"
uses_definitions: []
---

## Statement

Let $`P=(N_0,d)`$ be an [admissible parameter pair](grh_parameters_2.md) with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Put $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ and let $`\mathcal O_K`$ be its ring of integers, viewed inside $`\mathbb C`$. These conditions give the primality of $`d`$ and the congruence $`d\equiv 7\pmod 8`$ required by [the existence of a CM datum whose lattice is a scaling of a given invertible fractional ideal](../assets/grh_exists_lattice_module_eq_scaled_ideal.md).

Apply this theorem with the identity in the group of invertible fractional ideals of $`\mathcal O_K`$ in $`K`$. This identity represents the unit ideal $`\mathcal O_K`$. The specialized theorem gives

```math
\exists\,C\ \text{a CM datum for } d\;\exists u\in\mathbb C^{\times},\qquad \Lambda_C=u\mathcal O_K
```

as an equality of $`\mathcal O_K`$-submodules of $`\mathbb C`$. Here $`\Lambda_C`$ is the period lattice of $`C`$ regarded as an $`\mathcal O_K`$-module, and a CM datum is as in [the definition of CM data](grh_cm_lattice.md). We write $`C_P`$ for the witness of the outer existential quantifier chosen from this existence statement, so $`C_P`$ is a CM datum. Its period lattice is $`\Lambda_{C_P}=u\mathcal O_K`$ for some $`u\in\mathbb C^\times`$, and the associated complex torus is $`\mathbb C/(u\mathcal O_K)`$.

The selected datum consists of a period pair $`L`$ with period lattice $`\Lambda=\Lambda_L`$, and complex numbers $`t`$ and $`a_1`$. Writing $`g_2(L)`$ and $`\wp_L`$ for the invariant and Weierstrass function attached to $`L`$, it is required that

```math
g_2(L)=12\wp_L(t)^2-4,\qquad t+t\in\Lambda,\qquad t\notin\Lambda,\qquad a_1^2=12\wp_L(t).
```

Two further requirements each take the hypothesis $`d\ne 0`$. Under this hypothesis, it is required that for every $`a`$ in the image of $`\mathcal O_K`$ in $`\mathbb C`$ and every $`x\in\Lambda`$, one has $`ax\in\Lambda`$. It is also required that $`\omega t\notin\Lambda`$ and $`\overline{\omega}t\notin\Lambda`$, where $`\omega=(1+i\sqrt d)/2`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/PeriodDefs.lean#L33-L34)

```lean
/-- A chosen CM datum whose lattice is a complex multiple Ω₀𝓞_K of 𝓞_K: the curve 𝓔 = ℂ/Ω₀𝓞_K. -/
noncomputable def Parameters.cmCurve (P : Parameters) :=
  (@QuadField.exists_latticeModule_eq_scaledIdeal P.d _ 1).choose
```
