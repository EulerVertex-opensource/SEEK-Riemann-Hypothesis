---
type: lemma
title: "A spherical Hecke eigenform away from a finite set lies in an isotypic subspace"
status: draft
source:
  kind: note
depends_on: [grh_eventually_not_mem_star_not_mem, grh_has_hecke_poly_at_iff]
uses_definitions: [grh_is_spherical_off, grh_isotypic_2, grh_eigenforms_at, grh_space_2, grh_space_forms, grh_hecke_split]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_isotypic_of_isSphericalOff"
  module: "Lib.Adelic.CuspForms.BaseLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/BaseLevel.lean"
  lines: "100-105"
  statement_hash: "939ec3755a5a"
  proof_hash: "4268f59b3d1a"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n`$ be a finite index set, put $`N=|n|`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n)`$ with all signs $`1`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ with $`x^*Jx=I`$ at every place, using the diagonal adelic image of $`J`$. Let $`\kappa`$ be a weight, given at each infinite place by a sequence of natural numbers and an integer determinant exponent. Write $`W=\mathcal A_\kappa(V)`$ for the complex vector space of [algebraic modular forms](../definitions/grh_space_forms.md) of weight $`\kappa`$ on $`V`$, with its right translation action.

Let $`S`$ be a finite set of finite places of $`E`$, let $`f\in W`$, and let $`P`$ assign a polynomial $`P(w)\in\mathbb C[X]`$ to every finite place $`w`$. Write $`\bar w`$ for the conjugate place. Let $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$, where $`G_f`$ is the finite adelic unitary group for the identity form and $`\widehat{\mathcal O}_E`$ is the ring of everywhere integral finite adeles. Assume $`f\ne0`$ and that $`f`$ is fixed by every element of $`K_0`$ whose component at each place in $`S`$ is the identity.

For each finite place $`w`$ with $`\bar w\ne w`$ and $`w,\bar w\notin S`$, assume that $`f`$ is fixed by $`K_w`$, the subgroup of $`K_0`$ with identity components away from $`w,\bar w`$, and that there is a sequence $`t_w\colon\mathbb N\to\mathbb C`$ satisfying

```math
P(w)=\sum_{j=0}^{N}(-1)^j q_w^{\binom{j}{2}}t_w(j)X^{N-j},
\qquad T_{w,j}f=t_w(j)f\quad\text{for every }j\in\mathbb N.
```

Here $`q_w`$ is the residue field cardinality and $`T_{w,j}`$ is the [Hecke operator at the split place](../definitions/grh_hecke_split.md) $`w`$ for the right translation representation of $`W`$.

Then there exists an [isotypic subspace](../definitions/grh_isotypic_2.md) $`A\in\mathrm{Isot}_\kappa(V)`$ with $`f\in A`$ and $`f\ne0`$. A complex subspace $`A`$ is isotypic here if there is an assignment $`t`$ of a sequence $`t(w)\colon\mathbb N\to\mathbb C`$ to every finite place $`w`$ such that, for each $`g\in W`$, membership $`g\in A`$ is equivalent to the following condition holding at all but finitely many finite places $`w`$. If $`\bar w\ne w`$, then $`g`$ is fixed by $`K_w`$ and $`T_{w,j}g=t(w)(j)g`$ for every $`j\in\mathbb N`$. At a nonsplit place the condition is automatic.

## Proof

Set $`t(w)=t_w`$ at each finite place $`w`$ with $`\bar w\ne w`$ and $`w,\bar w\notin S`$, and let $`t(w)`$ be the zero sequence elsewhere. For each finite place $`w`$, let $`\mathcal A_\kappa(V)_{w,t(w)}`$ be the [local eigenspace](../definitions/grh_eigenforms_at.md) of $`W`$ for $`t(w)`$: if $`\bar w\ne w`$ it is the intersection of the $`K_w`$-fixed subspace with the eigenspaces $`\ker(T_{w,j}-t(w)(j)\,\mathrm{id})`$ for all $`j\in\mathbb N`$, and if $`\bar w=w`$ it is all of $`W`$. In either case, $`\mathcal A_\kappa(V)_{w,t(w)}`$ is a complex subspace of $`W`$.

Let $`A`$ be the set of $`g\in W`$ that lie in $`\mathcal A_\kappa(V)_{w,t(w)}`$ for all but finitely many finite places $`w`$. Since each $`\mathcal A_\kappa(V)_{w,t(w)}`$ is a complex subspace of $`W`$, it contains $`0`$, so $`0\in A`$. Given $`g,h\in A`$ and $`\alpha,\beta\in\mathbb C`$, let $`F_g`$ and $`F_h`$ be the finite sets of finite places $`w`$ at which $`g\notin\mathcal A_\kappa(V)_{w,t(w)}`$ and $`h\notin\mathcal A_\kappa(V)_{w,t(w)}`$, respectively. At every finite place $`w`$ outside the finite union $`F_g\cup F_h`$, both $`g`$ and $`h`$ lie in the same complex subspace $`\mathcal A_\kappa(V)_{w,t(w)}`$ for the fixed sequence $`t(w)`$, so $`\alpha g+\beta h\in\mathcal A_\kappa(V)_{w,t(w)}`$; hence $`\alpha g+\beta h\in A`$. Therefore $`A`$ is a complex subspace of $`W`$, and it is isotypic with witness $`t`$ by construction.

Finally, by [cofinite avoidance of prescribed finite places](grh_eventually_not_mem_star_not_mem.md) (with $`\ell=1`$), all but finitely many finite places $`w`$ satisfy $`w\notin S`$ and $`\bar w\notin S`$ (namely, all places outside the finite set $`S\cup\{\bar v:v\in S\}`$). At every such place $`w`$, if $`\bar w\ne w`$ then $`f\in\mathcal A_\kappa(V)_{w,t(w)}`$ by hypothesis since $`t(w)=t_w`$, while if $`\bar w=w`$ then $`\mathcal A_\kappa(V)_{w,t(w)}=W`$ automatically contains $`f`$. Hence $`f\in A`$, and $`f\ne 0`$ by hypothesis.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/BaseLevel.lean#L100-L105)

```lean
/-- A nonzero form of maximal level off S that is a spherical Hecke eigenform at every split w
with w, w̄ not in S lies in some isotypic space. -/
lemma exists_isotypic_of_isSphericalOff {P} (h : IsSphericalOff S f.1 P) : ∃ x : Isotypic V κ,
  f ∈ x.1 ∧ f ≠ 0 := by
  choose! _ _ _ t _ using by simpa [IsSphericalOff, hasHeckePolyAt_iff, -mem_levelSpace] using h
  use ⟨.ofLinearComb {f | ∀ᶠ w in cofinite, f ∈ eigenformsAt V κ w (t w)} ⟨0, by simp⟩ fun _ a _ b _
    _ ↦ a.out.mp (.mono b (by bound)), t, by tauto⟩, (eventually_notMem_star_notMem 1 S).mono
    (by simp_all [eigenformsAt, -mem_levelSpace])
```
