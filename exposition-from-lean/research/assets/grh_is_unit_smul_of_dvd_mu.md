---
type: lemma
title: "Frobenius and Galois translates of divisors of μ are units after localization"
status: draft
source:
  kind: note
depends_on: [lib_frobenius_xi_p_unit_amax, grh_tau_dvd_of_theta_frob_end, grh_period_ring_actions]
uses_definitions: [lib_amax_bmax, grh_eps_root, lib_fontaine_theta, grh_eps_pow, lib_tilt_oc]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isUnit_smul_of_dvd_mu"
  module: "Lib.PadicHodge.PeriodRings.AmaxStructure"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/PeriodRings/AmaxStructure.lean"
  lines: "246-250"
  statement_hash: "a46c411467b2"
  proof_hash: "59d4456814ae"
---

## Statement

Let $`p\in\mathbb N`$ be prime. Put $`A_{\inf}=W(\mathcal O^\flat)`$, where $`\mathcal O^\flat=\varprojlim_{x\mapsto x^p}\mathcal O_{C}/p`$. For the fixed element $`\varepsilon^{1/p}`$ of $`\mathcal O^\flat`$, write $`[\cdot]`$ for the Teichmüller lift and set $`\mu=[\varepsilon]-1`$ and $`\xi=\sum_{i=0}^{p-1}[\varepsilon^{1/p}]^i`$, where $`\varepsilon=(\varepsilon^{1/p})^p`$. Let $`A_{\max}`$ be the $`p`$-adic completion of $`A_{\inf}[X]/(pX-\xi)`$, let $`B^+=A_{\max}[1/p]`$, and let $`B_{\mathrm{cris}}=B^+[1/\mu]`$, where $`\mu`$ in the localization denotes its image in $`B^+`$. For every $`m=(n,g)\in\mathbb N\times G_p`$, where $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$, and every $`a\in A_{\inf}`$, if $`a\mid\mu`$ in $`A_{\inf}`$, then the image of $`m\cdot a=\varphi^n(g(a))`$ under the canonical map $`A_{\inf}\to B_{\mathrm{cris}}`$ is a unit. Here $`\varphi`$ is the Frobenius endomorphism of $`A_{\inf}`$.

## Proof

Write $`\iota\colon A_{\inf}\to B^+`$ for the canonical map and $`\tau=[\varepsilon^{1/p}]-1`$. Since the Witt vector Frobenius $`\varphi`$ is a ring endomorphism satisfying $`\varphi([x])=[x^p]=[x]^p`$ and $`(\varepsilon^{1/p})^p=\varepsilon`$, we have $`\varphi(\tau)=[\varepsilon]-1=\mu`$; the geometric-sum identity also gives $`\xi\tau=\bigl(\sum_{i=0}^{p-1}[\varepsilon^{1/p}]^i\bigr)([\varepsilon^{1/p}]-1)=[\varepsilon^{1/p}]^p-1=\mu`$. Fix $`m=(n,g)`$ and $`a\mid\mu`$. By [part 7 of the period-ring actions](grh_period_ring_actions.md), $`G_p`$ acts on $`A_{\inf}`$ by unital ring endomorphisms via $`g\mapsto(0,g)`$, so $`g(a)\mid g(\mu)`$. Because $`\mathbb N\times G_p`$ is a product monoid, $`\varphi`$ commutes with the $`G_p`$-action on $`A_{\inf}`$, and hence $`\varphi^r(h(x))=h(\varphi^r(x))`$ for every $`r\in\mathbb N`$, $`h\in G_p`$, and $`x\in A_{\inf}`$.

We next show that $`g(\tau)\mid\tau`$ in $`A_{\inf}`$. Let $`\theta\colon A_{\inf}\to\mathcal O_C`$ be [Fontaine's map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md), which is a $`G_p`$-equivariant ring homomorphism with $`\theta([x])=x^\sharp`$. By the definition of the [chosen cyclotomic element](../definitions/grh_eps_root.md) $`\varepsilon^{1/p}`$, the element $`\varepsilon=(\varepsilon^{1/p})^p`$ satisfies $`\varepsilon^\sharp=1`$. For every $`j\in\mathbb N`$, applying $`\varphi`$ repeatedly to $`\varphi(\tau)=\mu=[\varepsilon]-1`$ gives $`\varphi^{j+1}(\tau)=\varphi^j(\mu)=[\varepsilon]^{p^j}-1`$. By commutation of $`\varphi^{j+1}`$ with $`g^{-1}`$ and $`G_p`$-equivariance of $`\theta`$,

```math
\theta\bigl(\varphi^{j+1}(g^{-1}(\tau))\bigr)=\theta\bigl(g^{-1}(\varphi^j(\mu))\bigr)=g^{-1}\bigl(\theta([\varepsilon]^{p^j}-1)\bigr)=g^{-1}\bigl((\varepsilon^\sharp)^{p^j}-1\bigr)=g^{-1}(1^{p^j}-1)=0.
```

For each $`r\ge 0`$, let $`u_r=\varepsilon^{1/p^r}`$ be the value of the [chosen rational-character lift](../definitions/grh_eps_pow.md) at $`1/p^r`$, and put $`\zeta_{p^r}=u_r^\sharp`$. The lift is a homomorphism, so $`u_{r+1}^p=u_r`$ and $`u_r^{p^r}=u_0=\varepsilon`$. Taking untilts gives $`\zeta_{p^{r+1}}^p=\zeta_{p^r}`$, and the denominator of $`1/p^r`$ gives $`\zeta_{p^r}`$ exact order $`p^r`$, including $`\zeta_1=1`$. Since Frobenius on the tilt is bijective, $`u_r`$ is the unique $`p^r`$-th root of $`\varepsilon`$. By the [inverse-limit description of the tilt](../library/fontaine_corps_periodes_padiques/definitions/lib_tilt_oc.md), its untilt $`\zeta_{p^r}`$ reduces modulo $`p`$ to the $`r`$-th coordinate of $`\varepsilon`$. Thus this compatible primitive system represents $`\varepsilon`$, and its $`p`$-th root in the tilt is $`u_1`$. The divisor in the following criterion is therefore $`[u_1]-1=\tau`$.

Applying [divisibility](grh_tau_dvd_of_theta_frob_end.md) by $`\tau`$ from vanishing under Fontaine's map at all positive Frobenius iterates to $`g^{-1}(\tau)\in A_{\inf}`$ gives $`\tau\mid g^{-1}(\tau)`$ in $`A_{\inf}`$. Acting by the ring endomorphism $`g`$ preserves divisibility and yields $`g(\tau)\mid g(g^{-1}(\tau))=\tau`$. Applying $`\varphi`$ preserves this divisibility, and commutation of $`\varphi`$ with $`g`$ gives

```math
g(\mu)=\varphi(g(\tau))\mid\varphi(\tau)=\mu.
```

Thus $`g(a)\mid\mu`$ in $`A_{\inf}`$, and applying $`\iota`$ gives $`\iota(g(a))\mid\iota(\mu)`$ in $`B^+`$.

We show by induction on $`k\in\mathbb N`$ that $`\iota(\varphi^k(g(a)))\mid\iota(\mu)`$ in $`B^+`$. The preceding divisibility is the case $`k=0`$. For the induction step, by [parts 3 and 5 of the period-ring actions](grh_period_ring_actions.md), $`\mathbb N\times G_p`$ acts on $`B^+`$ by unital ring endomorphisms compatibly with $`A_{\inf}`$-scalars. Let $`\varphi_+`$ denote the action of $`(1,1)`$ on $`B^+`$; scalar compatibility at $`1\in B^+`$ yields $`\varphi_+(\iota(x))=\varphi_+(x\cdot 1)=\varphi(x)\cdot\varphi_+(1)=\iota(\varphi(x))`$ for every $`x\in A_{\inf}`$, so $`\varphi_+\circ\iota=\iota\circ\varphi`$. Applying $`\varphi_+`$ to the induction hypothesis and using $`\mu=\xi\tau`$ and $`\varphi(\tau)=\mu`$ gives

```math
\iota(\varphi^{k+1}(g(a)))\mid\iota(\varphi(\mu))=\iota(\varphi(\xi))\,\iota(\mu).
```

Since $`\varphi(\xi)`$ [is associated](../library/colmez_theorie_iwasawa_representations/assets/lib_frobenius_xi_p_unit_amax.md) to $`p`$ in $`A_{\max}`$, the element $`\iota(\varphi(\xi))`$ divides the image of $`p`$ in $`B^+`$. That image is a unit because $`B^+`$ inverts $`p`$. In a commutative ring, if $`xy=u`$ with $`u`$ a unit, then $`yu^{-1}`$ is an inverse for $`x`$. Hence $`\iota(\varphi(\xi))`$ is a unit. Multiplying the displayed divisibility witness by its inverse gives $`\iota(\varphi^{k+1}(g(a)))\mid\iota(\mu)`$, completing the induction.

Taking $`k=n`$ and mapping to $`B_{\mathrm{cris}}`$, the image of $`\varphi^n(g(a))`$ divides the image of $`\mu`$, which is a unit in this localization. The same fact about divisors of units shows that the image of $`\varphi^n(g(a))`$ is a unit. By the definition of the action of a Frobenius–Galois pair, this is the image of $`m\cdot a`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/PeriodRings/AmaxStructure.lean#L246-L250)

```lean
/-- If a in A_inf divides μ, then for every m = (n, g) in ℕ × G_p the image of φ^n g(a) in B =
B^+[1/μ] is a unit. -/
lemma isUnit_smul_of_dvd_mu {a} (h : a ∣ mu) : IsUnit (↑(m • a) : Bcris) := @FrobGal.smul_def .. ▸
  isUnit_of_dvd (mu : BPlus) (Iterate.rec _ (map_dvd _ (by grw [← toRingHom_apply, h,
  toRingHom_apply, ← frobEnd_tau, smul_frobEnd, associated_smul_tau.dvd])) (fun _ ↦ (isUnit_of_dvd _
  associated_p_frobEnd_xi.dvd').dvd_mul_left.1 ∘ (by simpa [← xi_mul_tau] using! map_dvd frobEnd ·))
  _)
```
