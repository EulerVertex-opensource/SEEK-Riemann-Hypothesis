---
type: lemma
title: "Admissibility from a finite jointly injective family of equivariant maps"
status: draft
source:
  kind: note
depends_on: [grh_is_admissible_exists_basis, grh_exists_witt_coeff_of_is_chart_of, grh_exists_kummer_chart, grh_b_plus_is_domain, lib_infinite_galois_theory, lib_bdr_plus_complete_dvr]
uses_definitions: [grh_the_prime, grh_over_gp, grh_is_admissible_2, grh_fixed_periods, lib_amax_bmax, grh_frob_gal, grh_kummer_chart, grh_is_chart_of, grh_lift_chart, grh_bd_r_plus_2, lib_ainf, lib_ainf_cyclotomic_elements, lib_fontaine_theta, lib_bdr_plus]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsAdmissible.of_jointly_injective"
  module: "Lib.PadicHodge.Crystalline.RegularityFrobenius"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/RegularityFrobenius.lean"
  lines: "107-108"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md), write $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$, and let $`\Gamma`$ be a [group](../definitions/grh_over_gp.md) over $`G_p`$, with homomorphism $`j\colon\Gamma\to G_p`$ of open image. Let $`F`$ be a filter on $`\Gamma`$ such that every member of $`F`$ contains $`j^{-1}(U)`$ for some neighbourhood $`U`$ of $`1`$ in $`G_p`$; that is, $`F`$ is coarser than the pullback along $`j`$ of the neighbourhood filter of $`1`$.

Let $`R'`$ and $`R`$ be commutative $`\mathbb Z_p`$-algebras. Let $`T'`$ be an $`R'`$-module carrying a $`\mathbb Z_p`$-module structure compatible with the scalar tower $`\mathbb Z_p\to R'`$, and let $`\rho'`$ be an $`R'`$-linear representation of $`\Gamma`$ on $`T'`$. Let $`\kappa`$ be a finite set. For each $`i\in\kappa`$ let $`S_i`$ be an $`R`$-module carrying a $`\mathbb Z_p`$-module structure compatible with the scalar tower $`\mathbb Z_p\to R`$, and let $`\tau_i`$ be an $`R`$-linear representation of $`\Gamma`$ on $`S_i`$ that is [admissible](../definitions/grh_is_admissible_2.md) along $`F`$.

Let $`f_i\colon T'\to S_i`$ ($`i\in\kappa`$) be $`\mathbb Z_p`$-linear maps such that:

1. for each $`i\in\kappa`$, for $`F`$-almost every $`g\in\Gamma`$ one has $`f_i(\rho'(g)x)=\tau_i(g)f_i(x)`$ for every $`x\in T'`$;
2. for every $`x\in T'`$, if $`f_i(x)=0`$ for every $`i\in\kappa`$, then $`x=0`$.

Then $`\rho'`$ is admissible along $`F`$: the [periods fixed along](../definitions/grh_fixed_periods.md) $`F`$ in $`B_{\mathrm{cris}}\otimes_{\mathbb Z_p}T'`$ span $`B_{\mathrm{cris}}\otimes_{\mathbb Z_p}T'`$ over $`B_{\mathrm{cris}}`$.

## Proof

For the scalar-ratio assertion, we use the argument from Claims 1, 3 and 4 in the proof of the [fixed-period-basis lemma](grh_is_admissible_exists_basis.md).

Put $`B=B_{\mathrm{cris}}`$, $`M=B\otimes_{\mathbb Z_p}T'`$, and $`M_i=B\otimes_{\mathbb Z_p}S_i`$. All tensor modules have their $`B`$-action on the left factor. For $`g\in\Gamma`$ write $`A'_g`$ and $`A_{i,g}`$ for their diagonal actions, as in the [definition of fixed periods](../definitions/grh_fixed_periods.md). Write $`g_B(b)=j(g)\cdot b`$. These are additive maps satisfying

```math
A'_g(bx)=g_B(b)A'_g(x),\qquad A_{i,g}(by)=g_B(b)A_{i,g}(y).
```

Indeed, these identities hold on pure tensors and extend by additivity. The maps $`g_B`$ are ring automorphisms: the $`G_p`$-action used in [admissibility](../definitions/grh_is_admissible_2.md) is the action of $`(\varphi^0,j(g))`$ in the [Frobenius–Galois monoid](../definitions/grh_frob_gal.md), and the inverse group element acts inversely. They fix the scalars from $`\mathbb Z_p`$.

**The scalar ring and a ratio lemma.** By the [construction of the period rings](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md), $`B^+=A_{\max}[1/p]`$ and $`B=B^+[1/\mu]`$. Thus $`p`$ is invertible and $`B`$ is a $`\mathbb Q_p=\mathbb Z_p[1/p]`$-algebra. We first check that this localization is a nonzero domain.

Let $`\iota\colon A_{\inf}\to B^+`$ be the structure map and $`\eta\colon B^+\to B_{\mathrm{dR}}^+`$ the completion map of the [positive de Rham ring](../definitions/grh_bd_r_plus_2.md). That definition identifies $`\eta\iota`$ with the canonical map into the [standard positive de Rham ring](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr_plus.md). Put $`\nu=[\varepsilon^{1/p}]-1`$. The [cyclotomic identities](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md) give $`\mu=\xi\nu`$. By the [discrete valuation ring theorem](../library/fontaine_corps_periodes_padiques/assets/lib_bdr_plus_complete_dvr.md), $`\eta\iota(\xi)`$ generates the nonzero maximal ideal of $`B_{\mathrm{dR}}^+`$ and is nonzero. By [Fontaine's map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md), $`\theta(\eta\iota(\nu))=\zeta_p-1\ne0`$. Hence $`\eta\iota(\nu)`$ is a unit in that local ring, and $`\eta\iota(\mu)\ne0`$. In particular $`\iota(\mu)\ne0`$ in $`B^+`$. The [domain lemma](grh_b_plus_is_domain.md) says $`B^+`$ is a domain. Localizing a domain at powers of a nonzero element is a nonzero domain: a fraction $`a/\mu^n`$ is zero exactly when $`\mu^ka=0`$ for some $`k`$, hence exactly when $`a=0`$; the same criterion applied to a product proves the domain property. This proves the assertion about $`B`$.

We need the following scalar-ratio assertion: if $`a,b\in B`$, $`b\ne0`$, and

```math
b\,g_B(a)=g_B(b)\,a\quad\text{for }F\text{-almost every }g,
```

then $`a=bc`$ for some $`c\in B`$. To prove it, let $`E\in F`$ be the set where the equality holds. By the hypothesis on $`F`$, choose a neighbourhood $`V`$ of $`1`$ with $`j^{-1}(V)\subseteq E`$. Since $`j(\Gamma)`$ is open, $`V\cap j(\Gamma)`$ is a neighbourhood of $`1`$. Every $`h`$ in it is $`j(g)`$ for some $`g\in E`$, so $`b(h\cdot a)=(h\cdot b)a`$ there. By [infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md), this neighbourhood contains an open subgroup $`U=\mathrm{Gal}(\overline{\mathbb Q}_p/L)`$ for a finite extension $`L/\mathbb Q_p`$: choose a basic coset containing $`1`$, which equals its subgroup. Apply [chart existence](grh_exists_kummer_chart.md) to $`U`$ with its inclusion into $`G_p`$.

Its underlying [chart](../definitions/grh_lift_chart.md) has a positive integer $`f`$, coefficient map $`\iota_f\colon W(\mathbb F_{p^f})\to A_{\inf}`$ into [the Witt vector period ring](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md), and coordinate $`z`$. By the [Kummer chart definition](../definitions/grh_kummer_chart.md), every element of $`G_p`$ fixing the coefficient image pointwise and fixing $`\theta(z)`$ lies in a subgroup $`U'\le U`$. It therefore lies in $`U`$, so this is a [chart for the inclusion](../definitions/grh_is_chart_of.md) of $`U`$. The scalar identity holds for every $`h\in U`$. The exact [Witt-coefficient statement](grh_exists_witt_coeff_of_is_chart_of.md), with numerator $`a`$ and denominator $`b`$, now gives $`n\in\mathbb N`$ and $`w\in W(\mathbb F_{p^f})`$ with $`p^na=\iota_f(w)b`$ in $`B`$. Thus $`a=bc`$ for $`c=p^{-n}\iota_f(w)\in B`$, as required.

The same assertion applies coordinatewise to a finitely supported vector $`v\in B^{(I)}`$. If $`b\ne0`$ and $`b\,g_B(v)=g_B(b)v`$ along $`F`$, divide each of its finitely many nonzero coordinates by $`b`$ using the assertion, and set the remaining coordinates to zero. This gives $`v=bu`$ with $`u\in B^{(I)}`$. For every $`g`$ in the original eventual set, substitution gives

```math
b\,g_B(b)\,g_B(u)=g_B(b)\,b\,u.
```

The scalar $`b\,g_B(b)`$ is nonzero because $`B`$ is a domain and $`g_B`$ is an automorphism. Coordinatewise cancellation gives $`g_B(u)=u`$ there. Thus $`u`$ is fixed along $`F`$. Here and below $`g_B`$ on $`B^{(I)}`$ means application to each coefficient, keeping the indices fixed.

**A split injection of period modules.** If $`\kappa`$ is empty, hypothesis 2 directly says every $`x\in T'`$ is zero. Then $`M=0`$ and the conclusion follows. Assume henceforth that $`\kappa`$ is nonempty. Put $`V'=\mathbb Q_p\otimes_{\mathbb Z_p}T'`$ and $`V_i=\mathbb Q_p\otimes_{\mathbb Z_p}S_i`$. The maps $`f_i`$ give a $`\mathbb Q_p`$-linear map

```math
q\colon V'\longrightarrow\prod_{i\in\kappa}V_i.
```

It is injective. Indeed, an element of $`V'`$ is $`p^{-n}\otimes t`$ for some $`n\ge0`$ and $`t\in T'`$, since $`\mathbb Q_p=\mathbb Z_p[1/p]`$. If its image is zero, the localization criterion gives, for each $`i`$, an integer $`m_i\ge0`$ with $`p^{m_i}f_i(t)=0`$. There is a common $`m\ge m_i`$ because $`\kappa`$ is finite. Then $`f_i(p^mt)=0`$ for all $`i`$, so $`p^mt=0`$ by hypothesis 2 and $`p^{-n}\otimes t=0`$.

An injective map of vector spaces has a linear left inverse: choose a basis of its image, extend it to a basis of the codomain, invert on the image basis and send the additional basis vectors to zero. Choose such a map $`\ell`$ with $`\ell q=1`$. Extending scalars from $`\mathbb Q_p`$ to $`B`$ preserves this identity.

For any $`\mathbb Z_p`$-module $`T`$ there is a canonical $`B`$-linear isomorphism

```math
B\otimes_{\mathbb Z_p}T\ \cong\ B\otimes_{\mathbb Q_p}(\mathbb Q_p\otimes_{\mathbb Z_p}T).
```

The forward map sends $`b\otimes t`$ to $`b\otimes(1\otimes t)`$; the inverse sends $`b\otimes(\lambda\otimes t)`$ to $`(b\lambda)\otimes t`$. Balancing holds because the source and target invert $`p`$, and the two compositions are the identity on these generating tensors. Tensoring with $`B`$ also commutes with the finite product here: a finite product is a finite direct sum, and the coordinate inclusions and projections give the inverse tensor maps. Consequently the maps $`\Phi_i=1\otimes f_i`$ assemble to a split injection

```math
\Phi\colon M\longrightarrow N:=\prod_{i\in\kappa}M_i,
\qquad L\colon N\to M,\qquad L\Phi=1.
```

This construction uses only the underlying $`\mathbb Z_p`$-module structures; no map between $`R'`$ and $`R`$ or linearity of the $`f_i`$ over either coefficient ring is required.

**Fixed bases and the coordinate image.** Apply the [fixed-period-basis lemma](grh_is_admissible_exists_basis.md) separately to each admissible $`\tau_i`$, with the same $`j`$ and $`F`$. All its scalar-tower hypotheses are among the present hypotheses. Choose its basis $`(e_{i,a})_{a\in I_i}`$ of $`M_i`$, each vector fixed along $`F`$. The sets $`I_i`$ may be infinite. Since $`\kappa`$ is finite, the coordinate maps combine into a $`B`$-linear isomorphism

```math
C\colon N\xrightarrow{\sim}B^{(I)},\qquad I=\coprod_{i\in\kappa}I_i.
```

Indeed, a vector in each $`M_i`$ has finitely many nonzero coordinates, and the union of these supports is finite. Conversely a finitely supported family on $`I`$ specifies such a vector in every factor. Put $`\Theta=C\Phi`$, $`K=LC^{-1}`$ and $`W=\Theta(M)`$. Then $`K\Theta=1`$, so $`\Theta`$ is injective.

The submodule $`W`$ is saturated: if $`b\ne0`$ and $`bz\in W`$, then $`\Theta K(bz)=bz`$, hence $`b(z-\Theta Kz)=0`$. The free module $`B^{(I)}`$ is torsion-free over the domain $`B`$ by coefficientwise cancellation. Therefore $`z=\Theta Kz\in W`$.

For every $`x\in M`$ there is a set $`E_x\in F`$ on which

```math
\Theta(A'_g x)=g_B(\Theta x). \qquad\text{(1)}
```

To check this, intersect the finitely many eventual equivariance sets from hypothesis 1. On this intersection $`\Phi_i A'_g=A_{i,g}\Phi_i`$ on pure tensors, hence on all elements: on $`b\otimes t`$ both sides are $`g_B(b)\otimes f_i(\rho'(g)t)`$. Expand each $`\Phi_i(x)`$ in its fixed basis. Only finitely many basis vectors occur, over the finite family $`i\in\kappa`$. Intersect also the eventual fixed sets of these vectors. Semilinearity then says that the coordinates of $`A_{i,g}\Phi_i(x)`$ are obtained by applying $`g_B`$ to those of $`\Phi_i(x)`$, proving (1). In particular, for every $`v\in W`$, one has $`g_B(v)\in W`$ for $`F`$-almost every $`g`$. No simultaneous eventual assertion for all the infinitely many basis vectors is needed.

**Elimination in the saturated submodule.** Let $`W_0`$ be the $`B`$-span of the vectors $`u\in W`$ fixed along $`F`$ under coefficientwise $`g_B`$. We prove $`W=W_0`$ by induction on the size of the finite support of a vector $`w\in W`$. The zero vector belongs to $`W_0`$. Suppose $`w\ne0`$, and write $`S=\mathrm{supp}(w)`$. Among nonzero vectors in $`W`$ supported in $`S`$, choose $`v`$ with support $`S_v`$ of minimum cardinality; such a vector exists because $`w`$ is one. Choose $`k\in S_v`$ and put $`b=v_k\ne0`$.

For every $`y\in W`$ supported in $`S_v`$, the vector $`by-y_kv`$ belongs to $`W`$, is supported in $`S_v`$ and has zero $`k`$-th coordinate. Minimality of $`S_v`$ forces $`by-y_kv=0`$. For almost every $`g`$, coefficientwise $`g_B(v)`$ belongs to $`W`$ by (1), and its support is exactly $`S_v`$ because $`g_B`$ is an automorphism. Applying the preceding identity with $`y=g_B(v)`$ gives

```math
b\,g_B(v)=g_B(v_k)v=g_B(b)v.
```

The vector ratio assertion therefore gives $`v=bu`$ for a vector $`u`$ fixed along $`F`$. Saturation gives $`u\in W`$. Cancellation in each coordinate shows $`u_k=1`$ and $`\mathrm{supp}(u)=S_v`$. In particular $`u\in W_0`$. Now $`w-w_ku\in W`$ is supported in $`S`$ and has zero $`k`$-th coordinate; as $`k\in S_v\subseteq S`$, its support has strictly smaller cardinality than that of $`w`$. By induction it lies in $`W_0`$. Adding $`w_ku`$ proves $`w\in W_0`$. This establishes $`W=W_0`$, for arbitrary index set $`I`$.

**Return to the representation.** If $`u\in W`$ is fixed along $`F`$, write $`u=\Theta(x)`$. On the intersection of its fixed set with $`E_x`$ from (1),

```math
\Theta(A'_g x)=g_B(u)=u=\Theta(x).
```

Injectivity of $`\Theta`$ implies $`A'_g x=x`$ there, so $`x`$ is a [period fixed along](../definitions/grh_fixed_periods.md) $`F`$. Since those $`u`$ span $`W`$, their preimages span $`M`$ under the $`B`$-linear isomorphism $`M\cong W`$. This is precisely [admissibility](../definitions/grh_is_admissible_2.md) of $`\rho'`$ along $`F`$.

All modules in the argument were arbitrary. Rationalization removes each element killed by a power of $`p`$, so no torsion-freeness of $`T'`$ or the $`S_i`$ was assumed. If a period module or a chosen basis is zero or empty, the same coordinate constructions use the zero free module and the induction starts at zero. The empty target family was handled before rationalization. Only finite intersections of members of $`F`$ were used, so the proof imposes no additional completeness or subgroup condition on the filter. $`\square`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/RegularityFrobenius.lean#L107-L108)

```lean
variable {p} [ThePrime p] {Γ R'} [Group Γ] [CommRing R'] [Algebra ℤ_[p] R'] [𝒥 : OverGp Γ p] {F} (hF
  : nearOne Γ ≤ F) {s t m k R T T' T''} [CommRing R] [AddCommGroup T] [Module R T] [Algebra ℤ_[p] R]
  [Module ℤ_[p] T] [IsScalarTower ℤ_[p] R T] [AddCommGroup T'] [Module R' T'] [Module ℤ_[p] T']
  [IsScalarTower ℤ_[p] R' T'] {ρ σ : Representation R Γ T} {ρ' : Representation R' Γ _} {ι κ :
  Type*} (h : IsPotCrys ρ) (hs : IsWeilPair (𝒥.toGp s) m) {b : Bcris} [Finite κ] {S : κ → _} [∀ i,
  AddCommGroup (S i)] [∀ i, Module R (S i)] [∀ i, Module ℤ_[p] (S i)] [∀ i, IsScalarTower ℤ_[p] R (S
  i)] {τ : ∀ _, Representation R Γ _} {P} (hA : ∀ i, IsAdmissible (τ i) F) (f : ∀ i, T' →ₗ[ℤ_[p]] S
  i) (hf : ∀ i, ∀ᶠ g in F, ∀ x, f i (ρ' g x) = τ i g (f i x)) (hi : ∀ x, (∀ i, f i x = 0) → x = 0)

-- (inside sections with `include hF`, `include hA`, `include hf hi`)
lemma IsAdmissible.of_jointly_injective : IsAdmissible ρ' F := (exists_retraction f hi).rec
  (.of_retraction hF hA _ (hf · |>.mono fun _ ↦ (tensorAction_periodTensorMap · _ · |>.symm)))
```
