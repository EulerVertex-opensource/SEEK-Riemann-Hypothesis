---
type: lemma
title: "Places inducing a prime or its conjugate at an inert prime are the (−p)-power translates"
status: draft
source:
  kind: note
depends_on: [grh_chi_k_eq_one_of_dvd, lib_quadratic_reciprocity, lib_decomposition_primes_quadratic_field, lib_decomposition_group_onto_residue_automorphisms, lib_galois_group_finite_field_zhat, grh_norm_p_eq_inv, grh_phi_algebra_map, grh_phi_mul, grh_induced_place_mul]
uses_definitions: [grh_parameters_2, grh_data_2, grh_data_phi, grh_data_place_of_int, grh_place_mul_equiv, grh_place_embedding, grh_parameters_n1, grh_data_e, grh_parameters_e, grh_parameters_k, grh_gal_of_place]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.inducedPlace_eq_or_star_iff"
  module: "New.Columns.JetExponentBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/JetExponentBound.lean"
  lines: "66-68"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) with prime $`d`$, and let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$, with CM field $`E`$, ring of integers $`\mathcal O_E`$, and [group of infinite places](../definitions/grh_data_phi.md) $`\Phi`$, whose group law is transported from $`\mathrm{Gal}(E/K)`$ along the [cyclotomic identification](../definitions/grh_place_mul_equiv.md). For an integer $`\nu`$ write $`\sigma_\nu\in\Phi`$ for the [infinite place attached](../definitions/grh_data_place_of_int.md) to $`\nu`$. Let $`p\in\mathbb N`$ be prime and fix a ring homomorphism $`\iota_p\colon\mathbb C\to\mathbb C_p`$. For $`\sigma\in\Phi`$ let $`\Phi_\sigma\colon E\to\mathbb C`$ be the [chosen embedding](../definitions/grh_place_embedding.md) for $`\sigma`$. For a unital embedding $`\eta\colon E\to\mathbb C_p`$, write $`w_\eta`$ for the finite place with prime ideal $`\{a\in\mathcal O_E:\lVert\eta(a)\rVert_p<1\}`$. Set $`\mathfrak P_\sigma=w_{\iota_p\circ\Phi_\sigma}`$. For a finite place $`w`$ of $`E`$ write $`\overline w`$ for the pullback of $`w`$ by complex conjugation on $`\mathcal O_E`$.

If $`\chi_K(p)=-1`$, where $`\chi_K(p)=\bigl(\frac pd\bigr)`$ is the Legendre symbol, then for all $`\sigma,\tau\in\Phi`$

```math
\bigl(\mathfrak P_\sigma=\mathfrak P_\tau\ \lor\ \mathfrak P_\sigma=\overline{\mathfrak P_\tau}\bigr)
\iff
\exists\, i\in\mathbb N,\ \ \sigma=\sigma_{-p}^{\,i}\,\tau .
```

## Proof

Put $`n=N_1(P,s)`$, the [cyclotomic order](../definitions/grh_parameters_n1.md), and write $`t=\sqrt{-d}`$ and $`\zeta=\zeta_n`$. By the [construction](../definitions/grh_parameters_e.md) of $`E`$, we may identify the [field attached](../definitions/grh_data_e.md) to $`D`$, through the fixed $`K`$-embedding $`\lambda\colon E\hookrightarrow\mathbb C`$ used in the [infinite-place identification](../definitions/grh_gal_of_place.md), with

```math
E=\mathbb Q(t,\zeta),\qquad K=\mathbb Q(t).
```

Here $`K`$ is the [parameter quadratic field](../definitions/grh_parameters_k.md). The integer $`N_0`$ is positive because it divides $`2(d+1)>0`$. Since $`8\mid18480\mid N_0`$ and $`N_0\mid2(d+1)`$, we have $`4\mid d+1`$, so $`d`$ is odd and $`d\equiv3\pmod4`$. The hypothesis $`(p/d)=-1`$ implies $`p\ne d`$. By [the quadratic-character lemma](grh_chi_k_eq_one_of_dvd.md), $`p\nmid n`$, since otherwise $`(p/d)=1`$. As $`2\mid n`$, we also have $`p\ne2`$. In particular $`\gcd(p,n)=1`$ and the place $`\sigma_{-p}`$ corresponds to the unit $`-p`$ modulo $`n`$, rather than to the default value used for nonunits.

By [quadratic reciprocity and its first supplementary law](../library/ireland_classical_introduction/assets/lib_quadratic_reciprocity.md), for these distinct odd primes,

```math
\left(\frac{-d}{p}\right)
=(-1)^{(p-1)/2}\left(\frac d p\right)
=(-1)^{(p-1)/2}(-1)^{(p-1)/2}\left(\frac p d\right)
=-1.
```

The integer $`-d`$ is squarefree and congruent to $`1`$ modulo $`4`$. Thus the discriminant of $`K`$ is $`-d`$. The [quadratic prime-decomposition theorem](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_primes_quadratic_field.md) applies and says that $`p`$ is inert: $`p\mathcal O_K`$ is prime with residue field of $`p^2`$ elements. This also verifies unramifiedness in $`K`$.

We next determine decomposition in $`E/\mathbb Q`$ without presupposing its unramifiedness. The field $`E`$ is the splitting field over $`\mathbb Q`$ of $`(X^2+d)(X^n-1)`$, so it is finite Galois. Let $`\mathfrak Q`$ be any prime of $`E`$ above $`p`$, let $`k=\mathcal O_E/\mathfrak Q`$, and let $`Z_{\mathfrak Q}`$ be its decomposition subgroup, defined as the stabilizer of $`\mathfrak Q`$ in $`\mathrm{Gal}(E/\mathbb Q)`$. All $`n`$th roots of unity are integral, and reducing the identity

```math
X^n-1=\prod_{\xi\in\mu_n(E)}(X-\xi)
```

in $`k[X]`$ shows that their reductions are distinct: otherwise the reduced polynomial would have a repeated root, whereas its derivative $`nX^{n-1}`$ is relatively prime to $`X^n-1`$ because $`p\nmid n`$. Also $`t`$ and $`-t`$ have distinct reductions, because $`t^2=-d`$, $`p\ne d`$, and $`p\ne2`$.

Consequently any element of $`Z_{\mathfrak Q}`$ acting trivially on $`k`$ fixes $`\zeta`$ and $`t`$: it sends each to another root of its respective polynomial with the same reduction, and those reductions are distinct. Since $`t`$ and $`\zeta`$ generate $`E`$, that element is the identity. Thus the residue homomorphism on $`Z_{\mathfrak Q}`$ is injective; equivalently its inertia subgroup is trivial. It is surjective by [surjectivity of decomposition groups onto residue automorphisms](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_group_onto_residue_automorphisms.md), applied to the normal extension $`E/\mathbb Q`$. By [the finite-field Galois-group theorem](../library/neukirch_algebraic_number_theory/assets/lib_galois_group_finite_field_zhat.md), $`\mathrm{Gal}(k/\mathbb F_p)`$ is generated by the $`p`$th-power automorphism. Hence there is a unique $`F\in Z_{\mathfrak Q}`$ inducing $`x\mapsto x^p`$, and

```math
Z_{\mathfrak Q}=\{F^i:i\in\mathbb N\}.
```

The exponent may be chosen nonnegative since this group is finite. The distinct-root reduction argument gives $`F(\zeta)=\zeta^p`$. The embedded residue field $`\mathcal O_K/p\mathcal O_K\subseteq k`$ has $`p^2`$ elements. Its $`p`$th-power automorphism is nontrivial, so $`F`$ acts nontrivially on $`K`$. Since $`F(t)`$ is either $`t`$ or $`-t`$, this proves $`F(t)=-t`$.

Write $`H=\mathrm{Gal}(E/K)`$ and let $`c`$ be complex conjugation on $`E`$ (transported through $`\lambda`$). It sends $`t`$ to $`-t`$ and $`\zeta`$ to $`\zeta^{-1}`$. Every rational automorphism preserves $`K`$, and multiplying one that acts nontrivially on $`K`$ by $`c`$ makes it fix $`K`$. Therefore every rational automorphism is uniquely $`c^\epsilon h`$ with $`\epsilon\in\{0,1\}`$ and $`h\in H`$. The group $`H`$ is identified with $`(\mathbb Z/n\mathbb Z)^\times`$ by the [cyclotomic identification](../definitions/grh_place_mul_equiv.md). For $`h\in H`$, if $`h(\zeta)=\zeta^b`$, then $`ch`$ and $`hc`$ both send $`\zeta`$ to $`\zeta^{-b}`$ and $`t`$ to $`-t`$. They agree on the generators, so $`c`$ commutes with $`H`$; in particular the full rational Galois group is abelian.

Let $`a\in H`$ correspond under the [infinite-place identification](../definitions/grh_gal_of_place.md) to $`\sigma_{-p}`$. The coprimality established above and the [definition of this integer-labeled place](../definitions/grh_data_place_of_int.md) give $`a(\zeta)=\zeta^{-p}`$ and $`a(t)=t`$. Thus $`ca`$ and $`F`$ agree on $`\zeta,t`$, proving

```math
F=ca.
```

It remains to relate this decomposition calculation to the chosen embeddings in the statement. Take $`\mathfrak Q=w_{\iota_p\circ\lambda}`$ in the preceding calculation. For any unital embedding $`\eta\colon E\to\mathbb C_p`$, the image of each algebraic integer satisfies a monic polynomial over $`\mathbb Z_p`$, since $`\eta`$ preserves integers. Its norm is therefore at most one. Thus the ideal of $`w_\eta`$ is the inverse image on $`\mathcal O_E`$ of the maximal ideal of the closed unit ball in $`\mathbb C_p`$. It is prime and contains $`p`$, since $`\eta(p)=p`$ and the [norm formula for the prime](grh_norm_p_eq_inv.md) in the normed $`\mathbb Q_p`$-algebra $`\mathbb C_p`$ gives $`\lVert p\rVert_p=p^{-1}<1`$. Its contraction to $`\mathbb Z`$ is consequently $`(p)`$, so in particular $`\mathfrak Q`$ lies above $`p`$. For a rational automorphism $`g`$, write $`g^*\mathfrak Q=\{x:g(x)\in\mathfrak Q\}`$ for pullback. Its stabilizer is exactly $`Z_{\mathfrak Q}`$, because the inverse-image and image stabilizers coincide.

For $`v\in\Phi`$ let $`h_v\in H`$ be its image under the [infinite-place identification](../definitions/grh_gal_of_place.md). Because $`E`$ is totally complex, there are exactly two embeddings $`E\hookrightarrow\mathbb C`$ inducing the infinite place $`v`$, namely $`\lambda\circ h_v`$ and its complex conjugate $`\lambda\circ c\circ h_v`$; hence the [chosen embedding](../definitions/grh_place_embedding.md) $`\Phi_v`$ equals either $`\lambda\circ h_v`$ or $`\lambda\circ c\circ h_v`$. For any $`g\in\mathrm{Gal}(E/\mathbb Q)`$, the defining norm inequality gives, for each $`x\in\mathcal O_E`$, $`x\in w_{\iota_p\circ\lambda\circ g}\iff\lVert\iota_p(\lambda(g(x)))\rVert_p<1\iff g(x)\in\mathfrak Q\iff x\in g^*\mathfrak Q`$, so composing $`\lambda\circ h_v`$ and $`\lambda\circ c\circ h_v`$ with $`\iota_p`$ induces $`h_v^*\mathfrak Q`$ and $`(ch_v)^*\mathfrak Q`$, respectively. Moreover, pullback by $`c`$ interchanges $`h_v^*\mathfrak Q`$ and $`(ch_v)^*\mathfrak Q`$ because $`c`$ commutes with $`h_v`$ and $`c^2=1`$ (indeed, $`c^*(h_v^*\mathfrak Q)=(h_v c)^*\mathfrak Q=(ch_v)^*\mathfrak Q`$ and $`c^*((ch_v)^*\mathfrak Q)=(ch_v c)^*\mathfrak Q=h_v^*\mathfrak Q`$). Therefore, for either choice of representative $`\Phi_v`$ inducing $`v`$, we obtain the identity of unordered pairs

```math
\{\mathfrak P_v,\overline{\mathfrak P_v}\}
=\{h_v^*\mathfrak Q,(ch_v)^*\mathfrak Q\}.
```

This identity also applies if the two primes in the pair coincide. Equality of two such unordered pairs is equivalent to the first member of one belonging to the other, because conjugation is an involution. Commutativity and cancellation of pullbacks now show, with $`h=h_\sigma h_\tau^{-1}\in H`$, that

```math
\begin{aligned}
\mathfrak P_\sigma=\mathfrak P_\tau\ \text{or}\ 
\mathfrak P_\sigma=\overline{\mathfrak P_\tau}
&\iff \exists\epsilon\in\{0,1\},\quad c^\epsilon h\in Z_{\mathfrak Q}\\
&\iff \exists i\in\mathbb N,\ \exists\epsilon\in\{0,1\},\quad
c^\epsilon h=F^i=c^i a^i\\
&\iff \exists i\in\mathbb N,\quad h=a^i.
\end{aligned}
```

For the last equivalence, restriction to $`K`$ forces $`\epsilon\equiv i\pmod2`$, and cancellation then gives $`h=a^i`$. Conversely, if $`h=a^i`$, choose $`\epsilon`$ to have the parity of $`i`$, obtaining $`c^\epsilon h=F^i`$. Finally the group isomorphism $`v\mapsto h_v`$ sends $`\sigma_{-p}`$ to $`a`$, so $`h_\sigma h_\tau^{-1}=a^i`$ is equivalent to $`\sigma=\sigma_{-p}^{\,i}\tau`$. This is precisely both directions of the asserted equivalence.

## Formalization

```lean
lemma Data.inducedPlace_eq_or_star_iff (h : chiK P.d p = -1) σ τ : D.inducedPlace σ =
  inducedPlace τ ∨ inducedPlace σ = star (inducedPlace τ) ↔ ∃ i, σ =
  D.placeOfInt (-p) ^ i * τ := by grind [mul_div_cancel τ σ, mul_comm, smul_eq_iff_inert]
```
