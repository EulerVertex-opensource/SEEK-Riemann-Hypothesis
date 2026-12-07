---
type: lemma
title: "Galois equivariance of lattice forms on the saturated span"
status: draft
source:
  kind: note
depends_on: [grh_apply_eq_of_mem_frac_span]
uses_definitions: [grh_jump_lattice_forms, grh_frac_span, grh_jump_lattice_conj_form, grh_basis_values, grh_gal_monoid]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.form_gal_smul"
  module: "Lib.PadicHodge.WachGamma.Letters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/Letters.lean"
  lines: "117-120"
  statement_hash: "03dafb41a419"
  proof_hash: "af548a8f9b51"
---

## Statement

Let $`p`$ be prime and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image. Fix a Kummer chart $`k`$ for $`\Gamma`$, with subgroup $`\Gamma'`$, a coefficient object $`O`$ for $`k`$, and a jump lattice $`L`$ over $`O`$ with underlying module $`T`$ and representation $`\rho`$. Write $`A_{\inf}=W(\mathcal O^\flat)`$ and $`M=W(C^\flat)\otimes_{\mathbb Z_p}T`$, using the underlying $`\mathbb Z_p`$-module of $`T`$ and letting $`A_{\inf}`$ act on the first tensor factor. Here $`\mathcal O^\flat`$ is the tilt of the ring of integers of $`\mathbb C_p`$, and $`C^\flat`$ is its fraction field.

Let $`x\in M`$, let $`g`$ belong to the chart's [Galois submonoid](../definitions/grh_gal_monoid.md) $`\Gamma'=\{(\varphi^0,h):h\in\Gamma'\}\subseteq\varphi^{\mathbb Z}\times\Gamma`$, and let $`\mu\colon M\to B_{\mathrm{dR}}`$ be $`A_{\inf}`$-linear. For $`g=(\varphi^0,h)`$ the actions are $`g\cdot(w\otimes t)=j(h)(w)\otimes\rho(h)t`$ and $`g\cdot b=j(h)\cdot b`$ on $`B_{\mathrm{dR}}`$. Suppose that for every $`t\in T`$ and every $`u\in\Gamma'`$,

```math
\mu(1\otimes\rho(u)t)=j(u)\cdot\mu(1\otimes t).
```

Suppose also that $`x`$ lies in the [saturation](../definitions/grh_frac_span.md) $`(A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}`$ of the $`A_{\inf}`$-span $`A_{\inf}\otimes_{\mathbb Z_p}T`$ of $`\{1\otimes t:t\in T\}`$ by the non-zero-divisors of $`A_{\inf}`$. Thus some non-zero-divisor $`a\in A_{\inf}`$ has $`ax`$ in that span. Then

```math
\mu(g\cdot x)=g\cdot\mu(x).
```

## Proof

Write $`g=(\varphi^0,h)`$. Since $`j(h)`$ fixes $`1`$, the hypothesis says that the conjugate functional $`\mu^h(y)=j(h)^{-1}\cdot\mu(g\cdot y)`$ agrees with $`\mu`$ on every $`1\otimes t`$, in particular on the chosen basis. Two $`A_{\inf}`$-linear functionals that agree on the basis tensors agree on the saturation $`(A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}`$, because a non-zero-divisor of $`A_{\inf}`$ has nonzero image in the field $`B_{\mathrm{dR}}`$ and can be cancelled; so $`\mu^h(x)=\mu(x)`$, which is the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/Letters.lean#L117-L120)

```lean
lemma form_gal_smul (hμ : μ ∈ L.forms) (hx : x ∈ fracSpan) : μ (g • x) =
  g • μ x := have ⟨_, _, rfl⟩ := g
  inv_smul_eq_iff.1
    (apply_eq_of_mem_fracSpan (conjForm ..) _ (funext (by simp [basisValues, hμ _])) hx)
```
