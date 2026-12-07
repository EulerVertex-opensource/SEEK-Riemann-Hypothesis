---
type: lemma
title: "Semilinear evaluation on integer powers of a Frobenius unit"
status: draft
source:
  kind: note
depends_on: [grh_frob_e_unit_pow_smul, grh_p_not_dvd_frob_e, grh_period_ring_actions, lib_ker_theta_generated_by_xi, lib_ker_theta_generator_criterion]
uses_definitions: [grh_jump_lattice_value_at, grh_frob_e_unit, grh_kummer_chart_coeffs, grh_frob_e, grh_bd_r_plus_2, grh_theta_amax, lib_ainf, lib_tilt_oc, lib_fontaine_theta, lib_amax_bmax]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.valueAt_frobEUnit_zpow_smul"
  module: "Lib.PadicHodge.WachGamma.Letters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/Letters.lean"
  lines: "128-130"
  statement_hash: "e61e58ead212"
  proof_hash: "34ffafdfad4b"
---

## Statement

Let $`p`$ be a prime and let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image. Fix a Kummer chart $`k`$ for $`\Gamma`$, a [coefficient datum](../definitions/grh_kummer_chart_coeffs.md) $`O`$ for $`k`$, and a jump lattice $`L`$ over $`O`$. Write $`T`$ for the underlying lattice and put $`M=W(C^\flat)\otimes_{\mathbb Z_p}T`$, where $`C^\flat=\mathrm{Frac}(\mathcal O_C^\flat)`$. Scalars from $`W(C^\flat)`$ act on the first tensor factor, and $`A_{\inf}=W(\mathcal O_C^\flat)`$ acts through its structure map to $`W(C^\flat)`$.

Fix $`a,b\in\mathbb N`$, $`n\in\mathbb Z`$, and an $`A_{\inf}`$-linear map $`\mu\colon M\to B_{\mathrm{dR}}`$. Let $`E_b`$ be the element $`\varphi^b(E)`$ [↗](../definitions/grh_frob_e.md) of the chart ring, viewed in $`A_{\inf}`$, and let $`u_b\in W(C^\flat)^\times`$ be its image as a unit, $`\varphi^b(E)\in W(C^\flat)^\times`$ [↗](../definitions/grh_frob_e_unit.md); we keep the letters $`E_b`$ and $`u_b`$ to distinguish the two. <!-- lean-cleanup: notation clash --> Write $`\psi_a\colon A_{\inf}\to B_{\mathrm{dR}}`$ for inverse Frobenius $`\varphi^{-a}`$ followed by the structure map, and write $`\mu\circ\varphi^{-a}`$ [↗](../definitions/grh_jump_lattice_value_at.md) for the inverse-Frobenius twist of $`\mu`$, with inverse Frobenius acting on the first tensor factor of $`M`$. Then for every $`x\in M`$,
```math
(\mu\circ\varphi^{-a})(u_b^n\cdot x)=\psi_a(E_b)^n (\mu\circ\varphi^{-a})(x).
```
The left-hand power is taken in the unit group and the right-hand power in $`B_{\mathrm{dR}}`$. The scalar $`\psi_a(E_b)`$ is nonzero, so negative powers on the right are ordinary inverse powers.

## Proof

By the definition of [the inverse-Frobenius twist](../definitions/grh_jump_lattice_value_at.md), the map $`\mu\circ\varphi^{-a}`$ is semilinear along the ring homomorphism $`\psi_a\colon A_{\inf}\to B_{\mathrm{dR}}`$. For $`m\in\mathbb N`$, the [scalar action of powers of the Frobenius unit](grh_frob_e_unit_pow_smul.md) gives $`u_b^m\cdot x=E_b^m\cdot x`$, so
```math
(\mu\circ\varphi^{-a})(u_b^m\cdot x)=(\mu\circ\varphi^{-a})(E_b^m\cdot x)=\psi_a(E_b^m)\,(\mu\circ\varphi^{-a})(x)=\psi_a(E_b)^m\,(\mu\circ\varphi^{-a})(x),
```
which settles the case $`n\ge0`$. For $`n=-m<0`$ with $`m\in\mathbb N`$ positive, applying the nonnegative case to $`u_b^{-m}\cdot x`$ yields
```math
(\mu\circ\varphi^{-a})(x)=(\mu\circ\varphi^{-a})\bigl(u_b^m\cdot(u_b^{-m}\cdot x)\bigr)=\psi_a(E_b)^m\,(\mu\circ\varphi^{-a})(u_b^{-m}\cdot x).
```
It therefore suffices to show that $`\psi_a(E_b)\ne0`$ in the field $`B_{\mathrm{dR}}`$, so that we may divide by $`\psi_a(E_b)^m`$.

By [nondivisibility of Frobenius iterates](grh_p_not_dvd_frob_e.md) of $`E`$ by $`p`$, $`p\nmid E_b`$ in $`A_{\inf}`$, hence $`E_b\ne0`$. Because the Witt-vector Frobenius $`\varphi`$ is a ring automorphism of $`A_{\inf}`$ ([Fontaine's ring](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md) $`A_{\inf}`$), it follows that $`\varphi^{-a}(E_b)\ne0`$. It remains to prove that the structure map $`A_{\inf}\to B_{\mathrm{dR}}`$ is injective.

Let $`\xi\in A_{\inf}`$ be the generator of $`\ker\theta`$ from [the theorem](../library/bhatt_integral_padic_hodge/assets/lib_ker_theta_generated_by_xi.md) that $`\xi`$ generates $`\ker\theta`$, and form $`A_{\max}=(A_{\inf}[X]/(pX-\xi))^\wedge_{(p)}`$, $`B^+=A_{\max}[1/p]`$, and $`B_{\mathrm{dR}}^+=(B^+)^\wedge_{(\xi)}`$ as in [the definitions](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) of $`A_{\max}`$ and $`B^+`$ and [the positive de Rham period ring](../definitions/grh_bd_r_plus_2.md). We establish injectivity along the factorization $`A_{\inf}\to A_{\max}\to B^+\to B_{\mathrm{dR}}^+\to B_{\mathrm{dR}}`$.

First, in [the tilt](../library/fontaine_corps_periodes_padiques/definitions/lib_tilt_oc.md) $`\mathcal O_C^\flat`$, the map $`x\mapsto x^\sharp\in\mathcal O_C`$ is multiplicative and $`x\mapsto((x^{1/p^j})^\sharp)_{j\ge0}`$ identifies $`\mathcal O_C^\flat`$ with compatible $`p`$-power-root sequences in the integral domain $`\mathcal O_C`$; hence $`x^\sharp=0`$ forces $`x=0`$, so $`\mathcal O_C^\flat`$ is an integral domain and the valuation $`v^\flat(x)=v_p(x^\sharp)`$ is additive on products, nonnegative on $`\mathcal O_C^\flat`$, and finite on nonzero elements. Since $`A_{\inf}`$ is $`p`$-torsion-free and $`p`$-adically complete with $`A_{\inf}/pA_{\inf}=\mathcal O_C^\flat`$ ([Fontaine's ring](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md) $`A_{\inf}`$), $`p`$ is a prime element of $`A_{\inf}`$. By [the criterion for generators](../library/fontaine_corps_periodes_padiques/assets/lib_ker_theta_generator_criterion.md) of $`\ker\theta`$, the reduction $`\bar\xi\in\mathcal O_C^\flat`$ satisfies $`v^\flat(\bar\xi)=1`$, so $`p\nmid\xi`$ in $`A_{\inf}`$. Setting $`A_0=A_{\inf}[X]/(pX-\xi)`$, if $`pf(X)=(pX-\xi)g(X)`$ in $`A_{\inf}[X]`$ then primality of $`p`$ in $`A_{\inf}[X]`$ and $`p\nmid(pX-\xi)`$ give $`p\mid g(X)`$, and cancelling $`p`$ shows $`f=0`$ in $`A_0`$. Thus $`A_0`$ is $`p`$-torsion-free. Its $`p`$-adic completion $`A_{\max}=\varprojlim_{j\ge1}A_0/p^jA_0`$ is therefore $`p`$-torsion-free (if $`p(x_j+p^jA_0)=0`$ then $`px_{j+1}\in p^{j+1}A_0`$, so $`x_{j+1}\in p^jA_0`$ and hence $`x_j\in p^jA_0`$) and $`p`$-adically separated, and the surjective projection $`A_{\max}\to A_0/pA_0`$ has kernel $`pA_{\max}`$ (if $`x_1\in pA_0`$ then $`x_j=py_j`$ for all $`j`$, and $`p`$-torsion-freeness of $`A_0`$ makes $`(y_{j+1}+p^jA_0)_{j\ge1}\in A_{\max}`$ a preimage under multiplication by $`p`$), giving an isomorphism
```math
A_{\max}/pA_{\max}\cong A_0/pA_0\cong (A_{\inf}/(p,\xi))[X].
```
Because $`X^n`$ is a non-zero-divisor in $`(A_{\inf}/(p,\xi))[X]`$ for every $`n\in\mathbb N`$, induction on $`r`$ using $`p`$-torsion-freeness of $`A_{\max}`$ shows that $`p^r\mid X^n y`$ in $`A_{\max}`$ implies $`p^r\mid y`$ in $`A_{\max}`$.

We now show that $`A_{\inf}\to A_{\max}`$ is injective. We prove by induction on $`m\in\mathbb N`$ that if $`a\in A_{\inf}`$ satisfies $`p^m\mid a`$ in $`A_{\max}`$, then $`a\in(p,\xi)^m`$ in $`A_{\inf}`$. The case $`m=0`$ is immediate. If $`p^{m+1}\mid a`$ in $`A_{\max}`$, applying [Fontaine's map](../definitions/grh_theta_amax.md) on $`A_{\max}`$, which extends the surjective map $`\theta\colon A_{\inf}\to\mathcal O_C`$ [↗](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md), yields $`p^{m+1}\mid\theta(a)`$ in $`\mathcal O_C`$. Choose $`c\in A_{\inf}`$ with $`\theta(a)=p^{m+1}\theta(c)`$; then $`a-p^{m+1}c\in\ker\theta=\xi A_{\inf}`$, so $`a-p^{m+1}c=\xi s`$ for some $`s\in A_{\inf}`$. In $`A_{\max}`$ we have $`\xi=pX`$, hence $`p^{m+1}\mid pXs`$; cancelling $`p`$ gives $`p^m\mid Xs`$, so $`p^m\mid s`$ in $`A_{\max}`$ by the preceding observation, whence $`s\in(p,\xi)^m`$ by induction and $`a=p^{m+1}c+\xi s\in(p,\xi)^{m+1}`$. If $`r\in A_{\inf}`$ maps to $`0`$ in $`A_{\max}`$, then $`p^m\mid r`$ in $`A_{\max}`$ for all $`m`$, so $`r\in\bigcap_{m\ge0}(p,\xi)^m`$. If $`r\ne0`$, $`p`$-adic separation of $`A_{\inf}`$ lets us write $`r=p^k r_0`$ with $`k\in\mathbb N`$ and $`p\nmid r_0`$. For each $`n\ge1`$, every generator $`p^i\xi^j`$ ($`i+j=k+n`$) of $`(p,\xi)^{k+n}`$ lies in $`p^{k+1}A_{\inf}`$ or $`\xi^n A_{\inf}`$, so $`p^k r_0=p^{k+1}u+\xi^n v`$ for some $`u,v\in A_{\inf}`$. Since $`p`$ is prime in $`A_{\inf}`$ and $`p\nmid\xi`$, we obtain $`p^k\mid v`$; cancelling $`p^k`$ gives $`r_0-pu=\xi^n v'`$ for some $`v'\in A_{\inf}`$, and reducing modulo $`p`$ gives $`\bar r_0=\bar\xi^n\bar v'`$ in $`\mathcal O_C^\flat`$. Since $`\bar r_0\ne0`$, we have $`\bar v'\ne0`$ and hence $`v^\flat(\bar r_0)=n\,v^\flat(\bar\xi)+v^\flat(\bar v')\ge n`$ for every $`n\ge1`$, contradicting $`v^\flat(\bar r_0)<\infty`$. Thus $`r=0`$, so $`A_{\inf}\to A_{\max}`$ is injective.

Next, because $`A_{\max}`$ is $`p`$-torsion-free, the localization map $`A_{\max}\to B^+=A_{\max}[1/p]`$ is injective, and hence so is $`A_{\inf}\to B^+`$. To see that $`B^+\to B_{\mathrm{dR}}^+=\varprojlim_{n\ge1}B^+/(\xi)^n`$ is injective, suppose $`y\in B^+`$ maps to $`0`$ in $`B_{\mathrm{dR}}^+`$, so $`\xi^n\mid y`$ in $`B^+`$ for every $`n\ge1`$. If $`y\ne0`$, choose $`m\in\mathbb N`$ and $`b\in A_{\max}`$ with $`p^m y=b`$ in $`B^+`$ (identifying $`A_{\max}`$ with its image in $`B^+`$). Since $`b\ne0`$ and $`A_{\max}`$ is $`p`$-adically separated, write $`b=p^k c`$ with $`c\in A_{\max}`$ and $`p\nmid c`$. For each $`n\ge1`$, $`\xi^n\mid p^k c`$ in $`B^+`$ and $`\xi=pX`$ with $`p\in(B^+)^\times`$ give $`c=X^n w`$ for some $`w\in B^+`$. Picking $`r\in\mathbb N`$ and $`d\in A_{\max}`$ with $`p^r w=d`$ yields $`p^r c=X^n d`$ in $`A_{\max}`$ (by injectivity of $`A_{\max}\to B^+`$), so $`p^r\mid d`$ and cancelling $`p^r`$ gives $`X^n\mid c`$ in $`A_{\max}`$. Reducing modulo $`p`$ shows that the nonzero polynomial $`\bar c\in(A_{\inf}/(p,\xi))[X]`$ is divisible by $`X^n`$ for every $`n\ge1`$, which is impossible since all coefficients of $`\bar c`$ would vanish. Therefore $`y=0`$, so $`B^+\to B_{\mathrm{dR}}^+`$ is injective, and the composite $`A_{\inf}\to B_{\mathrm{dR}}^+`$ is injective; that is, $`A_{\inf}`$ acts faithfully on the $`A_{\inf}`$-algebra $`B_{\mathrm{dR}}^+`$.

Finally, by part 14 of [Frobenius, Galois actions, and scalar structures on the period rings](grh_period_ring_actions.md), faithfulness of $`A_{\inf}`$ on $`B_{\mathrm{dR}}^+`$ implies that $`A_{\inf}`$ acts faithfully on $`B_{\mathrm{dR}}=\mathrm{Frac}(B_{\mathrm{dR}}^+)`$. Evaluating the scalar action at $`1\in B_{\mathrm{dR}}`$ shows that the structure map $`A_{\inf}\to B_{\mathrm{dR}}`$ is injective. Hence $`\psi_a(E_b)\ne0`$, completing the proof.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/Letters.lean#L128-L130)

```lean
lemma valueAt_frobEUnit_zpow_smul : ∀ x, valueAt a μ (k.frobEUnit b ^ n • x) =
  phiInvToBdR a (k.frobE b) ^ n * valueAt a μ x := (MulAction.surjective
  (k.frobEUnit b ^ (-n).toNat)).forall.2 (by cases n <;> simp [↓smul_smul, frobEUnit_pow_smul])
```
