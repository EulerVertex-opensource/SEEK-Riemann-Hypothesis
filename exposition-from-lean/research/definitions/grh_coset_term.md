---
type: definition
title: "Vacuum-weighted Petersson term for a finite adelic coset"
status: draft
depends_on: [grh_space_form, lib_unitary_group_hermitian_adelic, grh_local_level, grh_vacuum_coeff, grh_coset_rep, grh_fin_multiplier, grh_gl_multiplier]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "cosetTerm"
  module: "Lib.SiegelWeil.RallisInner.SharpData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/RallisInner/SharpData.lean"
  lines: "72-73"
  statement_hash: "af9375db9cd7"
  proof_hash: "567a70eebc44"
uses_definitions: [grh_form_rep, grh_space_petersson, grh_space_quot_measure]
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and Weil data, let $`n`$ be a finite index set, and let $`s\colon n\to\mathbb Z^\times`$ be a sign vector. Fix a space $`S`$ of type $`s`$, consisting of a matrix $`J`$ over $`E`$ and a point $`x\in\mathrm{GL}_n(\mathbb A_E)`$ such that $`x^*Jx`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places, with $`J`$ embedded in the adeles. Write $`G_f=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=1\}`$ for the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) and let $`G_\infty`$ be the product of the complex unitary groups of $`\mathrm{diag}(s)`$ over the infinite places of $`E`$.

Take $`M\in\mathbb N`$, a continuous circle-valued character $`b`$ of the norm-one adeles that is trivial on rational points, and any set $`A`$ of finite places of $`E`$. Let $`K_A=\{h\in G_f:h_w\in\mathrm{GL}_n(\mathcal O_{E_w})\text{ for every }w\in A\}`$ be the [local level subgroup](grh_local_level.md), where membership in the local general linear group means that both the matrix and its inverse have integral entries. Let $`e\colon G_\infty\to\mathbb C`$ be any function and let $`y',y\in\mathcal A(S,e)`$. This is the complex space of [bounded automorphic forms](grh_space_form.md) for $`S`$ of type $`e`$, whose elements $`F`$ satisfy the archimedean convolution identity $`R_\infty(e)F=F`$ whenever $`e`$ is integrable.

For a left coset $`\gamma\in G_f/K_A`$, start with a fixed representative of $`\gamma`$. Let $`g=r_\gamma`$ be the [coset representative](grh_coset_rep.md) obtained by keeping its components at the places of $`A\cup\overline A`$ and setting every other component to the identity, where $`\overline A`$ is the set of conjugate places. We write $`\langle y',y\rangle_\gamma`$ (for fixed $`M`$, $`b`$, $`A`$) for the vacuum-weighted Petersson term, and use the resulting element of $`G_f`$ in both factors of the defining formula

```math
\langle y',y\rangle_\gamma
=\bigl(b(\det(1,g))\,\Delta_f(g)^M\bigr)^{-1}
\,\langle y',R_{S,e}(g)y\rangle_{\mathrm{Pet}}.
```

Here $`\det(1,g)`$ is the norm-one adelic determinant with identity archimedean part, and $`\Delta_f(g)`$ is the [finite multiplier](grh_fin_multiplier.md) of $`g`$, the [multiplier](grh_gl_multiplier.md) $`\Delta_{\mathrm{GL}}`$ of the underlying invertible finite adelic matrix. The scalar factor is the [vacuum coefficient](grh_vacuum_coeff.md) $`c^{\mathrm{vac}}_{M,b}(g)`$. The inverse is taken in $`\mathbb C`$ with $`0^{-1}=0`$. The action is the finite-adelic right translation, $`(R_{S,e}(g)y)(u)=y(u(1,g))`$ for $`u\in G_\infty\times G_f`$. The Petersson inner product $`\langle F,F'\rangle_{\mathrm{Pet}}`$ on $`\mathcal A(S,e)`$ equals the [Petersson product](grh_space_petersson.md) for $`S`$ by the [identification of the inner product on forms with the Petersson product](../assets/grh_inner_eq_petersson.md); the hypotheses of that identification hold because $`S`$ is a Hermitian space with a chosen adelic point of type $`s`$, $`e\colon G_\infty\to\mathbb C`$ is an arbitrary function, and $`y', R_{S,e}(g)y\in\mathcal A(S,e)`$. Explicitly, for $`F,F'\in\mathcal A(S,e)`$,

```math
\langle F,F'\rangle_{\mathrm{Pet}}=\int_{G_\infty\times G_f}\overline{F(u)}\,F'(u)\,d\mu_S(u),
```

where $`\mu_S`$ is the prescribed [cutoff-weighted measure](grh_space_quot_measure.md) on $`G_\infty\times G_f`$ for $`S`$; in particular, the pairing is conjugate-linear in its first argument and linear in its second.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/RallisInner/SharpData.lean#L72-L73)

```lean
/-- The term ρ(g)⟨y′, R(g)y⟩ of a coset γ of the elements integral at A, with g = `cosetRep` γ,
R = `formRep` (right translation) and ρ
= `vacuumCoeff` M b. -/
def cosetTerm M b A {e} (y' y : S.Form e) (γ : Gf E n ⧸ localLevel n A) := vacuumCoeff M b
    (cosetRep γ).1 * inner ℂ y' (S.formRep _ (cosetRep γ) y)
```
