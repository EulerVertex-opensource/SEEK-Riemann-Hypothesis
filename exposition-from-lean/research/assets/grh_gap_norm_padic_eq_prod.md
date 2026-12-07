---
type: lemma
title: "p-adic absolute value of a weighted character at a unit trivial at infinity"
status: draft
source:
  kind: note
depends_on: [lib_ideles_to_ideal_class_group, lib_class_group_finite_prime_to_ideal, grh_hilbert90_finite_idele]
uses_definitions: [grh_cm_type_2, grh_aut_char, grh_has_weight, grh_place_embedding]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "AutChar.HasWeight.norm_padic_eq_prod"
  module: "Lib.ClassField.HeckeCharacter.CharacterConjugates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/CharacterConjugates.lean"
  lines: "127-133"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md), with [chosen embeddings](../definitions/grh_place_embedding.md) $`\Phi_\tau\colon E\to\mathbb C`$ for the infinite places $`\tau\in V_E^\infty`$. Let $`\mu\in\widehat{[U(1)]}`$ be a [continuous character of the norm-one adeles trivial](../definitions/grh_aut_char.md) on $`E`$ that [has weight](../definitions/grh_has_weight.md) $`e\colon V_E^\infty\to\mathbb Z`$ with tame residue characters $`\psi`$. Let $`p`$ be a prime and $`\iota\colon\mathbb C\to\mathbb C_p`$ a ring homomorphism. Then for every $`u\in U(1)(\mathbb A_E)`$ whose archimedean component is $`1`$,
```math
|\iota(\mu(u))|_p=\prod_{\tau\in V_E^\infty}\bigl|\widehat{\iota\circ\Phi_\tau}(u_f)\bigr|_p^{-e(\tau)},
```
where $`u_f`$ is the finite component of $`u`$ and $`\widehat{\iota\circ\Phi_\tau}\colon\mathbb A_{E,f}\to\mathbb C_p`$ is the extension to the finite adeles of the embedding $`\iota\circ\Phi_\tau`$, that is, evaluation at the prime of $`E`$ induced by $`\iota\circ\Phi_\tau`$ followed by the continuous extension of $`\iota\circ\Phi_\tau`$.

## Proof

A power of $`u`$ is, up to a global norm-one element, a unit idele; the weight formula evaluates $`\mu`$ on it, and the $`p`$-adic absolute values of that global element are read off from $`u_f`$.

Write $`E^1=\{\gamma\in E:\gamma\bar\gamma=1\}`$, embedded diagonally in $`U(1)(\mathbb A_E)`$; the diagonal image of $`\gamma`$ has archimedean components $`\Phi_\tau(\gamma)`$. Let $`S=\{w:\psi_w\ne1\}`$, a finite set by the definition of [having weight](../definitions/grh_has_weight.md), and let $`U_S\le U(1)(\mathbb A_E)`$ be the subgroup of elements $`b`$ with $`b_f\in\widehat{\mathcal O}_E`$ and $`b_w\equiv1\pmod w`$ for $`w\in S`$. If $`b\in U(1)(\mathbb A_E)`$ has integral finite part, then $`b_f^{-1}=\bar b_f`$ is integral as well, so $`b_f\in\widehat{\mathcal O}_E^\times`$. It follows that $`U_S`$ is a subgroup, and it is open, being defined by open conditions on finitely many finite components and integrality.

**Claim 1.** The subgroup $`H=E^1U_S`$ has finite index in $`U(1)(\mathbb A_E)`$.

*Proof.* Let $`\delta\colon\mathbb A_{E,f}^\times\to U(1)(\mathbb A_E)`$ send $`c`$ to the element with archimedean components $`1`$ and finite part $`c/\bar c`$; it is a continuous homomorphism. Then $`W=\delta^{-1}(H)`$ contains the open subgroup $`\delta^{-1}(U_S)`$, so $`W`$ is open. For $`x\in E^\times`$, $`\delta(x_f)`$ is the product of the diagonal image of $`x/\bar x\in E^1`$ and an element with finite part $`1`$, which lies in $`U_S`$. So $`W`$ contains the diagonal image of $`E^\times`$.

Such a subgroup has finite index in $`\mathbb A_{E,f}^\times`$. Indeed $`W`$ contains a subgroup $`\prod_{w\in T}(1+w^{k}\mathcal O_w)\times\prod_{w\notin T}\mathcal O_w^\times`$ for some finite set $`T`$ and some $`k\ge1`$. The index of $`E^\times\widehat{\mathcal O}_E^\times`$ in $`\mathbb A_{E,f}^\times`$ is the class number, finite by [Ideles and the ideal class group](../library/neukirch_algebraic_number_theory/assets/lib_ideles_to_ideal_class_group.md) and [finiteness of the class group](../library/neukirch_algebraic_number_theory/assets/lib_class_group_finite_prime_to_ideal.md). The index of $`E^\times\prod_{w\in T}(1+w^k\mathcal O_w)\prod_{w\notin T}\mathcal O_w^\times`$ in $`E^\times\widehat{\mathcal O}_E^\times`$ is at most $`\prod_{w\in T}\#(\mathcal O_w/w^k)^\times`$.

Finally, $`\delta`$ induces a surjection $`\mathbb A_{E,f}^\times/W\to U(1)(\mathbb A_E)/H`$. Let $`u'\in U(1)(\mathbb A_E)`$. Since $`u'_f\bar u'_f=1`$, [Hilbert's Theorem 90 for finite ideles](grh_hilbert90_finite_idele.md), applied to complex conjugation, of order $`2`$, gives $`c\in\mathbb A_{E,f}^\times`$ with $`u'_f\bar c=c`$. Then $`u'\delta(c)^{-1}`$ has finite part $`1`$, so it lies in $`U_S\subseteq H`$. Hence $`[U(1)(\mathbb A_E):H]\le[\mathbb A_{E,f}^\times:W]<\infty`$. $`\square`$

**Claim 2.** If $`u\in U(1)(\mathbb A_E)`$ has archimedean component $`1`$, there are $`n\ge1`$ and $`\gamma\in E^1`$ such that $`u_f^n\gamma\in\widehat{\mathcal O}_E^\times`$ and

```math
\mu(u)^n=\prod_{\tau\in V_E^\infty}\Phi_\tau(\gamma)^{e(\tau)}.
```

*Proof.* Let $`n=[U(1)(\mathbb A_E):H]`$. Then $`u^n\in H`$, so $`u^n\gamma=b`$ for some $`\gamma\in E^1`$ and $`b\in U_S`$. Its finite part $`b_f=u_f^n\gamma`$ is integral, hence lies in $`\widehat{\mathcal O}_E^\times`$, and its archimedean components are $`\Phi_\tau(\gamma)`$, because $`u`$ has archimedean component $`1`$. Since $`\mu`$ is trivial on the diagonal image of $`E`$, $`\mu(u)^n=\mu(b)`$, and the weight formula gives

```math
\mu(b)=\prod_\tau\Phi_\tau(\gamma)^{e(\tau)}\prod_w^{\mathrm{fin}}\psi_w\bigl(\mathrm{red}_w(b_f)\bigr).
```

For $`w\in S`$, $`\mathrm{red}_w(b_f)=1`$ and $`\psi_w(1)=1`$. For $`w\notin S`$, $`\psi_w`$ is trivial and $`\mathrm{red}_w(b_f)\ne0`$, since $`b_f`$ is a unit. So every factor of the finite product is $`1`$. $`\square`$

**Proof of the statement.** Let $`u`$ have archimedean component $`1`$, and take $`n`$ and $`\gamma`$ as in Claim 2. Fix $`\tau`$, put $`\sigma=\iota\circ\Phi_\tau`$, and let $`w`$ be the prime of $`E`$ induced by $`\sigma`$. The map $`\widehat\sigma\colon\mathbb A_{E,f}\to\mathbb C_p`$ is evaluation at $`w`$ followed by a continuous ring homomorphism $`E_w\to\mathbb C_p`$ extending $`\sigma`$. It is multiplicative, it restricts to $`\sigma`$ on $`E`$, and $`|\widehat\sigma(z)|_p=1`$ whenever $`z_w`$ is a unit, since the absolute value induced on $`E_w`$ is equivalent to the $`w`$-adic one. As $`u_f^n\gamma`$ is a unit at $`w`$,

```math
|\widehat\sigma(u_f)|_p^{\,n}\,|\sigma(\gamma)|_p=|\widehat\sigma(u_f^n\gamma)|_p=1,
\qquad\text{so}\qquad
|\iota(\Phi_\tau(\gamma))|_p=|\widehat{\iota\circ\Phi_\tau}(u_f)|_p^{-n}.
```

All the numbers involved are nonzero: $`\Phi_\tau(\gamma)\ne0`$ and $`\mu(u)\ne0`$, $`\iota`$ is injective, and $`u_f`$ is an idele. Applying $`\iota`$ and $`|\cdot|_p`$ to Claim 2, integer powers being respected, gives

```math
|\iota(\mu(u))|_p^{\,n}=\prod_\tau|\iota(\Phi_\tau(\gamma))|_p^{e(\tau)}=\Bigl(\prod_\tau|\widehat{\iota\circ\Phi_\tau}(u_f)|_p^{-e(\tau)}\Bigr)^{n}.
```

Both sides are $`n`$-th powers of positive real numbers with $`n\ge1`$, so taking $`n`$-th roots gives the stated formula.

## Formalization

```lean
lemma AutChar.HasWeight.norm_padic_eq_prod {E} [Field E] [CMType E] {μ : AutChar E} {e ψ p}
  [Fact p.Prime] (h : μ.HasWeight e ψ) (ι : ℂ →+* ℂ_[p]) u : u.1.1 = 1 → ‖ι (μ.1 u)‖ = ∏ τ,
  ‖adeleExtension (ι.comp (Φ τ)) u.1.2‖ ^ (-e τ) :=
```
