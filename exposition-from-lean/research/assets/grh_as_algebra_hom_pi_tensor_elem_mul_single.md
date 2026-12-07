---
type: lemma
title: "A pure tensor with $`x`$ in the $`i`$-th slot and $`1`$ elsewhere acts through the restriction of $`\\rho`$ to the $`i`$-th factor"
status: draft
source:
  kind: note
  location: "Appendix A, item A.42 of the paper"
depends_on: [grh_as_algebra_hom_eq_sum]
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "asAlgebraHom_piTensorElem_mulSingle"
  module: "Lib.General.Groups.CentralProjections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/CentralProjections.lean"
  lines: "32-35"
---

## Statement

Let $`\iota`$ be a finite type with decidable equality (classical), and for each $`i\in\iota`$ let $`G_i`$ be a finite group. Put $`G=\prod_{j\in\iota}G_j`$. Let $`V`$ be a $`\mathbb C`$-vector space and let $`\rho`$ be a monoid homomorphism $`G\to\mathrm{End}_{\mathbb C}(V)`$ (a representation of $`G`$ on $`V`$ over $`\mathbb C`$). Write $`\tilde\rho:\mathbb C[G]\to\mathrm{End}_{\mathbb C}(V)`$ for the induced algebra homomorphism (the linear extension of $`\rho`$), and let $`\bigotimes_j^{\mathrm{grp}}:\prod_j\mathbb C[G_j]\to\mathbb C[G]`$ be the multiplicative map with

```math
\mathrm{coeff}_s\big(\bigotimes_j^{\mathrm{grp}}(y)\big)=\prod_{j}\mathrm{coeff}_{s_j}(y_j)\qquad(s\in G).
```

Let $`\mathrm{in}_i:G_i\to G`$ be the monoid hom $`t\mapsto(1,\dots,t,\dots,1)`$ (the inclusion of the $`i`$-th factor). Then for every $`i\in\iota`$ and every $`x\in\mathbb C[G_i]`$, with $`e_i(x)\in\prod_j\mathbb C[G_j]`$ the family equal to $`x`$ at $`i`$ and to the unit $`1_{\mathbb C[G_j]}`$ at $`j\ne i`$,

```math
\tilde\rho\big(\bigotimes_j^{\mathrm{grp}}(e_i(x))\big)=\widetilde{\rho\circ \mathrm{in}_i}\,(x)\quad\text{in }\mathrm{End}_{\mathbb C}(V).
```

## Proof

Throughout, $`m:=\mathrm{in}_i:G_i\to G`$. It is injective, with $`(m\,t)_i=t`$ and $`(m\,t)_j=1`$ for $`j\neq i`$. The group $`G`$ is finite (finite product of finite groups, $`\iota`$ finite), so the [coefficient-sum formula for the group-algebra action (Lemma A.15)](grh_as_algebra_hom_eq_sum.md) applies to $`G`$ and to $`G_i`$: for any representation $`\sigma`$ of a finite group $`H`$ and $`a\in\mathbb C[H]`$, $`\tilde\sigma(a)=\sum_{h\in H}\mathrm{coeff}_h(a)\,\sigma(h)`$. (This holds because $`\tilde\sigma`$ is the linear extension of $`\sigma`$ and $`a=\sum_h \mathrm{coeff}_h(a)\,\delta_h`$ is a finite sum.)

Set $`y:=e_i(x)`$ and $`c(s):=\mathrm{coeff}_s(\bigotimes_j^{\mathrm{grp}}(y))=\prod_j\mathrm{coeff}_{s_j}(y_j)`$ for $`s\in G`$. Then $`y_i=x`$ and $`y_j=1`$ for $`j\ne i`$. The unit $`1=\delta_1`$ of $`\mathbb C[G_j]`$ has $`\mathrm{coeff}_u(1)=1`$ if $`u=1`$ and $`0`$ otherwise.

**Step 1: $`c`$ vanishes outside the range of $`m`$.** Suppose $`s\notin\mathrm{range}(m)`$. If $`s_j=1`$ for all $`j\ne i`$, then $`s=m(s_i)`$ (both elements of $`G`$ agree at $`i`$ and have coordinate $`1`$ elsewhere). That contradicts $`s\notin\mathrm{range}(m)`$. So there is $`j\ne i`$ with $`s_j\ne1`$. The $`j`$-th factor of $`c(s)`$ is $`\mathrm{coeff}_{s_j}(1)=0`$, hence $`c(s)=0`$.

**Step 2: $`c(m\,t)=\mathrm{coeff}_t(x)`$ for $`t\in G_i`$.** Split the product into the factor at $`i`$ and the product over the remaining indices:

```math
c(m\,t)=\mathrm{coeff}_{t}(x)\cdot\prod_{j\ne i}\mathrm{coeff}_{1}(1)=\mathrm{coeff}_t(x)\cdot 1,
```

since $`(m\,t)_i=t`$ and $`(m\,t)_j=1`$ for $`j\neq i`$, and $`\mathrm{coeff}_1(1_{\mathbb C[G_j]})=1`$.

**Step 3: reduce the sum.** By the [coefficient-sum formula for the group-algebra action (Lemma A.15)](grh_as_algebra_hom_eq_sum.md) for $`\rho`$ on $`G`$,

```math
\tilde\rho(\bigotimes_j^{\mathrm{grp}}(y))=\sum_{s\in G}c(s)\,\rho(s).
```

By Step 1 the summand $`c(s)\rho(s)`$ is $`0`$ for $`s`$ outside $`\mathrm{range}(m)`$, and $`m`$ is injective as the inclusion of the $`i`$-th factor. Therefore, by reindexing the sum over the range of $`m`$, the sum over $`G`$ equals the sum over $`t\in G_i`$ of the summand at $`m\,t`$:

```math
\sum_{s\in G}c(s)\rho(s)=\sum_{t\in G_i}c(m\,t)\,\rho(m\,t)=\sum_{t\in G_i}\mathrm{coeff}_t(x)\,(\rho\circ m)(t),
```

using Step 2.

**Step 4: conclude.** Applying the [coefficient-sum formula for the group-algebra action (Lemma A.15)](grh_as_algebra_hom_eq_sum.md) to the representation $`\rho\circ m`$ of the finite group $`G_i`$ gives

```math
\widetilde{\rho\circ m}(x)=\sum_{t\in G_i}\mathrm{coeff}_t(x)\,(\rho\circ m)(t).
```

The two right-hand sides agree, which proves the claim. $`\qquad\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/CentralProjections.lean#L32-L35)

```lean
lemma asAlgebraHom_piTensorElem_mulSingle i x : ρ.asAlgebraHom (piTensorElem (Pi.mulSingle i x)) =
  asAlgebraHom (ρ.comp (.mulSingle G i)) x := by rw [asAlgebraHom_eq_sum, asAlgebraHom_eq_sum,
  Fintype.sum_of_injective _ (Pi.mulSingle_injective i)] <;> simp_all [Finset.prod_congr rfl,
  Fintype.prod_eq_mul_prod_compl i, Pi.mulSingle, update_eq_iff, -not_forall]
```
