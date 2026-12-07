---
type: lemma
title: "Divisibility of a Galois difference after multiplication by the square of a chart power"
status: draft
source:
  kind: note
depends_on: [grh_period_ring_actions]
uses_definitions: [lib_bdr, lib_amax_bmax, grh_bicommutant, grh_bd_r_plus_2, grh_kummer_chart, lib_fontaine_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.pow_smul_gal_sub_mem_span_of_dvd"
  module: "Lib.PadicHodge.WachGamma.GaloisOnFrames"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/GaloisOnFrames.lean"
  lines: "14-22"
  statement_hash: "6462d20efde6"
  proof_hash: "0cc653ec0901"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for $`\Gamma`$. Write $`S`$ for the image of the chart's power series map in $`A_{\inf}`$ and $`E\in S`$ for the image of the chart's series $`X^eU+p`$, where $`U`$ is its chosen unit series. Write $`S_B\subseteq B^+=A_{\max}[1/p]`$ for the [chart bicommutant](../definitions/grh_bicommutant.md). It consists of the elements of $`B^+`$ whose multiplication operators commute with every $`S`$-linear endomorphism of $`B^+`$ that preserves the image of $`A_{\max}`$. Let $`\iota:B^+\to B_{\mathrm{dR}}`$ be the canonical algebra map and $`\widetilde E`$ the image of $`E`$ in $`B_{\mathrm{dR}}`$ under the structure maps.

Let $`g\in G_p`$, $`d\in B^+`$, $`m\in\mathbb N`$, and $`x\in B_{\mathrm{dR}}`$. Use the [canonical Galois action](grh_period_ring_actions.md) of $`G_p`$ on $`B^+`$. Assume that $`d\mid(g\cdot y-y)`$ in $`B^+`$ for every $`y\in S_B`$. If there exists $`s\in S_B`$ such that $`\widetilde E^m x=\iota(s)`$, then
```math
\widetilde E^{2m}(g\cdot x-x)\in\mathrm{span}_{B^+}\{\iota(d)\}\subseteq B_{\mathrm{dR}}.
```

## Proof

Choose $`s\in S_B`$ with $`\widetilde E^m x=\iota(s)`$. Let $`a\in B^+`$ be the image of $`E^m`$ under the structure map $`A_{\inf}\to B^+`$, and put $`b=g\cdot a`$. Let $`B_{\mathrm{dR}}^+=(B^+)^{\wedge}_{(\xi)}`$ be the [positive de Rham period ring](../definitions/grh_bd_r_plus_2.md), with completion map $`c\colon B^+\to B_{\mathrm{dR}}^+`$ and canonical map $`j\colon B_{\mathrm{dR}}^+\to B_{\mathrm{dR}}`$ into its fraction field (part 13 of [Frobenius, Galois actions, and scalar structures on the period rings](grh_period_ring_actions.md)). By parts 11 and 12 of that lemma (applied to the scalar tower $`A_{\inf}\to B^+\to B_{\mathrm{dR}}^+`$), the algebra structures of $`B_{\mathrm{dR}}`$ over $`B^+`$ and $`A_{\inf}`$ factor through $`j`$, so $`\iota=j\circ c`$ and $`\iota(a)=\widetilde E^m`$. To see that $`\iota`$ is $`G_p`$-equivariant, note first that by parts 3 and 7 of [the period-ring actions lemma](grh_period_ring_actions.md), $`G_p`$ acts on $`B^+`$ by unital ring endomorphisms (restricting the $`\mathbb N\times G_p`$-action along $`g\mapsto(0,g)`$), so this action is compatible with $`B^+`$-scalars on $`B^+`$. By part 9, $`G_p`$ acts on $`B_{\mathrm{dR}}^+`$ by unital ring endomorphisms, and part 10 applied with $`R=B^+`$ shows that the $`G_p`$-actions on $`B^+`$ and $`B_{\mathrm{dR}}^+`$ are compatible with $`B^+`$-scalars on $`B_{\mathrm{dR}}^+`$; evaluating $`g\cdot(y\cdot 1)=(g\cdot y)\cdot(g\cdot 1)`$ at $`1\in B_{\mathrm{dR}}^+`$ (using $`g\cdot 1=1`$) shows that $`c`$ is $`G_p`$-equivariant. By parts 13 and 15 of [the period-ring actions lemma](grh_period_ring_actions.md), $`G_p`$ acts on $`B_{\mathrm{dR}}=\mathrm{Frac}(B_{\mathrm{dR}}^+)`$ by unital ring endomorphisms extending the action on $`B_{\mathrm{dR}}^+`$ via $`u/w\mapsto(g\cdot u)/(g\cdot w)`$; in particular, $`j`$ (sending $`u`$ to $`u/1`$) is $`G_p`$-equivariant. Composing $`c`$ and $`j`$ shows that $`\iota=j\circ c`$ is $`G_p`$-equivariant. Since $`g`$ acts on $`B_{\mathrm{dR}}`$ by a ring endomorphism (part 15), applying $`g`$ to $`\iota(a)x=\iota(s)`$ gives $`\iota(b)(g\cdot x)=(g\cdot\iota(a))(g\cdot x)=g\cdot(\iota(a)x)=g\cdot\iota(s)=\iota(g\cdot s)`$.

The image $`a`$ of $`E^m\in S`$ lies in $`S_B`$, since the image in $`B^+`$ of every element of $`S`$ lies in the [chart bicommutant](../definitions/grh_bicommutant.md) (every $`S`$-linear endomorphism of $`B^+`$ commutes with multiplication by elements of $`S`$). The divisibility hypothesis therefore gives $`r,t\in B^+`$ such that $`b-a=dr`$ and $`g\cdot s-s=dt`$. Next, view $`E`$ as an element of $`A_{\inf}`$. By the defining axiom of a [Kummer chart](../definitions/grh_kummer_chart.md), $`E`$ is associated to $`\xi`$ in $`A_{\inf}`$. Since $`\xi`$ generates the kernel of [Fontaine's map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md) $`\theta\colon A_{\inf}\to\mathcal O_C`$ (see the [definition](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) of $`A_{\max}`$ and $`B^+`$), an element $`u\in A_{\inf}`$ satisfies $`E\mid u`$ if and only if $`\theta(u)=0`$; in particular $`\theta(E)=0`$. For every $`h\in G_p`$, $`G_p`$-equivariance of $`\theta`$ gives $`\theta(h\cdot E)=h\cdot\theta(E)=0`$, hence $`E\mid h\cdot E`$ in $`A_{\inf}`$. Taking $`h=g^{-1}`$ and applying the ring endomorphism $`g`$ of $`A_{\inf}`$ yields $`g\cdot E\mid g\cdot(g^{-1}\cdot E)=E`$ in $`A_{\inf}`$ (together with $`E\mid g\cdot E`$, this shows that $`E`$ and $`g\cdot E`$ are associated in the integral domain $`A_{\inf}`$). Raising $`g\cdot E\mid E`$ to the $`m`$th power gives $`(g\cdot E)^m\mid E^m`$ in $`A_{\inf}`$, and $`(g\cdot E)^m=g\cdot(E^m)`$ since $`g`$ acts on $`A_{\inf}`$ by a unital ring endomorphism. By parts 3 and 5 of [the period-ring actions lemma](grh_period_ring_actions.md), the $`\mathbb N\times G_p`$-action on $`B^+`$ is compatible with $`A_{\inf}`$-scalars; by parts 7 and 8, restricting along $`g\mapsto(0,g)`$ preserves this compatibility for the $`G_p`$-actions on $`A_{\inf}`$ and $`B^+`$, and evaluating at $`1\in B^+`$ shows that the structure map $`A_{\inf}\to B^+`$ is $`G_p`$-equivariant. Applying this ring homomorphism to $`g\cdot(E^m)\mid E^m`$ therefore gives $`b\mid a`$ in $`B^+`$, so there exists $`v\in B^+`$ with $`a=bv`$.

Multiply the equation for $`g\cdot x`$ by $`\iota(a)`$ and the equation for $`x`$ by $`\iota(b)`$, then subtract. This gives
```math
\begin{aligned}
\iota(ab)(g\cdot x-x)
&=\iota\bigl(a(g\cdot s)-bs\bigr)\\
&=\iota\bigl(a(g\cdot s-s)-(b-a)s\bigr)\\
&=\iota\bigl(d(at-rs)\bigr).
\end{aligned}
```
Multiplying by $`\iota(v)`$ and using $`abv=a^2`$ yields
```math
\widetilde E^{2m}(g\cdot x-x)=\iota\bigl(v(at-rs)\bigr)\,\iota(d).
```
The right-hand side is the $`B^+`$-scalar multiple of $`\iota(d)`$ with coefficient $`v(at-rs)`$. Thus it lies in the required span.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/GaloisOnFrames.lean#L14-L22)

```lean
lemma pow_smul_gal_sub_mem_span_of_dvd {g : Gp p} {d m x} (o : ∀ {y}, y ∈ k.bicommutant →
  d ∣ g • y - y) : (∃ s ∈ k.bicommutant, k.E.1 ^ m • x = algebraMap _ BdR s) → k.E.1 ^ (2 * m) •
  (g • x - x) ∈ BPlus ∙ algebraMap _ _ d := fun ⟨s, f, e⟩ ↦ Submodule.mem_span_singleton.2 (by
  obtain ⟨_, ⟨v, _⟩, ⟨r, _⟩, t, _⟩ := congr(g • $e), pow_dvd_pow_of_dvd (k.associated_smul_E g).dvd'
    m, o (k.ainfToBPlus_mem_bicommutant (k.E ^ m)), o f
  apply_fun algebraMap _ BdR at *
  use v • (k.E.1 ^ m • t - r * s)
  simp [Algebra.smul_def, ← IsScalarTower.algebraMap_apply, pow_mul'] at *
  grind)
```
