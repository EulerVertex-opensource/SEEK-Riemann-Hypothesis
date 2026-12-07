---
type: definition
title: "Sharp finite Weil data"
status: draft
depends_on: [grh_u1d4ae, grh_space_hom, grh_weil_matrix_coeff, lib_unitary_group_hermitian_adelic, grh_std_level_index, grh_is_clean, grh_weil_data, grh_space_2, grh_data_inner, grh_integrated, grh_fin_heis_op, grh_proj_on, grh_pair_weil, grh_name]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSharp"
  module: "Lib.SiegelWeil.RallisInner.SharpData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/RallisInner/SharpData.lean"
  lines: "86-93"
  statement_hash: "a4a474a41bba"
  proof_hash: "880c5f4e495f"
uses_definitions: [grh_kf]
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with the specified [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ and $`m`$ be finite index sets with sign functions $`s:n\to\{\pm1\}`$ and $`t:m\to\{\pm1\}`$. Let $`S`$ and $`T`$ be the corresponding [Hermitian spaces with adelic frames](grh_space_2.md). For example, the frame of $`S`$ carries its Gram matrix to $`\mathrm{diag}(s)`$ at every infinite place and to the identity at the finite places. Write $`V=\mathrm{Hom}(S,T)`$ for the [Hom space](grh_space_hom.md), with coordinates indexed by $`m\times n`$, signs $`(i,j)\mapsto t(i)s(j)`$, Gram matrix $`J_T\otimes(J_S^{-1})^{\mathsf T}`$, and adelic frame $`x_T\otimes(x_S^{-1})^{\mathsf T}`$.

Let $`b`$ be a continuous circle-valued character of the norm-one adeles of $`E`$, trivial on the norm-one elements coming from $`E`$. Let $`S_0`$ be any set of finite places of $`E`$, let $`F\in\mathcal S(V)`$ be an element of the [adelic Heisenberg vacuum model](grh_u1d4ae.md), let $`J\le G_f(E,n)`$, and let $`c\in\mathbb C`$. Here $`G_f(E,n)=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=1\}`$, where $`g^*`$ is the conjugate transpose, and $`K_0=G_f(E,n)\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ is the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), where $`\widehat{\mathcal O}_E`$ is the ring of everywhere-integral finite adeles. Write $`\langle\ ,\ \rangle_V`$ for the [integral pairing](grh_data_inner.md) on $`\mathcal S(V)`$, conjugate-linear in its first argument, and $`I_V(v)F`$ for the [integrated Heisenberg action](grh_integrated.md) of the archimedean factor. Its argument $`v`$ ranges over the full archimedean Fock model for $`V`$, with coordinates indexed by the infinite places of $`E`$ and $`m\times n`$, and signs $`t(i)s(j)`$ at each infinite place.

We say that $`F`$ is sharp for $`(b,S_0,J,c)`$ if the following six conditions hold.

1. The self-pairing $`\langle F,F\rangle_V`$ is nonzero.
2. The vector $`F`$ belongs to the complex linear span of the translates of the adelic vacuum by the [finite Heisenberg operators](grh_fin_heis_op.md) $`\varrho_f(x)`$.
3. For every set $`A`$ of finite places and every $`v`$ in the archimedean Fock model, if $`S_0\cap A=\varnothing`$, then $`P^A_VI_V(v)F=I_V(v)F`$. Here $`P^A_V`$ is the [finite-place averaging operator](grh_proj_on.md), the strong integral of the finite Heisenberg operators at the $`A\cup\overline A`$ components of vectors in $`\widehat{\mathcal O}_E^{m\times n}`$, with the lattice given Haar mass one.
4. For every $`g\in G_f(E,n)`$ whose component at each $`w\notin S_0`$ belongs to $`\mathrm{GL}_n(\mathcal O_w)`$, the coefficient satisfies

   $`\displaystyle \big\langle F,\omega_{1,b}((1,g),1)F\big\rangle_V =\begin{cases} \langle F,F\rangle_V & \text{if }g\in J\cap K_0,\\ 0 & \text{if }g\notin J\cap K_0. \end{cases}`$

   Here $`\omega_{1,b}`$ is the [determinant-twisted Weil representation](grh_pair_weil.md) of the product of the two adelic unitary groups with characters $`1`$ and $`b`$, so the left side is the [matrix coefficient](grh_weil_matrix_coeff.md) $`c^b_{F,F}((1,g))`$. The element $`(1,g)`$ has identity archimedean component in the group for $`S`$, and the second input is the identity in the group for $`T`$. The condition $`g_w\in\mathrm{GL}_n(\mathcal O_w)`$ requires that both $`g_w`$ and its inverse have integral entries.

5. With $`d=[K_0:J\cap K_0]`$ the [standard level index](grh_std_level_index.md), a natural number set to $`0`$ when the index is infinite, one has $`\langle F,F\rangle_V/d=c`$. The denominator is viewed in $`\mathbb C`$, and the quotient is $`0`$ when $`d=0`$.
6. For every $`v`$ in the archimedean Fock model, $`I_V(v)F`$ is [clean](grh_is_clean.md). This means that either $`s(i)=s(j)`$ for all $`i,j\in n`$, or there exist a set $`A`$ of finite places, a function $`\Psi:(\mathbb A_{E,f})^{m\times n}\to\mathbb C`$, a finite place $`w`$, and a vector $`f\in\mathcal S(V)`$ with the following properties. The sets $`A`$ and $`\overline A`$ are disjoint. The function $`\Psi`$ depends only on the components at $`A`$, is locally constant, and the projections onto $`A`$ of all vectors where $`\Psi`$ is nonzero lie in a compact subset of $`(\mathbb A_{E,f})^{m\times n}`$, where the projection zeros out the components outside $`A`$. For every $`y`$ with $`\Psi(y)\ne0`$, the $`m\times n`$ matrix $`(y(i,j)_w)_{i,j}`$ has a left inverse over the completion $`E_w`$. Finally, $`I_V(v)F=\mathcal N_A(\Psi)f`$, with $`\mathcal N_A`$ the [naming map](grh_name.md) for $`V`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/RallisInner/SharpData.lean#L86-L93)

```lean
/-- F is a finite datum, ⟨F,F⟩ ≠ 0, vacuum off S₀, all v ⊗ F clean (`IsClean`); for g
integral off S₀, ⟨F, ω(g)F⟩/[K₀ : J∩K₀] is c on J∩K₀ and ⟨F, ω(g)F⟩ = 0 elsewhere. -/
structure IsSharp S₀ (F : 𝒮 (S.hom T)) J c where
  self_ne_zero : dataInner _ F F ≠ 0
  mem_finitePart : F ∈ finitePart _
  vacuum_off A v : Disjoint S₀ A → projOn _ A (integrated _ v F) = integrated _ v F
  coeffIntegrand_eq : ∀ g ∈ localLevel n S₀ᶜ,
    weilMatrixCoeff b F F g = if g ∈ J ⊓ Kf E n then dataInner _ F F else 0
  mass_eq : dataInner _ F F / stdLevelIndex J = c
  clean v : IsClean (integrated _ v F)
```
