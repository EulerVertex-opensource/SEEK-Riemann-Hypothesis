---
type: lemma
title: "Existence of an integral Shintani lift of the Brauer lift"
status: draft
source:
  kind: note
depends_on: [grh_exists_torus_induced_descends_to, grh_green_cuspidal_mul_const_one, grh_lift_mul_2, grh_gap_lift_mul_mu]
uses_definitions: [grh_hall, grh_lift_2, grh_brauer_lift, grh_hall_green_cuspidal]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_lift_brauerLift"
  module: "Lib.LocalGL.Shintani.LabelCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/LabelCharacters.lean"
  lines: "392-403"
  statement_hash: "e3f4e34e2aa3"
  proof_hash: "25cd6aaf3cd4"
---

## Statement

Let $`k`$ and $`k'`$ be finite fields with a specified $`k`$-algebra structure on $`k'`$. Let $`K`$ be an algebraically closed field with compatible $`k`$- and $`k'`$-algebra structures, so that the given map $`k\to K`$ is the composite $`k\to k'\to K`$. Let $`\theta\colon K^\times\to\mathbb C^\times`$ be a multiplicative character, extended by $`\theta(0)=0`$.

For a field $`a`$, let $`\mathrm{Hall}(a)`$ be the [space](../definitions/grh_hall.md) of complex-valued functions on similarity classes of endomorphisms of $`a^d`$ for all $`d\in\mathbb N`$, including noninvertible endomorphisms and dimension zero. Define the [Brauer lift](../definitions/grh_brauer_lift.md) $`\beta_\theta\in\mathrm{Hall}(k)`$ by summing $`\theta`$ over the roots in $`K`$ of the characteristic polynomial of each class, counted with multiplicity. The empty sum is zero.

There exists $`B\in\mathrm{Hall}(k')`$ such that for every $`m\in\mathbb N`$ there is a finite integer linear combination $`\Phi_m`$ of characters of finite-dimensional complex representations of $`E_m=\mathrm{GL}_m(k')\rtimes\mathrm{Gal}(k'/k)`$, where the Galois group acts entrywise, with the following simultaneous descent property. For each of the pairs $`(a,X)=(k,\beta_\theta)`$ and $`(a,X)=(k',B)`$, for every $`\sigma\in\mathrm{Gal}(k'/k)`$ whose fixed elements in $`k'`$ are exactly the image of $`a`$, and for every $`s\in E_m`$ and $`\gamma\in\mathrm{GL}_m(a)`$, if $`s`$ projects to $`\sigma`$ and $`s^{\mathrm{ord}(\sigma)}=(\gamma_{k'},1)`$, then $`\Phi_m(s)=X([\gamma])`$. Here $`\gamma_{k'}`$ is obtained by applying $`a\to k'`$ entrywise, and $`[\gamma]`$ is the similarity class of $`\gamma`$ over $`a`$.

## Proof

Say that $`F`$ [lifts](../definitions/grh_lift_2.md) to $`F'`$ over $`\mathbb Z`$ if the common descent property in the statement holds with $`(\beta_\theta,B)`$ replaced by $`(F,F')`$. We first show that to produce some $`F'\in\mathrm{Hall}(k')`$ such that $`F`$ lifts to $`F'`$ over $`\mathbb Z`$, it suffices to give, for each $`m\in\mathbb N`$, an integral virtual character $`\Phi_m`$ of $`E_m`$ that descends to $`F`$ over $`k`$. Indeed, each $`\Phi_m`$ is a linear combination of characters of $`E_m`$ and is therefore a class function on $`E_m`$. Since $`(u,1)(g,1)(u,1)^{-1}=(ugu^{-1},1)`$ for $`u,g\in\mathrm{GL}_m(k')`$, the map $`g\mapsto\Phi_m((g,1))`$ is invariant under conjugation in $`\mathrm{GL}_m(k')`$. Every $`g\in\mathrm{GL}_m(k')`$ represents an invertible similarity class $`[g]`$ of dimension $`m`$ (as the dimension of a similarity class equals that of its underlying vector space), and two invertible matrices $`g,h\in\mathrm{GL}_m(k')`$ represent the same similarity class if and only if a $`k'`$-linear automorphism of $`(k')^m`$ intertwines them, i.e., they are conjugate in $`\mathrm{GL}_m(k')`$. We may therefore define $`F'\in\mathrm{Hall}(k')`$ unambiguously by setting $`F'([g])=\Phi_m((g,1))`$ on every invertible similarity class $`[g]`$ of dimension $`m`$ and $`F'(c)=0`$ on every noninvertible similarity class $`c`$. For descent over $`k'`$, an automorphism $`\sigma\in\mathrm{Gal}(k'/k)`$ whose fixed elements in $`k'`$ are all of $`k'`$ must be the identity, which has order $`1`$. Thus any $`s\in E_m`$ projecting to $`\sigma`$ with $`s^{\mathrm{ord}(\sigma)}=(\gamma,1)`$ for $`\gamma\in\mathrm{GL}_m(k')`$ satisfies $`s=(\gamma,1)`$, whence $`\Phi_m(s)=\Phi_m((\gamma,1))=F'([\gamma])`$. Consequently, the same $`\Phi_m`$ descends to $`F'`$ over $`k'`$ in every rank $`m`$, so $`F`$ lifts to $`F'`$ over $`\mathbb Z`$. Note also that descent in rank $`m`$ uses only the values of a Hall function on classes of elements of $`\mathrm{GL}_m(k)`$, all of which have dimension $`m`$.

Use $`*`$ for the Hall product, which at an endomorphism $`g`$ of $`V`$ sums the products of the two function values on $`g|_W`$ and on the induced endomorphism of $`V/W`$, over all $`g`$-stable subspaces $`W`$ of $`V`$. Let $`U`$ be the constant function with value $`1`$ in every dimension, let $`1`$ denote the Hall product unit supported in dimension zero, and let $`\mu`$ be the Hall product inverse of $`U`$. Write $`P(F)=F\cdot\mu`$ for the pointwise multiplication by $`\mu`$. Put $`C=C_\theta`$, [Green's cuspidal class function](../definitions/grh_hall_green_cuspidal.md), and $`T=P(C)`$. The definition of $`C`$ and the [induction product of the Green cuspidal function with the constant-one function](grh_green_cuspidal_mul_const_one.md) give

```math
C=P(\beta_\theta)*U,\qquad C*U=-\beta_\theta.
```

First obtain $`T'\in\mathrm{Hall}(k')`$ such that $`T`$ lifts to $`T'`$ over $`\mathbb Z`$. In rank zero, the vanishing of the Green cuspidal function in dimension zero gives $`C=0`$ on the dimension-zero class, so $`T`$ also vanishes there. The zero virtual character therefore descends to $`T`$ in that rank. For a positive rank $`m`$, choose a finite extension $`L/k`$ of degree $`m`$ inside $`K`$. Concretely, if $`q=|k|`$, the roots of $`x^{q^m}-x`$ in $`K`$ are distinct because its derivative is $`-1`$. They form a field because they are the fixed elements of the $`q^m`$-power Frobenius, and they contain the image of $`k`$. There are $`q^m`$ such roots, so this field has degree $`m`$ over $`k`$. The compatible maps from $`k'`$ and $`L`$ to $`K`$ give a $`k'`$-algebra homomorphism $`k'\otimes_k L\to K`$, sending $`a\otimes b`$ to the product of the images of $`a`$ and $`b`$. Now the [Shintani descent of a character induced from tensor-product units](grh_exists_torus_induced_descends_to.md) gives a representation character of $`E_m`$ descending to $`P(C)=T`$ over $`k`$. Since every character belongs to the algebra of virtual characters, this character is also an integral virtual character. Thus the construction in the opening paragraph supplies $`T'\in\mathrm{Hall}(k')`$ such that $`T`$ lifts to $`T'`$ over $`\mathbb Z`$.

For every $`d\in\mathbb N`$ we construct $`J\in\mathrm{Hall}(k)`$ and $`J'\in\mathrm{Hall}(k')`$ such that $`J`$ lifts to $`J'`$ over $`\mathbb Z`$ and $`C+J`$ vanishes on all classes of dimension less than $`d`$. For $`d=0`$, take the constant-one function on each side; the constant-one function over $`k`$ lifts to the constant-one function over $`k'`$, witnessed in every rank by the trivial character of $`E_m`$. The vanishing condition is vacuous.

For the induction step, write $`A=C+J`$ and define

```math
D=J*U-J,\qquad J_{\mathrm{new}}=(T-P(D))*U.
```

On the $`k'`$ side form $`D'=J'*U'-J'`$ and $`J'_{\mathrm{new}}=(T'-P'(D'))*U'`$, where $`U'`$ and $`P'`$ are the constant-one function and pointwise Möbius multiplication over $`k'`$. The facts that [common lifts are multiplicative for the Hall product](grh_lift_mul_2.md), that common lifts are compatible with subtraction (by taking the difference of the witnessing virtual characters in each rank) and with [pointwise multiplication by the Möbius function](grh_gap_lift_mul_mu.md), and that the constant-one functions lift to each other first give a common lift for $`D,D'`$, then for $`P(D),P'(D')`$, and finally for $`J_{\mathrm{new}},J'_{\mathrm{new}}`$. Using $`J=A-C`$ and the Hall unit law gives

```math
C-D=C-(A-C)*(U-1)=C*U+A*(1-U)=-\beta_\theta+A*(1-U).
```

Since $`P`$ is additive and $`T=P(C)`$, the defining identity for $`C`$ now yields

```math
C+J_{\mathrm{new}}=P\bigl(A*(1-U)\bigr)*U.
```

By induction, $`A`$ vanishes below dimension $`d`$. The function $`1-U`$ vanishes below dimension $`1`$, since both functions take value $`1`$ on the dimension-zero class. In a Hall product, vanishing below dimensions $`r`$ and $`s`$ implies vanishing below dimension $`r+s`$: on a space of smaller dimension, every stable subspace and its quotient have dimensions summing to the dimension of the space, so at least one factor in every summand is zero. This is the vanishing of the Hall product below the sum of dimension thresholds. Hence $`A*(1-U)`$ vanishes below dimension $`d+1`$. Pointwise multiplication by $`\mu`$ preserves that vanishing, and Hall multiplication by $`U`$ preserves it by the same product rule with $`s=0`$. This completes the induction.

Fix a rank $`m`$ and take the pair from the induction at $`d=m+1`$. Its rank-$`m`$ lift witness is an integral virtual character that descends to $`J`$. Since $`C+J`$ vanishes in dimension $`m`$, this same character descends to $`-C`$ in rank $`m`$. Doing this for each $`m`$ and applying the construction from the opening paragraph to these witnesses gives a function $`H\in\mathrm{Hall}(k')`$ such that $`-C`$ lifts to $`H`$ over $`\mathbb Z`$. Multiply this lift by the constant-one lift using the [multiplicativity of common lifts](grh_lift_mul_2.md). The resulting lift has left side $`(-C)*U=\beta_\theta`$ by the [induction product of the Green cuspidal function with the constant-one function](grh_green_cuspidal_mul_const_one.md), and right side $`B=H*U'`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Shintani/LabelCharacters.lean#L392-L403)

```lean
/-- Known result: The Brauer lift is a virtual character; cuspidal times Steinberg is induced from a
torus. -/
lemma exists_lift_brauerLift [IsAlgClosed K] : ∃ B : Hall k', Lift ℤ (brauerLift k θ) B :=
  ⟨_, by simpa using ((Lift.exists_lift_of_descendsTo (F := -greenCuspidal k θ) fun m ↦ (m.succ.rec
  ⟨_, _, .lift_constOne, nofun⟩ fun _ ⟨_, _, h, e⟩ ↦ ⟨_, _, .mul ((Lift.exists_lift_of_descendsTo
  (·.casesOn ⟨0, by simp [greenCuspidal_eq_zero_of_dim_lt_one]⟩ fun _ ↦
  (exists_torus_induced_descendsTo _ _ θ (finrank_extension ..)
  ((AlgHom.liftEquiv ..).1 IsAlgClosed.lift)).imp fun _ ↦ .imp (·.mem_virtualChars)
  (·.1))).choose_spec.sub ((h.mul .lift_constOne).sub h).mulMu) .lift_constOne,
  add_mul (brauerLift k θ).mulMu .. ▸ mul_apply_eq_zero_of_dim_lt (n := 0) (by
  peel mul_apply_eq_zero_of_dim_lt e (one_sub_constOne_pow_eq_zero 1); simp_all [sub_eq_add_neg,
    add_mul, mul_add, mulMu]; grind) nofun⟩
  : ∃ J J', Lift (k' := k') ℤ J J' ∧ ∀ c, c.dim < m.succ → (greenCuspidal k θ + J :) c = 0).elim
  fun _ ⟨_, l⟩ ↦ (l.1 m).imp (by aesop)).choose_spec.mul .lift_constOne)⟩
```
