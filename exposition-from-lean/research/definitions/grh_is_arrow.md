---
type: definition
title: "Arrow Condition for a Theta-Lift Datum"
status: draft
depends_on: [grh_space_form, grh_rapid_functions, grh_space_is_form, grh_space_2, grh_theta_kernel, grh_space_height, grh_space_quot_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsArrow"
  module: "Lib.Weil.Lift.Arrow"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Arrow.lean"
  lines: "25-25"
  statement_hash: "44365f22d442"
  proof_hash: "469a3c3d1baa"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n,n'`$ be finite index sets with sign functions $`s:n\to\mathbb Z^\times`$ and $`t:n'\to\mathbb Z^\times`$. Let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](grh_space_2.md) for $`(E,n,s)`$ and $`(E,n',t)`$, respectively. For either space $`V`$, its data consist of a matrix $`J_V`$ over $`E`$ and an invertible adelic matrix $`x_V`$ such that $`x_V^*J_Vx_V`$, with $`J_V`$ embedded entrywise into the adeles, is the prescribed diagonal sign matrix at every infinite place and the identity at the finite places. Write $`G_V=G_{V,\infty}\times G_{V,f}`$ for the corresponding adelic unitary group and $`\Gamma_V`$ for its subgroup of rational points in these coordinates.

Let $`X`$ be a complex normed vector space. A [theta kernel](grh_theta_kernel.md) $`K\in\mathcal K^{S,T}(X)`$ consists of a monoid homomorphism $`\omega`$ from $`G_S\times G_T`$ to the continuous complex-linear endomorphisms of $`X`$, and a continuous complex-linear functional $`\theta:X\to\mathbb C`$. The evaluation map $`(g,h,v)\mapsto\omega(g,h)v`$ is jointly continuous. For every $`\gamma\in\Gamma_S`$, $`\delta\in\Gamma_T`$, $`g\in G_S`$, $`h\in G_T`$, and $`v\in X`$, one has $`\theta(\omega(\gamma g,\delta h)v)=\theta(\omega(g,h)v)`$.

For $`V=S`$ or $`T`$ and a type function $`k:G_{V,\infty}\to\mathbb C`$, a [bounded automorphic form of type](grh_space_is_form.md) $`k`$ on $`V`$ is a function $`F:G_V\to\mathbb C`$ that is continuous, left $`\Gamma_V`$-invariant, and right invariant under some open subgroup of $`G_{V,f}`$. It must be bounded in the sense that there exists $`C\in\mathbb R`$ such that $`|F(g)|\le C`$ for all $`g\in G_V`$. If $`k`$ is integrable with respect to the designated measure on $`G_{V,\infty}`$, it must also satisfy

```math
\int_{G_{V,\infty}} k(a)F\bigl(g(a,1)\bigr)\,da=F(g)\qquad\text{for every }g\in G_V.
```

These forms make up the space $`\mathcal A(V,k)`$ of [automorphic forms of type](grh_space_form.md) $`k`$. Fix type functions $`e:G_{S,\infty}\to\mathbb C`$ and $`e':G_{T,\infty}\to\mathbb C`$, and a datum $`\phi\in X`$. We say that $`\phi`$ is an arrow from $`e`$ to $`e'`$ for $`K`$ if, for every form $`y\in\mathcal A(S,e)`$, both of the following hold.

- The underlying function $`y`$ belongs to $`\mathcal A^{\mathrm{rd}}(S)`$, the [subrepresentation of automorphic functions of rapid decay](grh_rapid_functions.md) under right translation by $`G_{S,f}`$. Here rapid decay means that for every $`B\in\mathbb N`$ there exists $`C\in\mathbb R`$ such that $`|y(g)|\,\mathrm{ht}_S(g)^B\le C`$ for every $`g\in G_S`$, where $`\mathrm{ht}_S`$ is the [height](grh_space_height.md).
- The function on $`G_T`$ given by

  $`\displaystyle h\longmapsto\int_{G_S}\theta\bigl(\omega(g,h)\phi\bigr)y(g)\,d\mu_S(g)`$

  is a form of type $`e'`$ on $`T`$. Here $`\mu_S`$ is the [cutoff-weighted measure](grh_space_quot_measure.md) on $`G_S`$ obtained by weighting Haar measure with the chosen cutoff for counting measure on $`\Gamma_S`$. The integral uses the convention that it is zero when the integrand is nonintegrable.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Arrow.lean#L25-L25)

```lean
/-- For the kernel K, the datum φ is an arrow e → e': forms of type e on S are rapid, and their
lifts by φ are forms of type e' on T. -/
def IsArrow φ := ∀ y : S.Form e, ↑y ∈ S.rapidFunctions ∧ T.IsForm e' (lift K φ y)
```
