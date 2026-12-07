---
type: lemma
title: "Divisibility by $\\tau$ from vanishing under Fontaine’s map at all positive Frobenius iterates"
status: draft
source:
  kind: note
depends_on: [lib_mu_ideal_intersection]
uses_definitions: [lib_fontaine_theta, lib_ainf_cyclotomic_elements]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "tau_dvd_of_theta_frobEnd"
  module: "Lib.PadicHodge.PeriodRings.ThetaKernel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/PeriodRings/ThetaKernel.lean"
  lines: "200-201"
  statement_hash: "f541d389e83e"
  proof_hash: "7f3edab4aba7"
---

## Statement

Let $`p`$ be a prime and let $`\mathcal O_C`$ be the ring of integers of $`\mathbb C_p`$. Put $`\mathcal O^\flat=\varprojlim_{x\mapsto x^p}\mathcal O_C/p\mathcal O_C`$ and $`A_{\inf}=W(\mathcal O^\flat)`$, the ring of $`p`$-typical Witt vectors. Let $`\varphi`$ be the Frobenius on $`A_{\inf}`$ induced by $`x\mapsto x^p`$ on $`\mathcal O^\flat`$, and let $`\theta\colon A_{\inf}\to\mathcal O_C`$ [↗](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md) be Fontaine’s map, which sends $`[x]`$ to $`x^\sharp`$. Write $`\tau=[\varepsilon^{1/p}]-1`$ [↗](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md), where $`\varepsilon=(1,\zeta_p,\zeta_{p^2},\ldots)`$ is the fixed compatible system in the tilt and brackets denote Teichmüller lifts. For every $`a\in A_{\inf}`$, if $`\theta(\varphi^{j+1}(a))=0`$ for every $`j\in\mathbb N`$, then $`\tau\mid a`$ in $`A_{\inf}`$.

## Proof

The cited [description](../library/bhatt_integral_padic_hodge/assets/lib_mu_ideal_intersection.md) of $`\mu A_{\inf}`$ as an intersection of Frobenius twists of $`\ker\theta`$ concerns $`\mu=[\varepsilon]-1`$ and the conditions $`\theta(\varphi^r(x))=0`$ for $`r\ge0`$; the statement concerns $`\tau=\varphi^{-1}(\mu)`$ and the shifted conditions, and we transfer by $`\varphi`$. Since $`\varphi`$ is the Witt vector Frobenius, $`\varphi([x])=[x^p]`$, and $`(\varepsilon^{1/p})^p=\varepsilon`$, we have
```math
\varphi(\tau)=[\varepsilon]-1=\mu .
```
Let $`a\in A_{\inf}`$ satisfy the hypothesis and put $`x=\varphi(a)`$. Then $`\theta(\varphi^r(x))=\theta(\varphi^{r+1}(a))=0`$ for every $`r\ge0`$, so the cited result gives $`\mu\mid x`$, that is, $`\varphi(\tau)\mid\varphi(a)`$. As $`\varphi`$ is a ring automorphism of $`A_{\inf}`$, it follows that $`\tau\mid a`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/PeriodRings/ThetaKernel.lean#L200-L201)

```lean
/-- If a in A_inf satisfies θ(φ^j a) = 0 for all j ≥ 1, then τ = [ε^{1/p}] − 1 divides a in
A_inf. -/
lemma tau_dvd_of_theta_frobEnd (h : ∀ j, theta (frobEnd^[j + 1] a) = 0) : tau ∣ a := (map_dvd_iff
  (MulEquiv.ofBijective _ frobEnd_bijective)).1 (frobEnd_tau ▸ mu_dvd_of_theta_frobEnd h)
```
