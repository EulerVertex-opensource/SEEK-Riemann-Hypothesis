---
type: definition
title: "Clean vectors in the adelic Weil model"
status: draft
depends_on: [grh_is_schwartz_bruhat_2, grh_vec_to_mat, grh_space_hom, grh_name, grh_heisenberg_comb, grh_schrodinger_comb]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsClean"
  module: "Lib.SiegelWeil.RallisInner.SharpData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/RallisInner/SharpData.lean"
  lines: "81-82"
  statement_hash: "1188e1dc556a"
  proof_hash: "dcc6b11820be"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with fixed Weil data. Let $`n`$ and $`m`$ be finite index sets, with sign vectors $`s:n\to\mathbb Z^\times`$ and $`t:m\to\mathbb Z^\times`$. Let $`S`$ and $`T`$ be the respective Hermitian spaces with adelic frames. For example, $`S`$ consists of a Gram matrix $`J_S`$ over $`E`$ and a frame $`x_S\in\mathrm{GL}_n(\mathbb A_E)`$ for which $`x_S^*J_Sx_S`$, with $`J_S`$ embedded in the adeles, is $`\mathrm{diag}(s)`$ at every infinite place and the identity at every finite place. The data for $`T`$ are defined using $`m`$ and $`t`$.

Put $`V=\mathrm{Hom}(S,T)`$, the [Hom space](grh_space_hom.md), with index set $`m\times n`$, Gram matrix $`J_T\otimes(J_S^{-1})^{\mathsf T}`$, adelic frame $`x_T\otimes(x_S^{-1})^{\mathsf T}`$, and signs $`(i,j)\mapsto t(i)s(j)`$. Let $`F\in\mathcal S(V)`$, the complex Banach model of integrable functions $`c`$ on $`\mathbb A_E^{m\times n}`$ satisfying

```math
c(x)=\int c(u)\,\beta(u,x)\,e(x-u)\,d\mu(u)
```

with the $`L^1`$ norm. Here $`\beta`$, $`e`$, and $`\mu`$ are the adelic Heisenberg bicharacter for the signs of $`V`$, the vacuum function, and the vacuum measure, respectively. Write $`X=\mathbb A_{E,f}^{m\times n}`$ for the finite adelic coordinate space.

We say that $`F`$ is clean if at least one of the following conditions holds.

1. For every $`i,j\in n`$, $`s(i)=s(j)`$. This condition is vacuous when $`n`$ is empty.
2. There exist, in order, a set $`A`$ of finite places of $`E`$, a function $`\Psi:X\to\mathbb C`$, a finite place $`w`$ of $`E`$, and a vector $`f\in\mathcal S(V)`$ satisfying all of the following.
   - $`A\cap\overline A=\varnothing`$, where $`\overline A`$ is the conjugate set of places; that is, $`A`$ is disjoint from its conjugate.
   - The function $`\Psi`$ is [Schwartz–Bruhat above](grh_is_schwartz_bruhat_2.md) $`A`$ in the following sense. Write $`e_A`$ for the finite adele with component $`1`$ at the places in $`A`$ and $`0`$ elsewhere, acting coordinatewise on $`X`$. Then $`\Psi(e_Ay)=\Psi(y)`$ for every $`y\in X`$, $`\Psi`$ is locally constant on $`X`$, and there is a compact set $`C\subseteq X`$ such that $`e_Ay\in C`$ whenever $`\Psi(y)\ne0`$.
   - For every $`y\in X`$ with $`\Psi(y)\ne0`$, the matrix $`Y_w(y)\in\mathrm{Mat}_{m\times n}(E_w)`$ whose $`(i,j)`$ entry is the $`w`$-component $`y(i,j)_w`$ of $`y(i,j)`$ has a left inverse over the completion $`E_w`$. Explicitly, for each such $`y`$ there exists $`L\in\mathrm{Mat}_{n\times m}(E_w)`$ with $`LY_w(y)=I_n`$. The single witness $`w`$ ranges over all finite places of $`E`$.
   - $`F=\mathcal N_A(\Psi)f`$. The operator $`\mathcal N_A(\Psi)`$ given by the [naming map](grh_name.md) is the continuous complex-linear endomorphism obtained by applying the [Heisenberg combination map](grh_heisenberg_comb.md) $`C^{\mathrm H}_{V,A}`$ to $`G_A(\Psi)`$. Here $`G_A`$ is the fixed linear generalized inverse chosen in the naming map for the [Schrödinger combination map](grh_schrodinger_comb.md) $`C^{\mathrm{Sch}}_A`$. The map $`C^{\mathrm{Sch}}_A`$ takes finitely supported complex coefficient families on $`X`$ to functions on $`X`$, and the choice satisfies $`C^{\mathrm{Sch}}_A(G_A(C^{\mathrm{Sch}}_A(c)))=C^{\mathrm{Sch}}_A(c)`$ for every such family $`c`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/RallisInner/SharpData.lean#L81-L82)

```lean
/-- F is clean: S is definite, or F is named by a Schwartz–Bruhat function Ψ on places A
disjoint from Ā, supported on matrices that are injective at one place w. -/
def IsClean F := (∀ i j, s i = s j) ∨ ∃ A Ψ w f, Set.IsConjDisjoint A ∧ IsSchwartzBruhat A Ψ ∧
    (∀ y, Ψ y ≠ 0 → HasLeftInv ((vecToMat y).map (_root_.evalAt w))) ∧ F = (S.hom T).name A Ψ f
```
