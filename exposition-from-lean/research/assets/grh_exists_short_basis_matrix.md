---
type: lemma
title: "A uniform height bound for short basis matrices"
status: draft
source:
  kind: note
depends_on: [grh_exists_short_basis, grh_first_minimum_pos]
uses_definitions: [grh_space_move, grh_space_height, grh_space_2, grh_base_lattice, grh_arch_coords, grh_first_minimum, grh_short_basis_const, grh_lattice_ball]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.exists_short_basis_matrix"
  module: "Lib.Adelic.Transference.MassBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Transference/MassBasic.lean"
  lines: "126-127"
  statement_hash: "1c4199dd77f5"
  proof_hash: "5edcddd8a5f3"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, let $`I`$ be a finite index set, and let $`s\colon I\to\mathbb Z^\times`$ be a sign function. Let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md), where $`J`$ is an $`I\times I`$ matrix over $`E`$ and $`x\in\mathrm{GL}_I(\mathbb A_E)`$. Assume that $`x^*J_{\mathbb A_E}x`$ equals the standard form, which is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Here $`J_{\mathbb A_E}`$ is obtained by applying the diagonal adelic embedding to each entry of $`J`$.

Let $`G(E,s)`$ be the product of the complex unitary groups of $`\mathrm{diag}(s)`$ over the infinite places and the unitary group of the identity matrix over the finite adeles. For $`g\in G(E,s)`$ write $`V\cdot g=(J,xg)`$ for the [translate](../definitions/grh_space_move.md) of $`V`$ by $`g`$, viewing $`g`$ as an adelic matrix. For a space $`W=(J,z)`$, let $`L_W\subseteq E^I`$ be its [base lattice](../definitions/grh_base_lattice.md), consisting of the vectors $`y`$ for which $`z^{-1}y`$ is integral at every finite place, and let $`\ell_W(y)=\lVert(z^{-1}y)_\infty\rVert`$ be the Euclidean norm of the [archimedean coordinates](../definitions/grh_arch_coords.md) of $`z^{-1}y`$. Define the [capped first minimum](../definitions/grh_first_minimum.md) and the [height](../definitions/grh_space_height.md) by
```math
\lambda_W=\inf\bigl(\{1\}\cup\{\ell_W(y):y\in L_W,\ y\ne0\}\bigr),
\qquad \mathrm{ht}_V(g)=\lambda_{V\cdot g}^{-1},
```
with the real reciprocal of zero defined to be zero.

There exists $`c\in\mathbb N`$ such that for every $`g\in G(E,s)`$ there exists $`Y\in\mathrm{GL}_I(E)`$ whose $`j`$-th column $`Y_j`$ satisfies
```math
Y_j\in L_{V\cdot g}\quad\text{and}\quad \ell_{V\cdot g}(Y_j)\le c\,\mathrm{ht}_V(g)
\qquad\text{for every }j\in I.
```

## Proof

Let $`\mathfrak D`$ be the different ideal of $`\mathcal O_E`$ over $`\mathbb Z`$, and set $`N=\mathrm N(\mathfrak D)=\#(\mathcal O_E/\mathfrak D)\in\mathbb N`$. Since the different has nonzero norm, $`N\ne0`$. The image of $`N`$ in $`\mathcal O_E`$ belongs to $`\mathfrak D`$. Indeed, the additive quotient $`\mathcal O_E/\mathfrak D`$ has order $`N`$, so multiplication by $`N`$ kills the class of $`1`$.

Write $`f=\#\mathrm{Inf}(E)`$ for the number of infinite places of $`E`$ and choose $`c=6N(f|I|)^2`$, the [short-basis constant](../definitions/grh_short_basis_const.md), a natural number. This choice is independent of $`g`$. Fix any $`g\in G(E,s)`$. Since $`g`$ preserves the standard form, $`(xg)^*J_{\mathbb A_E}(xg)=g^*(x^*J_{\mathbb A_E}x)g`$ is again the standard form. Thus $`V\cdot g`$ is a space with the same sign function, as in the definition of the translate.

Since $`V\cdot g`$ is a Hermitian space with a chosen adelic point for $`(E,I,s)`$, [positivity of the first minimum capped at one](grh_first_minimum_pos.md) gives $`\lambda_{V\cdot g}>0`$. Apply the [existence of a short basis](grh_exists_short_basis.md) to $`V\cdot g`$ with the nonzero natural number $`N`$ and its membership in $`\mathfrak D`$. It gives an invertible matrix $`Y`$ over $`E`$ such that each column belongs to the [lattice ball](../definitions/grh_lattice_ball.md) $`L_{V\cdot g}(r)`$ of radius $`r=c/\lambda_{V\cdot g}`$, with $`c`$ viewed as a real number. Since $`\lambda_{V\cdot g}>0`$, this quotient equals $`c\,\lambda_{V\cdot g}^{-1}=c\,\mathrm{ht}_V(g)`$. By the definition of the lattice ball, membership gives exactly the required lattice condition and norm bound for each column. Since $`g`$ was arbitrary, the chosen $`c`$ works for every $`g`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Transference/MassBasic.lean#L126-L127)

```lean
lemma Space.exists_short_basis_matrix : ∃ c : ℕ, ∀ g, ∃ Y : GL n E, ∀ j, Y.1.col j ∈
  (V.move g).latticeBall (c * V.height g) := ⟨_, fun _ ↦ exists_short_basis _ (Ideal.absNorm_mem _)⟩
```
