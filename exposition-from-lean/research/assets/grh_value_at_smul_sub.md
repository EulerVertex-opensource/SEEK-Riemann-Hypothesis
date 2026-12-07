---
type: lemma
title: "Inverse Frobenius evaluation of a Galois difference"
status: draft
source:
  kind: note
depends_on: [grh_form_gal_smul, grh_smul_mem_frac_span, grh_kisin_loc_ainf_le_frac_span, grh_smul_phi_pow_comm]
uses_definitions: [grh_kisin_loc_ainf, grh_jump_lattice_forms, grh_jump_lattice_value_at, grh_gal_monoid, grh_kisin_ainf, grh_frac_span]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.valueAt_smul_sub"
  module: "New.Lift.ExponentLattices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/ExponentLattices.lean"
  lines: "166-168"
  statement_hash: "683361133210"
  proof_hash: "f3e843368bda"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism $`j:\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and fix a Kummer chart $`k`$ for this data, with subgroup $`\Gamma'`$. Let $`\mathcal O`$ be a coefficient object for $`k`$ and $`L`$ a jump lattice over $`\mathcal O`$, with underlying module $`T`$ and representation $`\rho`$. Write

```math
V=W(C^\flat)\otimes_{\mathbb Z_p}T,
```

with its $`A_{\inf}`$-module structure from the first factor. The group $`\mathbb Z\times\Gamma`$ acts on $`V`$ by $`(m,h)\cdot(w\otimes t)=\varphi^m(j(h)\cdot w)\otimes\rho(h)t`$, where $`\varphi`$ denotes Frobenius. The chart's [Galois monoid](../definitions/grh_gal_monoid.md), also written $`\Gamma'`$, is $`\{(0,h):h\in\Gamma'\}`$, acting on $`B_{\mathrm{dR}}`$ through $`(0,h)\mapsto j(h)`$.

For any $`a\in\mathbb N`$, any $`A_{\inf}`$-linear map $`\mu:V\to B_{\mathrm{dR}}`$, any $`x\in V`$, and any $`g`$ in the chart's Galois monoid, assume that $`x\in\mathfrak M_{\inf}^{\mathrm{loc}}(L)`$ (the [saturated Kisin module](../definitions/grh_kisin_loc_ainf.md)) and $`\mu\in\mathcal F_L`$ (the [de Rham forms](../definitions/grh_jump_lattice_forms.md)). The first condition means that some finite product of the chart elements $`\varphi^b(E)`$, with $`b\in\mathbb N`$, multiplies $`x`$ into the [Kisin module](../definitions/grh_kisin_ainf.md) $`\mathfrak M_{\inf}(L)`$. The second means that for every $`t\in T`$ and every $`h\in\Gamma'`$, one has $`\mu(1\otimes\rho(h)t)=j(h)\cdot\mu(1\otimes t)`$. With the [inverse Frobenius twist](../definitions/grh_jump_lattice_value_at.md) $`(\mu\circ\varphi^{-a})(v)=\mu(\varphi^{-a}\cdot v)`$, one has

```math
(\mu\circ\varphi^{-a})(g\cdot x-x)
= g\cdot(\mu\circ\varphi^{-a})(x)-(\mu\circ\varphi^{-a})(x).
```

## Proof

Set $`F=\varphi^a`$, viewed as an element of $`\mathbb Z\times\Gamma`$ acting on $`V`$, and set $`y=F^{-1}\cdot x`$. The [inclusion of the saturated Kisin module in the saturated lattice span](grh_kisin_loc_ainf_le_frac_span.md) gives $`x\in(A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}`$. This is the [saturation](../definitions/grh_frac_span.md) of the $`A_{\inf}`$-span of $`1\otimes T`$ by the nonzero elements of $`A_{\inf}`$. By [Frobenius–Galois stability of the saturated lattice span](grh_smul_mem_frac_span.md) applied to $`F^{-1}`$, we have $`y\in(A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}`$. Thus [Galois equivariance of forms on the saturated span](grh_form_gal_smul.md), applied to $`\mu\in\mathcal F_L`$ and to $`y`$, gives $`\mu(g\cdot y)=g\cdot\mu(y)`$.

Since [elements](grh_smul_phi_pow_comm.md) of $`\Gamma'`$ commute with Frobenius powers, $`F\cdot(g\cdot y)=g\cdot(F\cdot y)=g\cdot x`$. Acting by $`F^{-1}`$ on both sides gives $`F^{-1}\cdot(g\cdot x)=g\cdot y`$. Since $`\mu\circ\varphi^{-a}`$ is the composition of the additive action of $`F^{-1}`$ with the additive map $`\mu`$, it preserves subtraction. Consequently,

```math
\begin{aligned}
(\mu\circ\varphi^{-a})(g\cdot x-x)
&=\mu(F^{-1}\cdot(g\cdot x))-\mu(y)\\
&=\mu(g\cdot y)-\mu(y)\\
&=g\cdot\mu(y)-\mu(y)\\
&=g\cdot(\mu\circ\varphi^{-a})(x)-(\mu\circ\varphi^{-a})(x).
\end{aligned}
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/ExponentLattices.lean#L166-L168)

```lean
lemma valueAt_smul_sub (hx : x ∈ kisinLocAinf) (e : μ ∈ L.forms) : valueAt a μ (g • x - x) = g •
  valueAt a μ x - valueAt a μ x := form_gal_smul g e (smul_mem_fracSpan _ (kisinLocAinf_le_fracSpan
  hx)) ▸ (map_sub ..).trans congr(μ $(by simp [inv_smul_eq_iff, ← smul_phi_pow_comm]) - _)
```
