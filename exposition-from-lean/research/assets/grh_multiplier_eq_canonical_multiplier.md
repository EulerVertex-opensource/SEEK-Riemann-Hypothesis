---
type: lemma
title: "The CM lattice multiplier equals the canonical multiplier for multiplication by the conjugate quadratic generator"
status: draft
source:
  kind: note
depends_on: [grh_multiplier_quad_gen_mul]
uses_definitions: [grh_multiplier, grh_canonical_multiplier, grh_is_appell_humbert, grh_cm_lattice, grh_prime_seven_mod_eight, grh_sigma_sign]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CMLattice.multiplier_eq_canonicalMultiplier"
  module: "Lib.CM.Sigma.CurveTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/CurveTheta.lean"
  lines: "377-381"
  statement_hash: "1f7571e46494"
  proof_hash: "3a83a93a25d6"
---

## Statement

Let $`d\in\mathbb N`$, let $`C`$ be a [CM lattice](../definitions/grh_cm_lattice.md) for $`d`$ with period lattice $`\Lambda_C\subseteq\mathbb C`$, and let $`z\in\mathbb C`$. Assume that $`d`$ is prime, $`d\equiv 7\pmod 8`$, and $`z\in\Lambda_C`$. Let $`\omega_d=(1+i\sqrt d)/2`$ be the complex quadratic generator and let $`H`$ be the Hermitian form of the period pair of $`C`$. Write $`E(u,v)=\mathrm{Im}(H(u,v)-H(v,u))/(2\pi)`$ for its Riemann form. Then the [multiplier](../definitions/grh_multiplier.md) $`\chi_C`$ agrees at $`z`$ with the [canonical multiplier](../definitions/grh_canonical_multiplier.md) $`m_{H,b}`$ attached to $`H`$ and the complex-linear map $`b\colon w\mapsto\overline{\omega_d}w`$. Explicitly,

```math
\chi_C(z)=\exp\!\bigl(\pi i E(\overline{\omega_d} z,z)\bigr).
```

## Proof

We first verify that $`(H,\chi_C)`$ satisfies the [Appell–Humbert conditions](../definitions/grh_is_appell_humbert.md) on $`\Lambda_C`$. Let $`L=(\omega_1,\omega_2)`$ be the period pair of $`C`$, with period lattice $`\Lambda_C=\mathbb Z\omega_1+\mathbb Z\omega_2`$, distinguished point $`t\in\mathbb C`$, and area $`A=|\mathrm{Im}(\overline{\omega_1}\omega_2)|>0`$ (positive because $`\omega_1,\omega_2`$ are $`\mathbb R`$-linearly independent). By definition of the [multiplier](../definitions/grh_multiplier.md), $`\chi_C(\ell)=\varepsilon_L(\ell)\exp(2\pi i E(\ell,t))`$, where $`\varepsilon_L(\ell)`$ is the [sigma sign](../definitions/grh_sigma_sign.md) ($`1`$ if $`\ell/2\in\Lambda_C`$ and $`-1`$ otherwise). For $`x,y\in\mathbb C`$, the Hermitian form $`H(x,y)=(\pi/A)\overline x\,y`$ satisfies $`H(y,x)=\overline{H(x,y)}`$, so $`\mathrm{Re}H(x,y)=\mathrm{Re}H(y,x)`$ and

```math
E(x,y)=\frac{\mathrm{Im}\bigl(H(x,y)-H(y,x)\bigr)}{2\pi}=\frac{\mathrm{Im}(\overline x\,y)}{A}.
```

In particular, $`E(\omega_1,\omega_2)=\mathrm{Im}(\overline{\omega_1}\omega_2)/A=k\in\{1,-1\}`$, $`E(\omega_2,\omega_1)=-k`$, and $`E(\omega_1,\omega_1)=E(\omega_2,\omega_2)=0`$. Because $`\omega_1,\omega_2`$ are $`\mathbb R`$-linearly independent, a lattice element $`\ell=m\omega_1+n\omega_2`$ ($`m,n\in\mathbb Z`$) satisfies $`\ell/2\in\Lambda_C`$ if and only if $`m`$ and $`n`$ are both even. Since $`m+n+mn=(m+1)(n+1)-1`$ is even if and only if $`m`$ and $`n`$ are both even, we have $`\varepsilon_L(m\omega_1+n\omega_2)=(-1)^{m+n+mn}`$, and $`|\varepsilon_L(\ell)|=1`$. For $`\ell_1=m\omega_1+n\omega_2`$ and $`\ell_2=m'\omega_1+n'\omega_2`$ in $`\Lambda_C`$ ($`m,n,m',n'\in\mathbb Z`$), the identity

```math
(m+m')+(n+n')+(m+m')(n+n')=(m+n+mn)+(m'+n'+m'n')+(mn'+m'n)
```

gives $`\varepsilon_L(\ell_1+\ell_2)=\varepsilon_L(\ell_1)\varepsilon_L(\ell_2)(-1)^{mn'+m'n}`$. On the other hand, $`\mathbb R`$-bilinearity of $`E`$ gives $`E(\ell_2,\ell_1)=(m'n-n'm)k\in\mathbb Z`$; since $`k=\pm 1`$ is odd and $`m'n-n'm\equiv mn'+m'n\pmod 2`$, we obtain $`\exp(\pi iE(\ell_2,\ell_1))=(-1)^{(m'n-n'm)k}=(-1)^{mn'+m'n}`$. Hence $`(H,\varepsilon_L)`$ satisfies the Appell–Humbert conditions on $`\Lambda_C`$. Since $`E(\ell,t)`$ is real-valued and $`\mathbb R`$-linear in $`\ell`$, the factor $`\exp(2\pi iE(\ell,t))`$ has modulus $`1`$ and is multiplicative in $`\ell`$, so multiplying by it shows that $`|\chi_C(\ell)|=1`$ and

```math
\chi_C(\ell_1+\ell_2)=\chi_C(\ell_1)\chi_C(\ell_2)\exp\bigl(\pi iE(\ell_2,\ell_1)\bigr)
```

for all $`\ell_1,\ell_2\in\Lambda_C`$.

Now put $`u=\omega_dz`$ and $`v=\overline{\omega_d}z`$. Since $`d`$ is prime and $`d\equiv 7\pmod 8`$, we have $`d\ne 0`$ and $`(d+1)/4\in\mathbb Z`$, so $`\omega_d=(1+i\sqrt d)/2`$ satisfies $`X^2-X+(d+1)/4=0`$ and lies in $`\mathcal O_{K_d}`$, as does $`\overline{\omega_d}=1-\omega_d`$. Because $`d\ne 0`$ and $`z\in\Lambda_C`$, the stability condition of a [CM lattice](../definitions/grh_cm_lattice.md) gives $`u,v\in\Lambda_C`$, and [triviality of the CM multiplier on these images](grh_multiplier_quad_gen_mul.md) yields $`\chi_C(u)=\chi_C(v)=1`$. Since $`\overline{\omega_d}=1-\omega_d`$, we have $`u+v=z`$. The Appell–Humbert semicharacter identity for $`\chi_C`$ then gives $`\chi_C(z)=\chi_C(u)\chi_C(v)\exp(\pi iE(v,u))=\exp(\pi iE(v,u))`$. Finally, $`E(v,v)=\mathrm{Im}(H(v,v)-H(v,v))/(2\pi)=0`$, so $`\mathbb R`$-linearity in the second argument gives $`E(v,z)=E(v,u+v)=E(v,u)`$, whence $`\chi_C(z)=\exp(\pi iE(\overline{\omega_d}z,z))=m_{H,b}(z)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/CurveTheta.lean#L377-L381)

```lean
/-- For z in Λ, the multiplier χ(z) of a CM lattice is the canonical one for multiplication by
ω̄: χ(z) = exp(πi E(ω̄z, z)), with ω = (1 + √−d)/2 and E the Riemann form of H. -/
lemma multiplier_eq_canonicalMultiplier [PrimeSevenModEight d] (hl : z ∈ C.Λ) : C.multiplier z =
  canonicalMultiplier C.hermitianForm (conj (quadGen d) • 1) z := by
  simpa [↓multiplier_quadGen_mul, *, conj_quadGen, sub_mul, ↓riemannForm_def] using
    C.isAppellHumbert_multiplier.3 _ (C.5 quadGen_mem_quadInt hl) _
    (C.5 (conj_mem_quadInt quadGen_mem_quadInt) hl)
```
