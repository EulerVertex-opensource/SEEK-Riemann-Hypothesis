---
type: lemma
title: "Pullback of CM theta sections under multiplication"
status: draft
source:
  kind: note
depends_on: [grh_multiplier_eq_canonical_multiplier]
uses_definitions: [grh_cm_lattice, grh_cm_lattice_sections, grh_riemann_form, grh_canonical_multiplier, grh_theta_space, grh_prime_seven_mod_eight]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CMLattice.comp_mul_mem_sections"
  module: "Lib.CM.Sigma.CurveTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/CurveTheta.lean"
  lines: "386-390"
  statement_hash: "edaff0c8886b"
  proof_hash: "49b9c9df9fdf"
---

## Statement

Let $`d\in\mathbb N`$ be prime with $`d\equiv 7\pmod 8`$. Let $`C,C'`$ be [CM lattices](../definitions/grh_cm_lattice.md) for $`d`$, with period lattices $`\Lambda,\Lambda'\subset\mathbb C`$ and fundamental areas $`A,A'`$, respectively. Let $`a\in\mathbb C`$ and $`N\in\mathbb N`$ satisfy $`a\Lambda\subseteq\Lambda'`$ and $`a\bar a A=NA'`$. Then for every $`k\in\mathbb N`$ and every $`g\colon\mathbb C\to\mathbb C`$, if $`g\in\Theta_{C'}(k)`$, the function $`z\mapsto g(az)`$ lies in $`\Theta_C(kN)`$. Here the space $`\Theta_D(m)`$ of [sections of degree](../definitions/grh_cm_lattice_sections.md) $`m`$ for a CM lattice $`D`$ consists of the entire theta functions for its period lattice with form $`mH_D`$ and multiplier $`\chi_D^m`$, where $`H_D`$ is its period-pair Hermitian form and $`\chi_D`$ is its CM multiplier. The assertion includes $`a=0`$ and allows $`N=0`$ and $`k=0`$.

## Proof

Write $`H=H_C`$, $`H'=H_{C'}`$, $`\chi=\chi_C`$, and $`\chi'=\chi_{C'}`$. The areas $`A`$ and $`A'`$ are positive because the two periods of each period lattice span a nondegenerate fundamental parallelogram. By the evaluation of the Hermitian form of a period pair and the area identity, for all $`u,v\in\mathbb C`$,

```math
H'(au,av)=\frac{\pi}{A'}\overline{au}\,av
=\frac{\pi a\bar a}{A'}\bar u v
=N\frac{\pi}{A}\bar u v=NH(u,v).
```

Let $`E_H`$ and $`E_{H'}`$ be the [Riemann forms](../definitions/grh_riemann_form.md) attached to $`H`$ and $`H'`$. By definition, each is obtained by taking the imaginary part of the difference of the form evaluated at $`(u,v)`$ and at $`(v,u)`$ and dividing by $`2\pi`$. Applying the displayed identity in both orders gives $`E_{H'}(au,av)=NE_H(u,v)`$.

Let $`\omega_d=(1+i\sqrt d)/2`$ and let $`b`$ be multiplication by $`\overline{\omega_d}`$. Since [the CM lattice multiplier equals the canonical multiplier for multiplication by the conjugate quadratic generator](grh_multiplier_eq_canonical_multiplier.md), and by the definition of the [canonical multiplier](../definitions/grh_canonical_multiplier.md), the multiplier of either datum on its own lattice is $`x\mapsto\exp(\pi i E_{H_D}(bx,x))`$, with $`E_{H_D}`$ the Riemann form of that datum. If $`\ell\in\Lambda`$, then $`a\ell\in\Lambda'`$. Since $`b(a\ell)=a b(\ell)`$, the multiplier identities give

```math
\chi'(a\ell)=\exp\bigl(\pi i E_{H'}(a b(\ell),a\ell)\bigr)
=\exp\bigl(N\pi i E_H(b(\ell),\ell)\bigr)=\chi(\ell)^N.
```

The last equality uses the natural-power identity for the complex exponential, including $`N=0`$.

Now let $`g`$ be a degree-$`k`$ section for $`C'`$ and set $`f(z)=g(az)`$. The function $`f`$ is entire by composition with the complex-linear map $`z\mapsto az`$. For every $`\ell\in\Lambda`$ and $`z\in\mathbb C`$, apply the degree-$`k`$ transformation law for $`g`$ to the period $`a\ell\in\Lambda'`$ at the point $`az`$. It gives

```math
\begin{aligned}
f(z+\ell)
&=g(az+a\ell)\\
&=\chi'(a\ell)^k\exp\!\left(kH'(a\ell,az)+\frac{kH'(a\ell,a\ell)}{2}\right)g(az)\\
&=\chi(\ell)^{kN}\exp\!\left((kN)H(\ell,z)+\frac{(kN)H(\ell,\ell)}{2}\right)f(z).
\end{aligned}
```

Here the last line uses the form identity and the equality $`(\chi(\ell)^N)^k=\chi(\ell)^{kN}`$. This is the transformation law of the [theta space](../definitions/grh_theta_space.md) $`\Theta_\Lambda((kN)H,\chi^{kN})`$. Together with entirety it gives $`f\in\Theta_C(kN)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/CurveTheta.lean#L386-L390)

```lean
/-- Let C, C′ be CM data for a prime d ≡ 7 mod 8, with aΛ ⊂ Λ′ and a·ā·area(Λ) = N·area(Λ′), N
natural. If g is a section of degree k for C′, then z ↦ g(az) is a section of degree kN for
C. -/
lemma comp_mul_mem_sections [PrimeSevenModEight d] {C' a N} (h :
  C.IsIsogeny (@CMLattice.periodPair d C') a N) {k g} : g ∈ C'.sections k → (g <| a * ·) ∈
  C.sections (k * N) := .imp (by fun_prop) (by simp_all [mul_add, multiplier_eq_canonicalMultiplier,
  mul_left_comm _ a, ← exp_nsmul, -fieldEq, show ∀ u v, C'.hermitianForm (a * u) (a * v) =
  N * C.hermitianForm u v by grind [hermitianForm_apply, IsIsogeny]]; grind)
```
