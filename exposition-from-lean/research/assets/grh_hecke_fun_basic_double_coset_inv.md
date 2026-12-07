---
type: lemma
title: "The inverse basic Hecke operator as a sum over residue-field subspaces"
status: draft
source:
  kind: note
depends_on: [lib_hecke_double_coset_lattices, grh_hecke_gl_eq_sum]
uses_definitions: [lib_spherical_hecke_operators_gln, grh_basic_coset_rep, grh_kw]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "heckeFun_basicDoubleCoset_inv"
  module: "Lib.Weil.Unramified.HeckeGL"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/HeckeGL.lean"
  lines: "172-176"
  statement_hash: "26bb6c7d8e04"
  proof_hash: "a0f581e7b19e"
---

## Statement

Let $`n`$ be a finite index set, let $`E`$ be a number field, and let $`w`$ be a finite place of $`E`$. Write $`E_w`$ for the completion, $`\mathcal O_w`$ for its ring of integers, and $`k_w`$ for its residue field. Set $`G=\mathrm{GL}_n(E_w)`$ and let $`K_w=\mathrm{GL}_n(\mathcal O_w)\subseteq G`$ be the integral subgroup, with rows and columns indexed by $`n`$. Let $`A`$ be a commutative ring, $`W`$ an $`A`$-module, and $`\pi`$ an $`A`$-linear representation of $`G`$ on $`W`$.

For $`j\in\mathbb N`$, let $`D_j=K_w\varpi^{(j)}K_w`$ be the [basic double coset](../library/bump_automorphic_forms_representations/definitions/lib_spherical_hecke_operators_gln.md) of level $`j`$, consisting of the $`g\in G`$ for which $`g`$ and $`\varpi g^{-1}`$ have entries in $`\mathcal O_w`$ and $`\mathrm{ord}_w(\det g)=j`$, where $`\varpi`$ is the chosen uniformizer and $`\mathrm{ord}_w(\varpi)=1`$. For each subspace $`U\le k_w^n`$, let $`g_U`$ be the [basic coset representative](../definitions/grh_basic_coset_rep.md), the chosen element of $`D_{\dim_{k_w}U}`$ whose reduction has kernel $`U`$. Write $`\mathbf 1_{D_j}`$ for the $`A`$-valued indicator of $`D_j`$. For $`f:G\to A`$, write $`H(f)=\sum_{q\in G/K_w}f(\tilde q)\,\pi(\tilde q)`$ for the Hecke operator of $`f`$: the finite-support sum of $`f(x)\pi(x)`$ over the chosen representatives $`x`$ of the cosets $`xK_w`$, with value zero if infinitely many terms are nonzero.

For every $`j\in\mathbb N`$ and every $`v\in W`$ fixed by $`K_w`$,
```math
H\bigl(x\mapsto\mathbf 1_{D_j}(x^{-1})\bigr)v
=\sum_{\substack{U\le k_w^n\\ \dim_{k_w}U=j}}\pi(g_U^{-1})v.
```

## Proof

This is the coset description of the [cited result](../library/macdonald_symmetric_functions/assets/lib_hecke_double_coset_lattices.md), transported by the inverse transpose. The normalization differs from that result only through the inverse indicator $`x\mapsto\mathbf 1_{D_j}(x^{-1})`$, which is handled by this transport, and through the representatives $`g_U`$, which are matched with lattices in the proof of [the sum formula for the Hecke operator](grh_hecke_gl_eq_sum.md); the finite-sum convention plays no role since all supports below are finite.

Let $`\theta(x)=(x^{\mathsf T})^{-1}`$. It is an automorphism of $`G`$ with $`\theta(K_w)=K_w`$, so $`\pi'=\pi\circ\theta`$ is a representation of $`G`$ on $`W`$ for which $`v`$ is still $`K_w`$-fixed, and $`xK_w\mapsto\theta(x)K_w`$ is a bijection of $`G/K_w`$. Since $`v`$ is $`K_w`$-fixed, $`\pi(x)v`$ depends only on $`xK_w`$. Moreover $`\mathbf 1_{D_j}(\theta(x)^{-1})=\mathbf 1_{D_j}(x^{\mathsf T})=\mathbf 1_{D_j}(x)`$ by transpose invariance of the basic double coset. Reindexing the coset sum along $`\theta`$, as in the change of group for Hecke operators, therefore gives

```math
H\bigl(x\mapsto\mathbf 1_{D_j}(x^{-1})\bigr)v=\sum_{q\in G/K_w}\mathbf 1_{D_j}(\tilde q)\,\pi'(\tilde q)v=\pi'(T_j)v .
```

By [the sum formula for the Hecke operator](grh_hecke_gl_eq_sum.md) applied to $`\pi'`$, this equals $`\sum_{\dim U=j}\pi'(g_U^{\mathsf T})v=\sum_{\dim U=j}\pi(g_U^{-1})v`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/HeckeGL.lean#L172-L176)

```lean
/-- For v fixed by K = GL_n(O_w), the function g ↦ 1_D(g⁻¹), D = `basicDoubleCoset` j, sends v to
∑_U π(γ_U⁻¹)v, over the j-dimensional subspaces U of k_w^n, with k_w the residue field and γ_U =
`basicCosetRep` U. -/
lemma heckeFun_basicDoubleCoset_inv : heckeFun π (Kw ..) ((basicDoubleCoset n w j).indicator 1 ·⁻¹)
  v = ∑ U with finrank (ResField w) (SubmoduleElem U) = j, π (basicCosetRep U)⁻¹
  v := by rw [(heckeFun_eq_sum (by simp) hv _ (r := basicCosetRep⁻¹) (inv_surjective.forall.2 fun g
  _ ↦ ⟨residueKer g.1, _⟩)).2, sum_congr rfl] <;> simp [QuotientGroup.eq,
  indicator, InjOn] <;> grind [finrank_residueKer, basicCosetRep, mul_inv_mem_Kw_iff]
```
