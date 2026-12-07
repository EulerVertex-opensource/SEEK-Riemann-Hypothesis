---
type: lemma
title: "The degree-one CM multiplier is the negative shifted sigma sign"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_multiplier, grh_sigma_sign, grh_is_appell_humbert, grh_cm_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CMLattice.multiplier_eq_neg_sigmaSign"
  module: "Lib.CM.Sigma.CurveTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/CurveTheta.lean"
  lines: "284-285"
  statement_hash: "d2aea57b3cd9"
  proof_hash: "89f1529293a7"
---

## Statement

Let $`d\in\mathbb N`$ and let $`C`$ be a [CM lattice](../definitions/grh_cm_lattice.md) for $`d`$, with period pair $`L`$, period lattice $`\Lambda_C\subset\mathbb C`$, and distinguished point $`t`$. For every $`z\in\mathbb C`$ with $`z\in\Lambda_C`$,
```math
\chi_C(z)=-\varepsilon_L(t+t+z),
```
where $`\chi_C`$ is the [multiplier](../definitions/grh_multiplier.md) of $`C`$ and $`\varepsilon_L(w)`$ is the [sigma sign](../definitions/grh_sigma_sign.md), the complex number $`1`$ if $`w/2\in\Lambda_C`$ and $`-1`$ otherwise.

## Proof

By definition of the [multiplier](../definitions/grh_multiplier.md) and the [sigma sign](../definitions/grh_sigma_sign.md), $`\chi_C(z)=\varepsilon_L(z)\exp(2\pi iE(z,t))`$, where $`L=(\omega_1,\omega_2)`$, $`A=|\mathrm{Im}(\overline{\omega_1}\omega_2)|`$, $`H_L(u,v)=\frac{\pi}{A}\overline u\,v`$, and $`E(u,v)=\frac{\mathrm{Im}(H_L(u,v)-H_L(v,u))}{2\pi}`$. Because $`\omega_1,\omega_2`$ are $`\mathbb R`$-linearly independent, the determinant $`\mathrm{Im}(\overline{\omega_1}\omega_2)=\mathrm{Re}(\omega_1)\mathrm{Im}(\omega_2)-\mathrm{Im}(\omega_1)\mathrm{Re}(\omega_2)`$ is nonzero, so $`A>0`$.

We first establish the semicharacter identity (condition 3 of [Appell–Humbert data](../definitions/grh_is_appell_humbert.md)) for $`(H_L,\varepsilon_L)`$ on $`\Lambda_C`$: for all $`u,v\in\Lambda_C`$,

```math
\varepsilon_L(u+v)=\varepsilon_L(u)\,\varepsilon_L(v)\exp\bigl(\pi i\,E(v,u)\bigr).
```

For all $`u,v\in\mathbb C`$, since $`\pi/A`$ is real and $`\overline v\,u=\overline{\overline u\,v}`$, we have $`\mathrm{Im}(\overline u\,v-\overline v\,u)=2\mathrm{Im}(\overline u\,v)`$, whence

```math
E(u,v)=\frac{\mathrm{Im}(\overline u\,v)}{A}.
```

In particular, $`E(\omega_1,\omega_2)=\mathrm{Im}(\overline{\omega_1}\omega_2)/A=k`$ for some $`k\in\{1,-1\}`$. Given $`u,v\in\Lambda_C=\mathbb Z\omega_1+\mathbb Z\omega_2`$, write $`u=m_1\omega_1+m_2\omega_2`$ and $`v=n_1\omega_1+n_2\omega_2`$ with $`m_1,m_2,n_1,n_2\in\mathbb Z`$. Since $`E`$ is $`\mathbb R`$-bilinear and alternating ($`E(w,w)=0`$ and $`E(\omega_2,\omega_1)=-E(\omega_1,\omega_2)`$), we obtain

```math
E(v,u)=(n_1m_2-n_2m_1)\,E(\omega_1,\omega_2)=(n_1m_2-n_2m_1)k,
```

and because $`k\in\{1,-1\}`$ is odd, $`\exp(\pi i\,E(v,u))=(-1)^{(n_1m_2-n_2m_1)k}=(-1)^{n_1m_2-n_2m_1}`$.

Next, for any $`w=r\omega_1+s\omega_2\in\Lambda_C`$ ($`r,s\in\mathbb Z`$), we have $`w/2\in\Lambda_C`$ if and only if $`r`$ and $`s`$ are both even: if $`(r\omega_1+s\omega_2)/2=p\omega_1+q\omega_2`$ with $`p,q\in\mathbb Z`$, then $`\mathbb R`$-linear independence of $`\omega_1,\omega_2`$ forces $`r=2p`$ and $`s=2q`$, and the converse is immediate. Thus $`\varepsilon_L(r\omega_1+s\omega_2)=1`$ when $`(r,s)\equiv(0,0)\pmod 2`$, and $`-1`$ otherwise. Comparing the classes of $`(m_1,m_2)`$ and $`(n_1,n_2)`$ in $`(\mathbb Z/2\mathbb Z)^2`$ yields three cases:

- If either $`(m_1,m_2)`$ or $`(n_1,n_2)`$ is $`(0,0)\pmod 2`$, then the corresponding sigma sign is $`1`$, $`n_1m_2-n_2m_1`$ is even so $`(-1)^{n_1m_2-n_2m_1}=1`$, and $`(m_1+n_1,m_2+n_2)`$ has the same class modulo $`2`$ as the other pair, so the identity holds.
- If $`(m_1,m_2)\equiv(n_1,n_2)\not\equiv(0,0)\pmod 2`$, then $`\varepsilon_L(u)=\varepsilon_L(v)=-1`$, $`(m_1+n_1,m_2+n_2)\equiv(0,0)\pmod 2`$ gives $`\varepsilon_L(u+v)=1`$, and $`n_1m_2-n_2m_1\equiv m_1m_2-m_2m_1=0\pmod 2`$ gives $`(-1)^{n_1m_2-n_2m_1}=1`$; both sides equal $`1`$.
- If $`(m_1,m_2)`$ and $`(n_1,n_2)`$ are distinct nonzero classes in $`(\mathbb Z/2\mathbb Z)^2`$, then their sum $`(m_1+n_1,m_2+n_2)`$ is the remaining nonzero class, so $`\varepsilon_L(u)=\varepsilon_L(v)=\varepsilon_L(u+v)=-1`$; moreover, any two distinct nonzero vectors in $`(\mathbb Z/2\mathbb Z)^2`$ are linearly independent over $`\mathbb Z/2\mathbb Z`$, so their determinant $`n_1m_2-n_2m_1`$ is odd and $`(-1)^{n_1m_2-n_2m_1}=-1`$; both sides equal $`-1`$.

This proves the semicharacter identity on $`\Lambda_C`$.

By the definition of a [CM lattice](../definitions/grh_cm_lattice.md), $`t+t\in\Lambda_C`$ and $`t\notin\Lambda_C`$; since also $`z\in\Lambda_C`$, applying the semicharacter identity to $`u=t+t`$ and $`v=z`$ gives

```math
\varepsilon_L(t+t+z)=\varepsilon_L(t+t)\,\varepsilon_L(z)\exp\bigl(\pi i\,E(z,t+t)\bigr).
```

Here $`\varepsilon_L(t+t)=-1`$ because $`(t+t)/2=t\notin\Lambda_C`$, and $`E(z,t+t)=2E(z,t)`$ by $`\mathbb R`$-bilinearity of $`E`$. Therefore $`\varepsilon_L(t+t+z)=-\varepsilon_L(z)\exp(2\pi i\,E(z,t))=-\chi_C(z)`$, and hence $`\chi_C(z)=-\varepsilon_L(t+t+z)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/CurveTheta.lean#L284-L285)

```lean
/-- For z in the lattice Λ of a CM datum, the multiplier `CMLattice.multiplier` of sections of
degree one is −1 at z if (2t + z)/2 ∈ Λ, and 1 otherwise. -/
lemma multiplier_eq_neg_sigmaSign : z ∈ C.Λ → C.multiplier z = -sigmaSign C.1 (C.t + C.t + z) := by
  simp_all [↓isAppellHumbert_hermitianForm.3, multiplier, -fieldEq]; grind
```
