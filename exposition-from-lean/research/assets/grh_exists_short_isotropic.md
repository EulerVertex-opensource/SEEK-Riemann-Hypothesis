---
type: lemma
title: "A short nonzero isotropic vector at height greater than two"
status: draft
source:
  kind: note
depends_on: [grh_le_first_minimum_iff, grh_form_eq_zero_of_norm_mul_lt_one, grh_first_minimum_pos]
uses_definitions: [grh_space_height, grh_space_move, grh_base_lattice, grh_first_minimum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.exists_short_isotropic"
  module: "Lib.Weil.DualPair.KernelDecay"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/KernelDecay.lean"
  lines: "41-47"
  statement_hash: "2816aa3fdb7f"
  proof_hash: "c29babfd5854"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times`$, and let $`S=(J,P)`$ consist of a matrix $`J\in\mathrm{Mat}_{n\times n}(E)`$ and a point $`P\in\mathrm{GL}_n(\mathbb A_E)`$ such that $`P^*JP`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite adeles. Here $`J`$ is embedded entrywise in the adeles in this Gram identity, and $`*`$ denotes conjugate transpose.

Let $`g\in G(E,s)`$, the product of one copy of $`U(\mathrm{diag}(s))`$ at each infinite place and the unitary group of the identity form over the finite adeles. Put $`V=S\cdot g=(J,Pg)`$, the [translate](../definitions/grh_space_move.md) of $`S`$ by $`g`$. Write $`L_{S\cdot g}`$ for the [base lattice](../definitions/grh_base_lattice.md) of $`S\cdot g`$, the vectors $`y\in E^n`$ whose coordinates in $`(Pg)^{-1}y`$ are integral at every finite place, and write $`\ell_g(y)`$ for the Euclidean norm of all the archimedean coordinates of $`(Pg)^{-1}y`$. In these expressions $`y`$ is embedded coordinatewise in the adeles. Define the [first minimum capped at one](../definitions/grh_first_minimum.md) and the [height](../definitions/grh_space_height.md) by
```math
\lambda_{S\cdot g}=\inf\bigl(\{1\}\cup\{\ell_g(y):y\in L_{S\cdot g},\ y\ne 0\}\bigr),\qquad \mathrm{ht}_S(g)=\lambda_{S\cdot g}^{-1}.
```
If $`2<\mathrm{ht}_S(g)`$, there exists a nonzero matrix $`X\in\mathrm{Mat}_{n\times\{\star\}}(E)`$ with $`X^*JX=0`$ such that for every $`j\in\{\star\}`$, its column $`X_{\cdot j}`$ belongs to $`L_{S\cdot g}`$ and satisfies $`\ell_g(X_{\cdot j})\le 2/\mathrm{ht}_S(g)`$.

## Proof

By [positivity of the first minimum capped at one](grh_first_minimum_pos.md) applied to $`V`$, we have $`\lambda_{S\cdot g}>0`$. Set $`r=2/\mathrm{ht}_S(g)=2\lambda_{S\cdot g}`$. The height hypothesis gives $`r<1`$, and positivity of $`\lambda_{S\cdot g}`$ gives $`\lambda_{S\cdot g}< r`$.

By the [lower bounds for the first minimum capped at one](grh_le_first_minimum_iff.md) for $`V`$, the inequality $`r\le\lambda_{S\cdot g}`$ is equivalent to the conjunction of $`r\le1`$ and the assertion that $`r\le\ell_g(y)`$ for every nonzero $`y\in L_{S\cdot g}`$. Since $`r\le1`$ holds and $`r\le\lambda_{S\cdot g}`$ fails, there is a nonzero $`y\in L_{S\cdot g}`$ with $`\ell_g(y)< r`$. In particular, $`\ell_g(y)\le r`$. Also, $`0\le\ell_g(y)<1`$, so $`\ell_g(y)^2<1`$.

Apply the [vanishing of the Hermitian pairing for lattice vectors with length product below one](grh_form_eq_zero_of_norm_mul_lt_one.md) in $`V`$ with both lattice vectors equal to $`y`$. The product of their archimedean norms is $`\ell_g(y)^2<1`$, so the lemma gives $`\sum_{i\in n}\overline{y_i}(Jy)_i=0`$, where the bar denotes CM conjugation. The form matrix here is $`J`$ because the translate $`S\cdot g`$ has the same Gram matrix as $`S`$.

Take $`X`$ to be the one-column matrix with column $`y`$. It is nonzero because $`y\ne0`$. The only entry of $`X^*JX`$ is $`\sum_{i\in n}\overline{y_i}(Jy)_i`$, which vanishes. Its only column lies in $`L_{S\cdot g}`$ and has length at most $`r`$, giving the required lattice-ball membership for every column index.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/KernelDecay.lean#L41-L47)

```lean
/-- If ht(g) > 2, the lattice L_g of S contains a nonzero isotropic vector x (x*Jx = 0) whose
real coordinates at g have Euclidean norm at most 2/ht(g). -/
lemma Space.exists_short_isotropic (h : 2 < S.height g) : ∃ x ≠ 0, xᴴ * S.J * x = 0 ∧ ∀ j : Unit,
  x.col j ∈ (S.move g).latticeBall (2 / S.height g) := by
  have := (S.move g).firstMinimum_pos; simp [height, field] at *
  obtain ⟨x, hx, _,
    e⟩ := by simpa [h.le] using le_firstMinimum_iff.2.mt (lt_two_mul_self this).not_ge
  use replicateCol _ x, by simpa, funext₂ fun _ _ ↦ (form_eq_zero_of_norm_mul_lt_one hx hx (by
    simp [← sq, e.trans h]) :), by bound
```
