---
type: lemma
title: "A Weil-pair Frobenius fixes every period fixed near the identity"
status: draft
source:
  kind: note
depends_on: [grh_exists_witt_coeff_of_is_chart_of, grh_exists_kummer_chart, grh_b_plus_is_domain, lib_infinite_galois_theory, lib_bdr_plus_complete_dvr, lib_continuity_galois_action_cp_cyclotomic, grh_period_ring_actions, grh_is_unit_smul_of_dvd_mu]
uses_definitions: [grh_the_prime, grh_over_gp, grh_frob_gal, grh_kummer_chart, grh_is_chart_of, grh_lift_chart, grh_fixes_lambda, grh_bd_r_plus_2, lib_amax_bmax, lib_ainf, lib_ainf_cyclotomic_elements, lib_fontaine_theta, lib_bdr_plus]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsWeilPair.smul_eq_of_fixed_nearOne"
  module: "Lib.PadicHodge.Crystalline.RegularityFrobenius"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/RegularityFrobenius.lean"
  lines: "116-123"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md), let $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$, and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p`$ with open image. Write $`B=B_{\mathrm{cris}}`$ (Colmez's $`B_{\max}`$), with its Frobenius $`\varphi`$ and its $`G_p`$-action.

Let $`s\in\Gamma`$ and $`m\in\mathbb N`$ be such that $`(j(s),m)`$ is a Weil pair, that is, $`j(s)^{-1}`$ stabilizes the valuation ring of $`\overline{\mathbb Q}_p`$ and acts on its residue field as the $`p^m`$-power map. Let $`b\in B`$, and suppose there is a neighborhood $`U`$ of $`1`$ in $`G_p`$ such that $`j(g)\cdot b=b`$ for every $`g\in\Gamma`$ with $`j(g)\in U`$. Then

```math
\varphi^m\bigl(j(s)\cdot b\bigr)=b .
```

## Proof

The idea: a period fixed near $`1`$ is, up to a power of $`p`$, the image of a Witt vector over a finite field $`\mathbb F_{p^f}\subseteq\mathcal O^\flat`$. The operator $`\varphi^m j(s)`$ moves the Witt coordinates of such a vector inside $`\mathbb F_{p^f}`$. The Weil-pair condition says that it acts trivially modulo the maximal ideal of $`\mathcal O^\flat`$, and $`\mathbb F_{p^f}`$ meets that ideal only in $`0`$. So the operator fixes the Witt vector, hence the period.

**Step 0 (notation and conventions).** Write $`g=j(s)\in G_p`$. Let $`\mathcal O_C`$ be the ring of integers of $`\mathbb C_p`$ and $`|\cdot|`$ its absolute value, and let $`\mathcal O^\flat=\varprojlim_{x\mapsto x^p}\mathcal O_C/p\mathcal O_C`$. An element $`x\in\mathcal O^\flat`$ is a sequence $`(x_k)_{k\ge0}`$ in $`\mathcal O_C/p`$ with $`x_{k+1}^p=x_k`$. The ring $`\mathcal O_C/p`$ has characteristic $`p`$, and so does $`\mathcal O^\flat`$. By [the continuity result](../library/fontaine_padic_galois_representations/assets/lib_continuity_galois_action_cp_cyclotomic.md), every $`h\in G_p`$ extends uniquely to an isometric field automorphism of $`\mathbb C_p`$. So $`h`$ preserves $`\mathcal O_C`$ and $`p\mathcal O_C`$, and it acts on $`\mathcal O^\flat`$ coordinatewise by $`(h\cdot x)_k=h(x_k)`$. This is the action through the tilt used in [the definition](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md) of $`A_{\inf}`$ and [the definition of fixing](../definitions/grh_fixes_lambda.md) $`W(\mathbb F_{p^f})`$.

Let $`D=(\varphi^m,g)`$ be the element of the [Frobenius–Galois monoid](../definitions/grh_frob_gal.md). It acts as $`\varphi^m\circ g`$, and the statement asks to show $`D\cdot b=b`$. On $`\mathcal O^\flat`$, $`D`$ acts by the ring endomorphism

```math
\tau(x)=(g\cdot x)^{p^m}.
```

On $`A_{\inf}=W(\mathcal O^\flat)`$, $`G_p`$ acts by functoriality of Witt vectors. The Frobenius $`\varphi(\sum p^k[x_k])=\sum p^k[x_k^p]`$ is the Witt vector map of $`x\mapsto x^p`$. Hence $`D`$ acts on $`A_{\inf}`$ as the Witt vector map $`W(\tau)`$: in Witt coordinates, $`(D\cdot a)_k=\tau(a_k)`$. Write $`\iota_+\colon A_{\inf}\to B^+`$ for the canonical map through $`A_{\max}`$ into $`B^+=A_{\max}[1/p]`$ ([definition](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) of $`B_{\max}`$), $`\lambda\colon B^+\to B=B^+[1/\mu]`$ for the localization map at $`\iota_+(\mu)`$ with $`\mu=[\varepsilon]-1`$, and $`\iota=\lambda\circ\iota_+\colon A_{\inf}\to B`$. By [parts 3 and 5 of the period-ring actions](grh_period_ring_actions.md), the Frobenius–Galois monoid $`M=\mathbb N\times G_p`$ acts on $`B^+`$ by unital ring endomorphisms compatibly with $`A_{\inf}`$-scalars; evaluating scalar compatibility at $`1\in B^+`$ gives $`m'\cdot\iota_+(a)=\iota_+(m'\cdot a)`$ for every $`m'\in M`$ and $`a\in A_{\inf}`$. Applying [Frobenius and Galois translates of divisors](grh_is_unit_smul_of_dvd_mu.md) of $`\mu`$ are units after localization to $`a=\mu`$ (since $`\mu\mid\mu`$ in $`A_{\inf}`$) shows that $`\lambda(m'\cdot\iota_+(\mu))=\iota(m'\cdot\mu)`$ is a unit in $`B`$ for every $`m'\in M`$. By the universal property of the localization $`B=B^+[1/\mu]`$, each composite $`B^+\xrightarrow{m'\cdot(-)}B^+\xrightarrow{\lambda}B`$ extends uniquely to a unital ring endomorphism of $`B`$ satisfying $`m'\cdot\lambda(y)=\lambda(m'\cdot y)`$ for all $`y\in B^+`$. Because ring endomorphisms of $`B^+[1/\mu]`$ are determined on the image of $`\lambda`$, the identity and composition laws on $`B^+`$ transfer to $`B`$, so $`M`$ acts on $`B`$ by unital ring endomorphisms and satisfies $`m'\cdot\iota(a)=m'\cdot\lambda(\iota_+(a))=\lambda(m'\cdot\iota_+(a))=\lambda(\iota_+(m'\cdot a))=\iota(m'\cdot a)`$ for all $`a\in A_{\inf}`$. Taking $`m'=D`$ shows that $`D`$ acts on $`B`$ by a unital ring endomorphism and yields the identity (0.1):

```math
D\cdot\iota(a)=\iota(D\cdot a)\qquad(a\in A_{\inf}).
```

For $`f\ge1`$ put $`\mathbb F_{p^f}=\{x\in\mathcal O^\flat:x^{p^f}=x\}`$. This is a subring, because $`x\mapsto x^{p^f}`$ is a ring endomorphism in characteristic $`p`$. Let $`\iota_f\colon W(\mathbb F_{p^f})\to A_{\inf}`$ be the Witt vector map of the inclusion. In coordinates, $`\iota_f(w)`$ has Witt coordinates $`(w_k)_k`$, viewed in $`\mathcal O^\flat`$.

**Claim 1.** (a) The image of $`p`$ in $`B`$ is a unit. (b) $`1\ne0`$ in $`B`$.

*Proof.* (a) $`B^+=A_{\max}[1/p]`$ is the localization at the powers of $`p`$, so $`p`$ is a unit of $`B^+`$. It stays a unit in $`B=B^+[1/\mu]`$, where $`\mu=[\varepsilon]-1`$.

(b) Let $`\kappa\colon B^+\to B_{\mathrm{dR}}^+`$ be the completion map of the [positive de Rham ring](../definitions/grh_bd_r_plus_2.md), a ring homomorphism. By the identification recorded in that definition, $`\kappa\circ\iota_+`$ is the canonical map $`A_{\inf}\to B_{\mathrm{dR}}^+`$ into the [standard ring](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr_plus.md). Its composite with $`\theta\colon B_{\mathrm{dR}}^+\to\mathbb C_p`$ is [Fontaine's map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md) $`\theta`$. By the [definition of the cyclotomic elements](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md), $`\mu=\xi\cdot([\varepsilon^{1/p}]-1)`$ in $`A_{\inf}`$.

By [the structure theorem](../library/fontaine_corps_periodes_padiques/assets/lib_bdr_plus_complete_dvr.md) for $`B_{\mathrm{dR}}^+`$, $`B_{\mathrm{dR}}^+`$ is a discrete valuation ring with residue map $`\theta`$, whose maximal ideal is generated by $`\kappa\iota_+(\xi)`$. A discrete valuation ring is not a field, so $`\kappa\iota_+(\xi)\ne0`$. Also $`\theta(\kappa\iota_+([\varepsilon^{1/p}]-1))=\zeta_p-1\ne0`$, so $`\kappa\iota_+([\varepsilon^{1/p}]-1)`$ is a unit of the local ring $`B_{\mathrm{dR}}^+`$. Hence $`\kappa\iota_+(\mu)\ne0`$, and therefore $`\iota_+(\mu)\ne0`$ in $`B^+`$.

By [the domain lemma](grh_b_plus_is_domain.md), $`B^+`$ is an integral domain. So no power of $`\iota_+(\mu)`$ vanishes. In the localization $`B=B^+[1/\mu]`$ we have $`1=0`$ only if $`\iota_+(\mu)^k\cdot1=0`$ in $`B^+`$ for some $`k`$. This does not happen, so $`1\ne0`$ in $`B`$. $`\square`$

**Claim 2 (Witt ratio with denominator $`1`$).** There are $`f\ge1`$, $`n\in\mathbb N`$ and $`w\in W(\mathbb F_{p^f})`$ with

```math
p^n\,b=\iota(\iota_f(w))\quad\text{in }B .
```

*Proof.* By hypothesis there is a neighbourhood $`U_0`$ of $`1`$ in $`G_p`$ such that $`j(h')\cdot b=b`$ for every $`h'\in\Gamma`$ with $`j(h')\in U_0`$. The image $`j(\Gamma)`$ is open and contains $`1`$, so $`N=U_0\cap j(\Gamma)`$ is a neighbourhood of $`1`$. Every $`h\in N`$ equals $`j(h')`$ for some $`h'\in\Gamma`$ with $`j(h')\in U_0`$. Hence $`h\cdot b=b`$ for all $`h\in N`$.

By [infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md) for $`\overline{\mathbb Q}_p/\mathbb Q_p`$, the cosets $`\sigma\mathrm{Gal}(\overline{\mathbb Q}_p/M')`$ with $`M'`$ finite over $`\mathbb Q_p`$ form a basis of the topology of $`G_p`$. So $`N`$ contains such a coset $`O`$ with $`1\in O`$. Then $`\sigma^{-1}\in\mathrm{Gal}(\overline{\mathbb Q}_p/M')`$, so $`O=U:=\mathrm{Gal}(\overline{\mathbb Q}_p/M')`$. This is an open subgroup of $`G_p`$ contained in $`N`$.

The inclusion $`\mathrm{incl}\colon U\to G_p`$ is a homomorphism with open image, so $`(U,\mathrm{incl})`$ is a [group](../definitions/grh_over_gp.md) over $`G_p`$. By [the existence of a Kummer chart](grh_exists_kummer_chart.md) there is a [Kummer chart](../definitions/grh_kummer_chart.md) for $`(U,\mathrm{incl})`$. It has an underlying [chart](../definitions/grh_lift_chart.md) $`c_0`$ with positive integer $`f`$ and a subgroup $`U'\le U`$. By the definition of a Kummer chart, $`c_0`$ is a chart for $`\mathrm{incl}|_{U'}`$. That is, every $`h\in G_p`$ that fixes $`\iota_f(W(\mathbb F_{p^f}))`$ pointwise and fixes $`\theta(z)`$ lies in $`U'`$. Since $`U'\subseteq U=\mathrm{incl}(U)`$, $`c_0`$ is also a [chart](../definitions/grh_is_chart_of.md) for $`\mathrm{incl}`$.

Now apply [the Witt-coefficient lemma](grh_exists_witt_coeff_of_is_chart_of.md) to the group $`U`$ over $`G_p`$, the chart $`c_0`$, the numerator $`b`$ and the denominator $`b'=1`$. The denominator is nonzero by Claim 1(b). The required identity $`1\cdot(h\cdot b)=(h\cdot1)\cdot b`$ for all $`h\in U`$ holds because $`h\cdot1=1`$ and $`h\cdot b=b`$ for $`h\in U\subseteq N`$. The lemma gives $`n\in\mathbb N`$ and $`w\in W(\mathbb F_{p^f})`$ with $`p^nb=\iota_f(w)\cdot1`$ in $`B`$, where $`\iota_f(w)`$ is viewed in $`B`$ through $`\iota`$. $`\square`$

**Claim 3 (the sharp map and the maximal ideal of $`\mathcal O^\flat`$).** For $`x\in\mathcal O^\flat`$ let $`x^\sharp=\lim_{k\to\infty}\hat x_k^{\,p^k}\in\mathcal O_C`$, where $`\hat x_k\in\mathcal O_C`$ lifts $`x_k`$. Then:

(a) $`x^\sharp`$ is well defined, $`(xy)^\sharp=x^\sharp y^\sharp`$, $`x^\sharp\equiv\hat x_0\pmod{p}`$, and $`(h\cdot x)^\sharp=h(x^\sharp)`$ for $`h\in G_p`$.

(b) $`(x-y)^\sharp\equiv x^\sharp-y^\sharp\pmod p`$.

(c) $`\mathcal O^\flat`$ is a local ring whose maximal ideal is $`\mathfrak m^\flat=\{x:|x^\sharp|<1\}`$.

(d) $`x-y\in\mathfrak m^\flat`$ if and only if $`|x^\sharp-y^\sharp|<1`$.

*Proof.* (a) Start with an elementary fact. If $`a,a'\in\mathcal O_C`$ and $`a\equiv a'\pmod{p^{r}}`$ with $`r\ge1`$, then $`a^p\equiv a'^p\pmod{p^{r+1}}`$. Indeed, write $`a=a'+p^r c`$. The binomial expansion of $`(a'+p^rc)^p-a'^p`$ has middle terms divisible by $`p\cdot p^r`$ and last term $`p^{rp}c^p`$ with $`rp\ge r+1`$. By induction, $`a\equiv a'\pmod p`$ implies $`a^{p^k}\equiv a'^{p^k}\pmod{p^{k+1}}`$.

Since $`\hat x_{k+1}^p\equiv\hat x_k\pmod p`$, this gives $`\hat x_{k+1}^{p^{k+1}}\equiv\hat x_k^{p^k}\pmod{p^{k+1}}`$. So the sequence is Cauchy and converges in the complete ring $`\mathcal O_C`$. For other lifts $`\hat x'_k`$ we get $`\hat x_k'^{p^k}\equiv\hat x_k^{p^k}\pmod{p^{k+1}}`$, so the limit is the same. Products of lifts are lifts of products, which gives multiplicativity. Every $`\hat x_k^{p^k}`$ lifts $`x_k^{p^k}=x_0`$, so each lies in $`\hat x_0+p\mathcal O_C`$, a closed set, and so does the limit. Finally, $`h(\hat x_k)`$ lifts $`(h\cdot x)_k`$, and $`h`$ is continuous and multiplicative, so $`(h\cdot x)^\sharp=\lim h(\hat x_k)^{p^k}=h(x^\sharp)`$.

(b) The map $`x\mapsto x_0`$ is a ring homomorphism $`\mathcal O^\flat\to\mathcal O_C/p`$. By (a), $`(x-y)^\sharp\bmod p=(x-y)_0=x_0-y_0=(x^\sharp-y^\sharp)\bmod p`$.

(c) Let $`\mathfrak m^\flat`$ be the set in (c). We have $`|x^\sharp|\le1`$ for every $`x`$, and $`1^\sharp=1`$.

- If $`x\notin\mathfrak m^\flat`$, then $`x^\sharp\in\mathcal O_C^\times`$. So $`x_0=x^\sharp\bmod p`$ is a unit of $`\mathcal O_C/p`$, and every $`x_k`$ is a unit, since $`x_k^{p^k}=x_0`$. The sequence $`(x_k^{-1})_k`$ satisfies $`(x_{k+1}^{-1})^p=x_k^{-1}`$, so it is an inverse of $`x`$ in $`\mathcal O^\flat`$.
- If $`x\in\mathfrak m^\flat`$ and $`xy=1`$, then $`1=x^\sharp y^\sharp`$ has absolute value $`<1`$, which is absurd. So the elements of $`\mathfrak m^\flat`$ are exactly the nonunits.
- $`\mathfrak m^\flat`$ is an ideal. It is stable under multiplication by $`\mathcal O^\flat`$ by multiplicativity. It is stable under differences by (b): $`|(x-y)^\sharp|\le\max(|x^\sharp-y^\sharp|,|p|)<1`$ when $`x,y\in\mathfrak m^\flat`$, since $`|p|<1`$.

A ring whose nonunits form an ideal is local, with that ideal as its maximal ideal.

(d) By (b), $`(x-y)^\sharp-(x^\sharp-y^\sharp)\in p\mathcal O_C`$ has absolute value $`\le|p|<1`$. So $`|(x-y)^\sharp|<1`$ if and only if $`|x^\sharp-y^\sharp|<1`$. $`\square`$

**Claim 4 (the Weil-pair congruence on $`\mathcal O_C`$).** For every $`z\in\mathcal O_C`$, $`|g^{-1}(z)-z^{p^m}|<1`$.

*Proof.* The hypothesis that $`(g,m)`$ is a Weil pair says the following. For every $`z'`$ in the valuation ring $`\mathcal O_{\overline{\mathbb Q}_p}`$, $`g^{-1}(z')\equiv z'^{p^m}`$ modulo its maximal ideal, that is, $`|g^{-1}(z')-z'^{p^m}|<1`$. Let $`z\in\mathcal O_C`$. Since $`\overline{\mathbb Q}_p`$ is dense in its completion $`\mathbb C_p`$, there is $`z'\in\overline{\mathbb Q}_p`$ with $`|z-z'|<1`$. Then $`|z'|\le\max(|z|,|z-z'|)\le1`$, so $`z'\in\mathcal O_{\overline{\mathbb Q}_p}`$. The extension of $`g^{-1}`$ to $`\mathbb C_p`$ is an isometry (Step 0), so $`|g^{-1}(z)-g^{-1}(z')|=|z-z'|<1`$. Moreover $`z^{p^m}-z'^{p^m}=(z-z')\sum_{i}z^iz'^{p^m-1-i}`$, and the sum lies in $`\mathcal O_C`$, so $`|z^{p^m}-z'^{p^m}|<1`$. The ultrametric inequality now gives $`|g^{-1}(z)-z^{p^m}|<1`$. $`\square`$

**Claim 5 ($`D`$ is trivial modulo $`\mathfrak m^\flat`$).** For every $`x\in\mathcal O^\flat`$, $`\tau(x)-x\in\mathfrak m^\flat`$.

*Proof.* By Claim 3(a), $`\tau(x)^\sharp=\bigl((g\cdot x)^\sharp\bigr)^{p^m}=z^{p^m}`$ with $`z=g(x^\sharp)\in\mathcal O_C`$. Since $`g^{-1}(z)=x^\sharp`$, Claim 4 gives $`|x^\sharp-\tau(x)^\sharp|<1`$. Claim 3(d) concludes. $`\square`$

**Claim 6 ($`D`$ fixes the Witt vectors over $`\mathbb F_{p^f}`$).** For every $`f\ge1`$ and $`w\in W(\mathbb F_{p^f})`$, $`D\cdot\iota_f(w)=\iota_f(w)`$ in $`A_{\inf}`$.

*Proof.* First, $`\mathbb F_{p^f}\cap\mathfrak m^\flat=\{0\}`$. If $`x^{p^f}=x`$, then $`x^\sharp=(x^\sharp)^{p^{fk}}`$ for all $`k`$ by multiplicativity. So $`|x^\sharp|\in\{0,1\}`$, and $`x\in\mathfrak m^\flat`$ forces $`x^\sharp=0`$, hence $`x_0=0`$. Then for each $`k`$ choose $`l`$ with $`fl\ge k`$. We get $`x_k=(x^{p^{fl}})_k=x_k^{p^{fl}}=(x_k^{p^k})^{p^{fl-k}}=x_0^{p^{fl-k}}=0`$. So $`x=0`$.

Next, $`\tau`$ maps $`\mathbb F_{p^f}`$ into itself: $`\tau`$ is a ring endomorphism, so $`\tau(x)^{p^f}=\tau(x^{p^f})=\tau(x)`$. For $`x\in\mathbb F_{p^f}`$, the difference $`\tau(x)-x`$ therefore lies in the subring $`\mathbb F_{p^f}`$, and it lies in $`\mathfrak m^\flat`$ by Claim 5. So $`\tau(x)=x`$.

Finally, by Step 0 the Witt coordinates of $`D\cdot\iota_f(w)`$ are $`\tau(w_k)=w_k`$, which are those of $`\iota_f(w)`$. $`\square`$

**Conclusion.** Take $`f,n,w`$ from Claim 2. By (0.1) and Claim 6,

```math
D\cdot(p^nb)=D\cdot\iota(\iota_f(w))=\iota(D\cdot\iota_f(w))=\iota(\iota_f(w))=p^nb .
```

Since $`D`$ acts by a unital ring endomorphism, $`D\cdot(p^nb)=p^n\,(D\cdot b)`$. Hence $`p^n(D\cdot b-b)=0`$, and since $`p`$ is a unit of $`B`$ (Claim 1(a)), $`D\cdot b=b`$. That is, $`\varphi^m\bigl(j(s)\cdot b\bigr)=b`$. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/RegularityFrobenius.lean#L116-L123)

```lean
/-- Let j have open image and let (j(s), m) be a Weil pair. If b in B is fixed by j(g) for all g
near 1, then φ^m j(s) fixes b. -/
lemma IsWeilPair.smul_eq_of_fixed_nearOne (h : ∀ᶠ g in nearOne Γ, toGp g • b = b) :
  (ofAdd m, toGp s) • b = b := by
  obtain ⟨f, n, w, e⟩ := exists_witt_ratio one_ne_zero (nhds_one_le_map_nearOne Γ (by simpa))
  simpa [← smul_algebraMap_eq_algebraMap_smul, ← by simpa using e, (NeZero.of_faithfulSMul ℚ_[p]
    ..).1] using congrArg (algebraMap _ Bcris) ((w.exists_smul_algebraMap_eq _).rec fun _ k ↦
    (wittFq_map_residue_injective (k ▸ toWittResidue_smul_of_isFrob hs _ :) ▸ k :))
```

The declaration assumes that $`(j(s),m)`$ is a Weil pair and that $`b\in B`$.
