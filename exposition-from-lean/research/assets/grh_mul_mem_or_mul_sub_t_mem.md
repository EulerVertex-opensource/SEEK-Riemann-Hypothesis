---
type: lemma
title: "A lattice membership alternative for the quadratic generator and its conjugate"
status: draft
source:
  kind: note
depends_on: [grh_multiplier_quad_gen_mul]
uses_definitions: [grh_multiplier, grh_cm_lattice, grh_riemann_phase, grh_sigma_sign, grh_prime_seven_mod_eight]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CMLattice.mul_mem_or_mul_sub_t_mem"
  module: "Lib.CM.Sigma.CurveTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/CurveTheta.lean"
  lines: "369-373"
  statement_hash: "886dd3fb4e43"
  proof_hash: "0d658e0d3677"
---

## Statement

Let $`d\in\mathbb N`$ and let $`C`$ be a [CM lattice](../definitions/grh_cm_lattice.md) for $`d`$ with period lattice $`\Lambda_C\subseteq\mathbb C`$ and distinguished point $`t`$. Let $`z\in\mathbb C`$. Assume that $`d`$ is prime and $`d\equiv 7\pmod 8`$. Let $`\omega_d=(1+i\sqrt d)/2`$ be the complex quadratic generator, where $`\sqrt d`$ is the real square root. If $`z=\omega_d`$ or $`z=\overline{\omega_d}`$, then for every $`x\in\mathbb C`$ with $`x+x\in\Lambda_C`$, one has $`zx\in\Lambda_C`$ or $`z(x-t)\in\Lambda_C`$.

## Proof

Write $`E`$ for the real bilinear Riemann form of the Hermitian form of the period pair $`L`$ of $`C`$. Define the [Riemann phase](../definitions/grh_riemann_phase.md) $`P(w)=\exp(2\pi i E(w,t))`$ for $`w\in\mathbb C`$. By the definitions of the [multiplier](../definitions/grh_multiplier.md) $`\chi_C`$ and of the [sigma sign](../definitions/grh_sigma_sign.md) $`\varepsilon_L`$, the multiplier is $`\chi_C(w)=\varepsilon_L(w)P(w)`$, where $`\varepsilon_L(w)=1`$ if $`w/2\in\Lambda_C`$ and $`\varepsilon_L(w)=-1`$ otherwise. Since $`\varepsilon_L(w)^2=1`$, the identity $`\chi_C(w)=1`$ implies $`P(w)=\varepsilon_L(w)`$.

Fix $`x\in\mathbb C`$ with $`x+x\in\Lambda_C`$. By the requirement $`2t\in\Lambda_C`$ on $`C`$, we have $`t+t\in\Lambda_C`$. The lattice is an additive subgroup, so $`(x+x)-(t+t)\in\Lambda_C`$ as well. Put $`u=z(x+x)`$ and $`v=z(t+t)`$. Distributivity gives $`u-v=z((x+x)-(t+t))`$. Applying the [triviality of the CM multiplier on the lattice images under the quadratic generator and its conjugate](grh_multiplier_quad_gen_mul.md), with the given alternative for $`z`$, to each of these three lattice elements yields $`\chi_C(u)=\chi_C(v)=\chi_C(u-v)=1`$.

Primality gives $`d\ne 0`$, so the requirement on $`C`$ that $`\omega_dt\notin\Lambda_C`$ and $`\overline{\omega_d}t\notin\Lambda_C`$ applies. It gives $`zt\notin\Lambda_C`$ in either case for $`z`$. Hence $`v/2=zt\notin\Lambda_C`$, and therefore $`P(v)=\varepsilon_L(v)=-1`$. If $`zx\in\Lambda_C`$, the first alternative holds. Otherwise $`u/2=zx\notin\Lambda_C`$, so $`P(u)=\varepsilon_L(u)=-1`$. By bilinearity, $`E(u-v,t)=E(u,t)-E(v,t)`$. The complex exponential addition law and the fact that complex exponentials are nonzero give

```math
P(u-v)=\frac{P(u)}{P(v)}=1.
```

Since $`\chi_C(u-v)=1`$, it follows that $`\varepsilon_L(u-v)=P(u-v)=1`$. By the definition of $`\varepsilon_L`$, this means that $`(u-v)/2=z(x-t)`$ lies in $`\Lambda_C`$, giving the second alternative.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/CurveTheta.lean#L369-L373)

```lean
lemma mul_mem_or_mul_sub_t_mem [PrimeSevenModEight d] (hc : z = quadGen d ∨
  z = conj (quadGen d)) x (hx : x + x ∈ C.Λ) : z * x ∈ C.Λ ∨ z * (x - C.t) ∈ C.Λ := by
  rcases C.multiplier_quadGen_mul hc hx, C.multiplier_quadGen_mul hc C.two_t_mem,
    C.multiplier_quadGen_mul hc (sub_mem hx C.two_t_mem)
  simp [multiplier, mul_sub] at *; grind
```
