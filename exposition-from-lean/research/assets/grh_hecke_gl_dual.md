---
type: lemma
title: "Inversion and uniformizer translation for the local Hecke operators of the general linear group"
status: draft
source:
  kind: note
depends_on: [lib_gl_hecke_double_coset_inverse]
uses_definitions: [lib_spherical_hecke_operators_gln, lib_gl_hecke_polynomial, grh_hecke_gl, grh_kw]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "heckeGL_dual"
  module: "Lib.Weil.Unramified.HeckeGL"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/HeckeGL.lean"
  lines: "190-193"
  statement_hash: "23d76a68be12"
  proof_hash: "2a2239733498"
---

## Statement

Let $`n`$ be a finite indexing set, let $`E`$ be a number field, and let $`w`$ be a finite place of $`E`$. Write $`F=E_w`$ for the completion, $`V`$ for its multiplicative valuation, $`G=\mathrm{GL}_n(F)`$, and $`K_w=\mathrm{GL}_n(\mathcal O_w)\subseteq G`$ for the integral subgroup, where $`\mathcal O_w`$ is the valuation ring. Write $`\exp(a)`$ for the multiplicative value corresponding to $`a\in\mathbb Z`$, so that $`\exp(0)=1`$ and $`\exp(a+b)=\exp(a)\exp(b)`$. For $`r\in\mathbb N`$, let $`C_r=K_w\varpi^{(r)}K_w`$ be the [basic double coset](../library/bump_automorphic_forms_representations/definitions/lib_spherical_hecke_operators_gln.md) of level $`r`$: it consists of the $`g\in G`$ such that $`V(g_{ab})\le 1`$ and $`V((g^{-1})_{ab})\le\exp(1)`$ for every $`a,b\in n`$, and $`V(\det g)=\exp(-r)`$, with $`r`$ viewed as an integer in the exponent.

Let $`A`$ be a commutative ring, let $`W`$ be an $`A`$-module, and let $`\pi`$ be an $`A`$-linear representation of $`G`$ on $`W`$. For $`f\colon G\to A`$, write $`\mathcal H(f)=\sum_{q\in G/K_w}f(\tilde q)\,\pi(\tilde q)`$ for the Hecke operator of $`f`$: the formal sum of $`f(g)\pi(g)`$ over one fixed chosen representative $`g`$ of each coset $`gK_w`$ in $`G/K_w`$. The sum is zero if infinitely many summands are nonzero. The [local Hecke operator](../definitions/grh_hecke_gl.md) is $`\pi(T_r)=\mathcal H(\mathbf 1_{C_r})`$, where the indicator takes values in $`A`$.

Let $`j,i\in\mathbb N`$, $`\varpi\in F^\times`$, and $`v\in W`$. Assume that $`\pi(k)v=v`$ for every $`k\in K_w`$, that $`V(\varpi)=\exp(-1)`$, and that $`|n|=i+j`$. Then

```math
\pi(\varpi I_n)\,\mathcal H\bigl(g\mapsto\mathbf 1_{C_i}(g^{-1})\bigr)v=\pi(T_j)v.
```

## Proof

If $`n`$ is empty, then $`G`$ is trivial, $`i=j=0`$, $`C_0=G`$, and both sides equal $`v`$. So let $`N=|n|\ge1`$, and number $`n`$ as $`\{1,\dots,N\}`$. Since $`V(\varpi)=\exp(-1)`$, the element $`\varpi`$ is a uniformizer of $`F`$. By the description of the double coset in [Spherical Hecke operators](../library/shimura_arithmetic_automorphic_functions/definitions/lib_gl_hecke_polynomial.md) $`T_j`$ and the Hecke polynomial of $`\mathrm{GL}_N`$, with $`g`$ and $`\varpi g^{-1}`$ integral and $`\det g`$ of valuation $`r`$, the basic double coset $`C_r`$ is $`K_w\varpi^{(r)}K_w`$ for $`0\le r\le N`$. There, $`\pi(T_r)v=\sum_{gK_w\subseteq C_r}\pi(g)v`$ for the $`K_w`$-fixed vector $`v`$, which is the local Hecke operator of this project.

Here $`i\le N`$ because $`i+j=N`$. The set $`C_i^{-1}`$ is right $`K_w`$-invariant, and by [Inverse of the double coset](../library/macdonald_symmetric_functions/assets/lib_gl_hecke_double_coset_inverse.md) $`K\varpi^{(i)}K`$ in $`\mathrm{GL}_N`$ it equals $`\varpi^{-1}C_{N-i}`$, a finite union of cosets $`gK_w`$. Since $`v`$ is $`K_w`$-fixed, the Hecke operator of the indicator of $`C_i^{-1}`$ is the sum $`\sum_{gK_w\subseteq C_i^{-1}}\pi(g)v`$, independent of the chosen representatives. The consequence stated in the cited result gives

```math
\pi(\varpi I_n)\sum_{gK_w\subseteq C_i^{-1}}\pi(g)v=\pi(T_{N-i})v=\pi(T_j)v .
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/HeckeGL.lean#L190-L193)

```lean
/-- Let ϖ be a uniformiser of E_w, n = i + j, and v fixed by GL_n(O_w). Acting on v by the
indicator of the inverse of the double coset of T_i and then by the scalar matrix ϖ gives
T_j v. -/
lemma heckeGL_dual (h : Valued.v ϖ.1 = exp (-1)) (e : Fintype.card n = i + j) : π (.scalar n ϖ)
    (heckeFun π (Kw ..) ((basicDoubleCoset n w i).indicator 1 ·⁻¹) v) = heckeGL π j v := by
  erw [eq_comm, ← π.inv_apply_eq_iff, ← (apply_heckeFun (by simp) (by simp) hv _).2]
  simp [indicator, basicDoubleCoset, -coe_units_inv, ← map_inv, *]; simp [field]; ac_rfl
```
