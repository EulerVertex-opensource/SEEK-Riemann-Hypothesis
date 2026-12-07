---
type: lemma
title: "Uniform denominator clearing and archimedean length control for moved adelic lattices"
status: draft
source:
  kind: note
depends_on: [grh_mem_and_norm_le_of_vec_at_point, grh_move_vec_at_point, grh_rat_embed_mul_vec_vec_at_point]
uses_definitions: [grh_rat_embed, grh_space_move, grh_g_mat, grh_cm_type_2, grh_space_2, grh_base_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.exists_smul_mulVec_mem_latticeBall"
  module: "Lib.Adelic.Reduction.FirstMinimum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/FirstMinimum.lean"
  lines: "54-62"
  statement_hash: "da3a9d39f267"
  proof_hash: "2b6f4a92cf31"
---

## Statement

Let $`E`$ be a CM number field equipped with a [CM type structure](../definitions/grh_cm_type_2.md): for each infinite place $`w`$, a chosen complex embedding $`\Phi_w`$ inducing $`w`$. Let $`I`$ be a finite index set and let $`s\colon I\to\mathbb Z^\times`$. Write $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$, and write $`\iota`$ for the diagonal embedding of $`E`$ into $`\mathbb A_E`$ given by the $`\Phi_w`$ at infinity. For a matrix $`H`$ over a ring with involution, write $`U(H)=\{a\in\mathrm{GL}_I:a^*Ha=H\}`$ over that ring, where $`*`$ is conjugate transpose. Set $`G_f=U(1)`$ over $`\mathbb A_{E,f}`$ and $`G=(\prod_{w\mid\infty}U(\mathrm{diag}(s)))\times G_f`$, with the infinite factors taken over $`\mathbb C`$. Regard elements of $`G`$ as adelic matrices via their components.

Fix a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) $`V=(J,a)`$ with $`J\in M_I(E)`$ and $`a\in\mathrm{GL}_I(\mathbb A_E)`$ such that $`a^*\iota(J)a`$ has component $`\mathrm{diag}(s)`$ at every infinite place and the identity matrix at the finite adeles. For $`g\in G`$ and $`y\in E^I`$, set $`v_g(y)=(ag)^{-1}\iota(y)`$. Let $`L_g`$ be the [base lattice](../definitions/grh_base_lattice.md) $`L_{V\cdot g}`$ of the [translate](../definitions/grh_space_move.md) $`V\cdot g=(J,ag)`$, that is, the set of $`y\in E^I`$ for which the finite part of $`v_g(y)`$ is integral in every coordinate at every finite place. Write $`\|y\|_g`$ for the Euclidean norm of the tuple $`(v_g(y)_w)_{w\mid\infty}`$, with one complex coordinate for each pair $`(w,i)`$.

Let $`\Omega\subseteq G_f`$ be compact. There exists $`c\in\mathbb N`$ with $`c\ne0`$ such that for every $`\gamma\in U(J)`$ over $`E`$, every $`g,g'\in G`$, and every $`R\in\mathbb R`$, the following holds. Set $`b=g^{-1}a^{-1}\iota(\gamma)ag'`$. If $`b_f\in\Omega`$ and $`\|b_w\|_{2\to2}\le R`$ at every infinite place $`w`$, then for every $`y\in L_{g'}`$ one has

```math
c\gamma y\in L_g,\qquad \|c\gamma y\|_g\le cR\|y\|_{g'}.
```

Here $`\|b_w\|_{2\to2}`$ is the operator norm for the complex Euclidean norm. The scalar $`c`$ is taken in $`E`$ in the vector $`c\gamma y`$ and in $`\mathbb R`$ in the bound.

## Proof

Let $`K`$ be the image of $`\Omega`$ under the continuous map taking an element of $`G_f`$ to its matrix, so $`K`$ is compact. For each positive integer $`d`$, the set $`U_d`$ of matrices $`B`$ for which $`dB`$ is entrywise integral is open: multiplication by $`d`$ is continuous and the finitely many entries must lie in the open subring $`\widehat{\mathcal O}_E`$. For a finite adele $`x`$, the restricted product condition makes the set $`S`$ of places where $`x_w`$ is nonintegral finite. For each $`w\in S`$, the rational prime $`p_w`$ below $`w`$ lies in the maximal ideal at $`w`$, so its additive valuation is positive. Choose $`n_w\in\mathbb N`$ with $`n_w\mathrm{ord}_w(p_w)+\mathrm{ord}_w(x_w)\ge 0`$. Then $`p_w^{n_w}x_w`$ is integral at $`w`$. Every factor in $`d_x=\prod_{w\in S}p_w^{n_w}`$ is integral at every finite place, so $`d_x x`$ is integral at all finite places, with $`d_x=1`$ when $`S`$ is empty. For each matrix $`B\in K`$, the product $`d=\prod_{i,j}d_{B_{ij}}`$ is a positive integer multiple of each entry's denominator. Thus $`B\in U_d`$, proving that the sets $`U_d`$ cover $`K`$. Choose a finite subcover and let $`c`$ be the product of its denominators, taking $`c=1`$ for the empty subcover. For every $`B\in K`$, some selected $`d`$ satisfies $`B\in U_d`$. Since $`d`$ divides $`c`$, the matrix $`cB=(c/d)(dB)`$ is entrywise integral. For $`y\in L_{g'}`$, the [change of point formula](grh_move_vec_at_point.md) for $`g`$ and $`g'`$ and [equivariance under the rational unitary action](grh_rat_embed_mul_vec_vec_at_point.md) for $`\gamma\in U(J)(E)`$ give $`v_g(c\gamma y)=c\,b\,v_{g'}(y)`$. Apply the [lattice membership and norm bound from adelic coordinates](grh_mem_and_norm_le_of_vec_at_point.md) to this identity. Its finite hypotheses hold because $`b_f\in\Omega`$ gives entrywise integrality of $`cb_f`$ and $`y\in L_{g'}`$. The assumed bounds $`\|b_w\|_{2\to2}\le R`$ supply its archimedean hypothesis, giving $`c\gamma y\in L_g`$ and $`\|c\gamma y\|_g\le cR\|y\|_{g'}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/FirstMinimum.lean#L54-L62)

```lean
/-- For compact Ω ⊆ G_f there is an integer c ≥ 1 such that, with L_g and ‖·‖_g the lattice and
norm of V moved by g, if g⁻¹γg' (γ rational) has finite
part in Ω and operator norm ≤ R at infinity, then y ∈ L_{g'} implies cγy ∈ L_g and ‖cγy‖_g ≤
cR‖y‖_{g'}. -/
lemma exists_smul_mulVec_mem_latticeBall {Ω} (hΩ : IsCompact Ω) : ∃ c ≠ (0 : ℕ), ∀ {γ g g' R},
  let x := g⁻¹ * V.ratEmbed γ * g'; x.2 ∈ Ω → (∀ w, ‖(x.1 w).1.1‖ ≤ R) →
    ∀ y ∈ (V.move g').baseLattice,
  (c : E) • γ *ᵥ y ∈ (V.move g).latticeBall (c * R * ‖(V.move g').archCoords y‖) := by
  peel exists_natCast_smul_mem_of_isCompact E (hΩ.image_auto (·.1.1))
    (isOpen_Ô.matrix.mem_nhds (Ô E).matrix.zero_mem)
  use fun h r _ k ↦ (mem_and_norm_le_of_vecAtPoint _ _ _ (G.mat (_ * _)) _ r
    (by simp [move_vecAtPoint, ← ratEmbed_mulVec_vecAtPoint, ← G.mat_mul])).imp_left
    (· (this _ ⟨_, h, rfl⟩) k)
```
