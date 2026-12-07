---
type: lemma
title: "The linear Frobenius agrees with the semilinear Frobenius on potentially crystalline periods"
status: draft
source:
  kind: note
depends_on: [grh_is_admissible_exists_basis, grh_smul_eq_of_fixed_near_one]
uses_definitions: [grh_the_prime, grh_is_pot_crys, grh_dpcris, grh_linear_frob, grh_over_gp, grh_is_admissible_2, grh_fixed_periods, grh_frob_gal, lib_amax_bmax]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "linearFrob_apply"
  module: "Lib.PadicHodge.Crystalline.RegularityFrobenius"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/RegularityFrobenius.lean"
  lines: "127-134"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md), let $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$, and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p`$ with open image. Let $`R`$ be a commutative $`\mathbb Z_p`$-algebra, let $`T`$ be an $`R`$-module carrying a $`\mathbb Z_p`$-module structure compatible with the scalar tower $`\mathbb Z_p\to R`$, and let $`\rho`$ be an $`R`$-linear representation of $`\Gamma`$ on $`T`$. Write $`B=B_{\mathrm{cris}}`$ (Colmez's $`B_{\max}`$), with its Frobenius $`\varphi`$ and its $`G_p`$-action, and put $`V=B\otimes_{\mathbb Z_p}T`$.

Let $`s\in\Gamma`$ and $`m\in\mathbb N`$ be such that $`(j(s),m)`$ is a Weil pair, that is, $`j(s)^{-1}`$ stabilizes the valuation ring of $`\overline{\mathbb Q}_p`$ and acts on its residue field as the $`p^m`$-power map. Assume that $`\rho`$ is [potentially crystalline](../definitions/grh_is_pot_crys.md). Then for every $`d`$ in the set $`D_{\mathrm{pcris}}(\rho)`$ of [potentially crystalline periods](../definitions/grh_dpcris.md),

```math
\beta_{s,m}(d)=A_{s,m}(d),
```

where $`\beta_{s,m}\in\mathrm{End}_B(V)`$ is the [linear Frobenius](../definitions/grh_linear_frob.md) of $`\rho`$ at $`(s,m)`$ and $`A_{s,m}`$ is the $`\mathbb Z_p`$-linear endomorphism of $`V`$ given on pure tensors by $`A_{s,m}(b\otimes t)=\varphi^m(j(s)(b))\otimes\rho(s)(t)`$.

## Proof

**Notation.** The $`B`$-module structure on $`V`$ is multiplication on the first tensor factor. For $`g\in\Gamma`$ write $`A_g=j(g)\otimes\rho(g)`$ for the $`\mathbb Z_p`$-linear endomorphism of $`V`$ with $`A_g(b\otimes t)=j(g)(b)\otimes\rho(g)(t)`$. Put $`\sigma=\varphi^m\circ j(s)\colon B\to B`$, so that $`A_{s,m}=\sigma\otimes\rho(s)`$. The Galois group $`G_p`$ acts on $`B`$ by ring automorphisms, and the Frobenius $`\varphi`$ is a ring endomorphism of $`B`$; both commute with multiplication by $`\mathbb Z_p`$. Hence $`j(g)`$ for $`g\in\Gamma`$, and $`\sigma`$, are $`\mathbb Z_p`$-linear ring endomorphisms of $`B`$. This is the action of the [Frobenius–Galois monoid](../definitions/grh_frob_gal.md) used to define $`A_{s,m}`$, with $`(\varphi^m,j(s))`$ acting as $`\sigma`$.

By [the definition](../definitions/grh_dpcris.md) of $`D_{\mathrm{pcris}}`$, $`d\in D_{\mathrm{pcris}}(\rho)`$ means that there is a neighbourhood $`U`$ of $`1`$ in $`G_p`$ with $`A_g(d)=d`$ for every $`g\in\Gamma`$ such that $`j(g)\in U`$.

**Claim 1 (semilinearity).** Let $`\tau`$ be a $`\mathbb Z_p`$-linear ring endomorphism of $`B`$ and $`f`$ an $`R`$-linear endomorphism of $`T`$. Then for all $`b\in B`$ and $`x\in V`$,

```math
(\tau\otimes f)(bx)=\tau(b)\,(\tau\otimes f)(x).
```

*Proof.* Fix $`b`$. Both sides are additive in $`x`$: $`\tau\otimes f`$ is $`\mathbb Z_p`$-linear, and multiplication by $`b`$ or by $`\tau(b)`$ is additive. Pure tensors generate $`V`$ additively, so it suffices to take $`x=b'\otimes t`$. Then $`bx=bb'\otimes t`$ and

```math
(\tau\otimes f)(bb'\otimes t)=\tau(bb')\otimes f(t)=\tau(b)\tau(b')\otimes f(t)=\tau(b)\,\bigl(\tau(b')\otimes f(t)\bigr)=\tau(b)\,(\tau\otimes f)(b'\otimes t),
```

using multiplicativity of $`\tau`$. $`\square`$

In particular $`A_g(bx)=j(g)(b)A_g(x)`$ for $`g\in\Gamma`$, and $`A_{s,m}(bx)=\sigma(b)A_{s,m}(x)`$.

**Claim 2 (a basis of periods).** There are an index set $`I`$ and a $`B`$-basis $`(v_i)_{i\in I}`$ of $`V`$ with $`v_i\in D_{\mathrm{pcris}}(\rho)`$ for every $`i`$.

*Proof.* Let $`F=\{X\subseteq\Gamma\mid X\supseteq j^{-1}(U)\text{ for some neighbourhood }U\text{ of }1\text{ in }G_p\}`$. This is the pullback along $`j`$ of the neighbourhood filter of $`1`$. It is a filter, since a finite intersection of neighbourhoods of $`1`$ is again a neighbourhood of $`1`$. By construction every member of $`F`$ contains $`j^{-1}(U)`$ for some neighbourhood $`U`$ of $`1`$. The [set of periods fixed along](../definitions/grh_fixed_periods.md) $`F`$ is $`V^F=\{x\in V\mid\{g\mid A_g(x)=x\}\in F\}`$. This is the set of $`x`$ for which some neighbourhood $`U`$ of $`1`$ satisfies $`A_g(x)=x`$ whenever $`j(g)\in U`$, that is, $`V^F=D_{\mathrm{pcris}}(\rho)`$. So the hypothesis that $`\rho`$ is [potentially crystalline](../definitions/grh_is_pot_crys.md), $`\mathrm{span}_BD_{\mathrm{pcris}}(\rho)=V`$, says exactly that $`\rho`$ is [admissible along](../definitions/grh_is_admissible_2.md) $`F`$. Now [the basis lemma for admissible representations](grh_is_admissible_exists_basis.md) applies to $`F`$. It gives a subset $`I\subseteq V^F`$ and a $`B`$-basis $`(v_i)_{i\in I}`$ of $`V`$ with $`v_i\in V^F=D_{\mathrm{pcris}}(\rho)`$. $`\square`$

Fix this basis. Every $`x\in V`$ has a unique finitely supported coordinate family $`c\colon I\to B`$ with $`x=\sum_{i\in\mathrm{supp}c}c_iv_i`$.

**Claim 3 (the comparison map).** There is a $`B`$-linear endomorphism $`E`$ of $`V`$ with

```math
E\Bigl(\sum_{i\in\mathrm{supp}c}c_iv_i\Bigr)=\sum_{i\in\mathrm{supp}c}c_i\,A_{s,m}(v_i)
```

for every finitely supported $`c\colon I\to B`$.

*Proof.* Define $`E(x)`$ by the displayed formula, using the unique coordinate family $`c`$ of $`x`$. This is well defined by uniqueness of coordinates. The coordinate family of $`x+y`$ is the sum of those of $`x`$ and $`y`$, and that of $`bx`$ is $`b`$ times that of $`x`$. The right-hand side is additive and $`B`$-homogeneous in $`c`$, and terms with $`c_i=0`$ contribute nothing, so the sum can be taken over any finite set containing the support. Hence $`E`$ is $`B`$-linear. The same remark shows that the formula holds for any finitely supported $`c`$, the coordinate family of $`\sum c_iv_i`$ being $`c`$ itself. $`\square`$

**Claim 4 (coordinates of a period are fixed near $`1`$).** Let $`d\in D_{\mathrm{pcris}}(\rho)`$ with coordinate family $`c`$, so that $`d=\sum_{i\in S}c_iv_i`$ with $`S=\mathrm{supp}c`$ finite. Then there is a neighbourhood $`W`$ of $`1`$ in $`G_p`$ such that $`j(g)(c_i)=c_i`$ for every $`i\in I`$ and every $`g\in\Gamma`$ with $`j(g)\in W`$.

*Proof.* Each $`v_i\in D_{\mathrm{pcris}}(\rho)`$, so for $`i\in S`$ choose a neighbourhood $`U_i`$ of $`1`$ with $`A_g(v_i)=v_i`$ whenever $`j(g)\in U_i`$. Choose also a neighbourhood $`U_d`$ with $`A_g(d)=d`$ whenever $`j(g)\in U_d`$. Put $`W=U_d\cap\bigcap_{i\in S}U_i`$, a neighbourhood of $`1`$ because $`S`$ is finite. Let $`g\in\Gamma`$ with $`j(g)\in W`$. By additivity of $`A_g`$ and Claim 1,

```math
d=A_g(d)=\sum_{i\in S}j(g)(c_i)\,A_g(v_i)=\sum_{i\in S}j(g)(c_i)\,v_i .
```

The family $`i\mapsto j(g)(c_i)`$ is finitely supported with support in $`S`$, because $`j(g)(0)=0`$. So the last sum is the expansion of $`d`$ with coordinate family $`j(g)\circ c`$. By uniqueness of coordinates, $`j(g)(c_i)=c_i`$ for every $`i\in I`$. $`\square`$

**Weil step.** Fix $`d\in D_{\mathrm{pcris}}(\rho)`$ with coordinates $`c`$ and let $`W`$ be as in Claim 4. Put $`S=\mathrm{supp}c`$. For each $`i\in I`$, the element $`c_i\in B`$ satisfies $`j(g)\cdot c_i=c_i`$ for every $`g\in\Gamma`$ with $`j(g)\in W`$. Moreover $`j`$ has open image and $`(j(s),m)`$ is a Weil pair. So [the Weil-pair fixed-point lemma](grh_smul_eq_of_fixed_near_one.md) gives

```math
\sigma(c_i)=\varphi^m\bigl(j(s)\cdot c_i\bigr)=c_i\qquad(i\in I).
```

**Conclusion.** By additivity of $`A_{s,m}`$, Claim 1 for $`\tau=\sigma`$, $`f=\rho(s)`$, the Weil step, and Claim 3,

```math
A_{s,m}(d)=\sum_{i\in S}\sigma(c_i)\,A_{s,m}(v_i)=\sum_{i\in S}c_i\,A_{s,m}(v_i)=E(d).
```

Since $`d\in D_{\mathrm{pcris}}(\rho)`$ was arbitrary, $`E\in\mathrm{End}_B(V)`$ satisfies $`E(d)=A_{s,m}(d)`$ for all $`d\in D_{\mathrm{pcris}}(\rho)`$. So the condition defining the [linear Frobenius](../definitions/grh_linear_frob.md) is satisfied by at least one $`B`$-linear endomorphism. By that definition, $`\beta_{s,m}`$ is then chosen among the endomorphisms satisfying the condition (the choice operator returns a witness whenever one exists). Hence $`\beta_{s,m}(d)=A_{s,m}(d)`$ for every $`d\in D_{\mathrm{pcris}}(\rho)`$. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/RegularityFrobenius.lean#L127-L134)

```lean
/-- For j with open image, T potentially crystalline and (j(s), m) a Weil pair, the operator
β_{s,m} agrees with φ^m j(s) ⊗ ρ(s) on every element d of B⊗T fixed near 1. -/
@[local simp] lemma linearFrob_apply {d} : d ∈ Dpcris ρ → linearFrob ρ s m d =
  tensorAction _ (ofAdd m, toGp s) (ρ s) d := let ⟨_, v, hv⟩ := h.exists_basis le_rfl
  @epsilon_spec (End ..) (∀ d ∈ _, · d = _) ⟨v.constr ℕ _, (reindex_equiv v.1.symm).1.2 fun c a ↦ by
     simp [(hs.smul_eq_of_fixed_nearOne (b := c ·) (.mp a ((eventually_tensorAction_eq hv c).mp
       (by simp_all [v.ext_elem_iff])))), Finsupp.sum, linearCombination]
     rfl⟩ d
```

In this section the variables `(h : IsPotCrys ρ)` and `(hs : IsWeilPair (𝒥.toGp s) m)` are included as hypotheses.
