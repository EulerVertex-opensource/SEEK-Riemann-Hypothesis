---
type: lemma
title: "Moving a descent past the lifts along a grid path"
status: draft
source:
  kind: note
depends_on: [grh_exists_square_law_grid, grh_grid_path_map_congr, grh_costs_squares_mul, grh_gap_exists_square_move]
uses_definitions: [grh_data_2, grh_costs_squares, grh_row_edge, grh_is_tidy, grh_grid_path, grh_vertical_edge, grh_edge_tuple, grh_grid_path_map, grh_descent_move, grh_leg_edges, grh_leg_descents, grh_is_admissible_family, grh_parameters_2, grh_m_fold_twist, grh_grid_modulus, grh_edge_char_prod, grh_is_short_sum, grh_grid_form, grh_grid_kernel, grh_prime_padic_iso, grh_is_fit_family, grh_height_le, grh_data_t, grh_data_x_2, grh_lift_move, grh_is_mu_edge, grh_edge_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.descent_past_gridPathMap"
  module: "New.Exchange.RowLadder"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/RowLadder.lean"
  lines: "40-62"
  statement_hash: "8f71ed957f72"
  proof_hash: "f50e00bf81f3"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$, with CM field $`E`$. Write $`m`$ for the number of theta lifts of $`D`$. Let $`a,b\in\mathbb N`$ with $`b< m`$, fix a Boolean grid label $`z`$, and suppose $`a\le b`$. A node is a triple $`(z',i,j)`$ with $`z'`$ Boolean and $`i,j\in\mathbb N`$. In grid $`z`$, let $`h_{i,j}`$ be the ordered edge $`(z,i,j)\to(z,i+1,j)`$ and let $`d_{i,j}`$ be the ordered edge $`(z,i,j)\to(z,i,j+1)`$. Define the path edge set by

```math
\mathcal P_{i,j}=\{h_{k,j}:0\le k< i\}\cup\{d_{0,k}:j\le k< m\}.
```

For an $`m`$-fold [twist](../definitions/grh_m_fold_twist.md) $`\vartheta\in\mathrm{Twist}^{(m)}`$, an edge tuple $`S`$ assigns to every ordered pair of nodes a matrix over $`\mathcal O_{E}/\mathfrak m_\vartheta`$, with $`\mathfrak m_\vartheta`$ the [grid modulus](../definitions/grh_grid_modulus.md), with rows indexed by the target and columns by the source. A grid datum at $`\vartheta`$ is a complex-linear functional on the space of all complex-valued functions of such tuples. A datum is [tidy of order](../definitions/grh_is_tidy.md) $`n`$ for an edge set $`W`$ if it is equivariant under admissible node families with multiplier the [edge character product](../definitions/grh_edge_char_prod.md) $`\chi_W`$, and it is a [short sum](../definitions/grh_is_short_sum.md) of order $`n`$ on $`W`$.

Write $`\mathcal F_{i,j}=\mathcal F_z(i,j)`$ for the complex vector space of [forms at the grid node](../definitions/grh_grid_form.md), of kernel type $`e^-_z(i,j)`$ (the [archimedean kernel](../definitions/grh_grid_kernel.md)) on the grid space at offset zero. Let $`G_{i,j}(S)=\Theta^{S}_{z,i,j}`$ be the [grid path map](../definitions/grh_grid_path_map.md) from $`\mathcal F_{0,m}`$ to $`\mathcal F_{i,j}`$, descending first to $`(z,0,j)`$ and then lifting $`i`$ times using the matrices in $`S`$. Let $`\delta_{i,j}(S)=\theta^*_{z,i,j}(S(d_{i,j}))\colon\mathcal F_{i,j+1}\to\mathcal F_{i,j}`$ be the [theta descent along the grid edge](../definitions/grh_descent_move.md) with the matrix $`S(d_{i,j})`$.

There exist $`\kappa\in\mathbb C`$ and $`c\colon\mathrm{Twist}^{(m)}\to\mathbb C^\times`$ such that the underlying complex-valued function [costs](../definitions/grh_costs_squares.md) $`a`$ squares. Explicitly, for every family $`\mathfrak t\colon\mathcal I\to\mathrm{Twist}^{(m)}`$ on the [set](../definitions/grh_prime_padic_iso.md) $`\mathcal I`$ of primes with $`p`$-adic isomorphisms that is a [fit family](../definitions/grh_is_fit_family.md), the family

```math
\iota\longmapsto \left(\left|\frac{c(\mathfrak t(\iota))}{c(1)}\right|^2\right)^{-1}
```

[has height at most](../definitions/grh_height_le.md) $`2atx^{999}`$, where $`t`$ is the [auxiliary rank parameter](../definitions/grh_data_t.md), $`x`$ is the [scale](../definitions/grh_data_x_2.md) of $`D`$, and $`1`$ is the trivial twist. For these same $`\kappa,c`$, take any $`\vartheta\in\mathrm{Twist}^{(m)}`$, $`n\in\mathbb N`$, finite set $`w`$ of ordered pairs of nodes, and grid datum $`\Lambda`$ at $`\vartheta`$. Suppose each edge in $`w`$ either has both endpoints outside grid $`z`$ or equals $`h_{i,b}`$ for some $`i\ge a`$. If $`\Lambda`$ is tidy of order $`n`$ for $`w\cup\mathcal P_{a,b}`$, there exists a grid datum $`\Phi`$ at $`\vartheta`$ tidy of order $`n+2a`$ for $`(\{d_{a,b}\}\cup\mathcal P_{a,b+1})\cup w`$ such that the following identity holds for every $`F\in\mathcal F_{0,m}`$ and every assignment $`S\mapsto\ell_S`$ of complex-linear functionals on $`\mathcal F_{a,b}`$ that depends only on $`w`$. Here dependence only on $`w`$ means $`\ell_S=\ell_{S'}`$ whenever $`S`$ and $`S'`$ agree on every edge of $`w`$.

```math
\Lambda\bigl(S\mapsto\ell_S(G_{a,b}(S)F)\bigr)
=\frac{\kappa}{c(\vartheta)}\,\Phi\bigl(S\mapsto\ell_S(\delta_{a,b}(S)G_{a,b+1}(S)F)\bigr).
```

## Proof

Induct on $`a`$, retaining the assertion for every $`b< m`$ with $`a\le b`$ and either grid label. For $`a=0`$, take $`\kappa=1`$, $`c\equiv1`$, and $`\Phi=\Lambda`$. The constant function $`1`$ costs zero squares. Since $`b< m`$, the natural indices in $`[b,m)`$ are $`b`$ together with those in $`[b+1,m)`$. Thus $`\mathcal P_{0,b}=\{d_{0,b}\}\cup\mathcal P_{0,b+1}`$, so the required tidiness is the given tidiness. The defining equation of the [composite of leg descents](../definitions/grh_leg_descents.md) at $`b< m`$ gives $`G_{0,b}(S)=\delta_{0,b}(S)G_{0,b+1}(S)`$. At the endpoint $`b+1=m`$, the map $`G_{0,m}(S)`$ is the identity. This proves the formula in the base case.

For the induction step write $`a=i+1`$. The induction hypothesis at $`(i,b)`$ gives $`\kappa_0,c_0`$ with cost $`i`$. Since $`i< b< m`$, the [square law for the two theta paths around a grid square](grh_exists_square_law_grid.md) applies at $`(z,i,b)`$. It gives a scalar $`\kappa_1`$, an index bijection, and a unit-valued function $`c_1`$ costing one square. Its square law has scalar $`\kappa_1/c_1(\vartheta)`$ for every twist and every parameter pair consisting of a form in $`\mathcal F_{i,b+1}`$ and a complex-linear functional on $`\mathcal F_{i+1,b}`$. Take $`\kappa=\kappa_0\kappa_1`$ and $`c=c_0c_1`$ pointwise. The function $`c`$ is unit-valued, and since [square costs add under pointwise multiplication](grh_costs_squares_mul.md), it costs $`i+1`$ squares. These choices precede the choice of $`\vartheta,n,w,\Lambda`$.

Fix $`\vartheta,n,w,\Lambda`$ satisfying the hypotheses. Denote the square's nodes by $`p=(z,i,b)`$, $`q=(z,i+1,b)`$, $`u=(z,i,b+1)`$, and $`r=(z,i+1,b+1)`$. Write $`H_{k,j}(S)=\theta_{z,k,j}(S(h_{k,j}))`$ for the [theta lift along the grid step](../definitions/grh_lift_move.md) with matrix $`S(h_{k,j})`$. Apply the induction hypothesis with auxiliary edge set $`w\cup\{h_{i,b}\}`$. The added edge has row index $`i`$, and each edge of $`w`$ in grid $`z`$ has row index at least $`i+1`$. The identity $`\mathcal P_{i+1,b}=\mathcal P_{i,b}\cup\{h_{i,b}\}`$ supplies the input tidiness. Put $`W=w\cup\mathcal P_{i,b+1}`$. Induction gives a datum $`\Gamma`$ tidy of order $`n+2i`$ for $`\{(p,u),(p,q)\}\cup W`$. For any allowed $`F,\ell`$, the assignment $`S\mapsto\ell_S\circ H_{i,b}(S)`$ depends only on $`w\cup\{h_{i,b}\}`$ because the lift uses just the added edge matrix. The path recursion and the induction identity give

```math
\Lambda\bigl(S\mapsto\ell_S(G_{i+1,b}(S)F)\bigr)
=\frac{\kappa_0}{c_0(\vartheta)}\,\Gamma\bigl(S\mapsto\ell_S(H_{i,b}(S)\delta_{i,b}(S)G_{i,b+1}(S)F)\bigr).
```

Apply [the square move for tidy data](grh_gap_exists_square_move.md) to $`\Gamma`$ with formal nodes $`(p,v,Q,U,R,r)=(p,u,p,q,r,r)`$ and auxiliary edge set $`W`$. Its two input edges $`(p,v),(Q,U)`$ are therefore $`(p,u),(p,q)`$, and its two output edges $`(U,R),(v,r)`$ are $`(q,r),(u,r)`$. Use the empty auxiliary index set, the identity bijection at $`q`$, the canonical bijections for adjoining the empty set at $`p`$ and $`r`$, and the trivial additive character. For the parameter type of the square move use the pairs of forms and functionals in the square law around a grid square, with the index bijection and scalar provided by that theorem.

To check the admissible-family conditions, the block embedding along either canonical empty-set bijection is the identity on the corresponding general linear group. The required relation at $`R=r`$ follows. The two updates at $`p=Q`$ simply assign the prescribed invertible matrix at $`p`$. This preserves admissibility because $`p`$ is off the diagonal by $`i< b`$, and its second coordinate $`b< m`$ excludes both level-constrained nodes $`(z',0,m)`$. The formal nodes $`U=q`$ and $`v=u`$ are distinct. The nodes $`q,u,r`$ differ from $`p=Q`$ and have both natural coordinates at most $`m`$, since $`i+1\le b< m`$ and $`b+1\le m`$.

For $`z=\mathrm{true}`$, the edge $`(Q,U)=(p,q)`$ is a $`\mu`$-edge and $`(U,R)=(q,r)`$ is a vertical edge without the twist. For $`z=\mathrm{false}`$, the edge $`(p,v)=(p,u)`$ is a $`\mu`$-edge and $`(v,r)=(u,r)`$ is a row edge without the twist. This follows from the definition of $`\mu`$-edges [↗](../definitions/grh_is_mu_edge.md) and gives the required disjunction. Each edge in $`W`$ has source different from $`p`$ and target different from $`p,r`$. For edges of $`w`$ this follows from the grid exclusion or from their being row edges at height $`b`$ with source first coordinate at least $`i+1`$. In $`\mathcal P_{i,b+1}`$, a row edge lies at second coordinate $`b+1`$ and ends at first coordinate at most $`i`$. A leg edge starts at second coordinate at least $`b+1`$ and ends at second coordinate at least $`b+2`$. These bounds give the required source and target exclusions. Finally, the definition of the [edge characters](../definitions/grh_edge_char.md) $`\chi_e`$ gives equal characters on $`(q,r)`$ and $`(p,u)`$, since both are vertical with source second coordinate $`b`$. It also gives equal characters on $`(u,r)`$ and $`(p,q)`$, since both are row edges with source first coordinate $`i`$. The twist flag is constant on each of these pairs. The square-law character is the inverse of the product of the two input characters, giving the remaining character condition.

The square move now gives a single datum $`\Phi`$ tidy of order $`(n+2i)+2`$ for $`\{(q,r),(u,r)\}\cup W`$. This is the desired edge set, since $`(q,r)=d_{i+1,b}`$ and adjoining $`(u,r)=h_{i,b+1}`$ to $`\mathcal P_{i,b+1}`$ gives $`\mathcal P_{i+1,b+1}`$. For each $`F,\ell`$, use the test parameter $`(G_{i,b+1}(S)F,\ell_S)`$ in its identity. This pair depends only on $`W`$ because [agreement on the edges of a grid path gives equal path maps](grh_grid_path_map_congr.md), and by the hypothesis on $`\ell`$. The auxiliary matrix has empty row index, so the sum over it has one term with additive-character factor $`1`$.

With the chosen formal nodes, the input block matrix in the square move stacks $`S(p,u)`$ above $`S(p,q)`$. The input kernel of the square law around a grid square uses the first row block for the descent from $`u`$ to $`p`$ and the second row block for the lift from $`p`$ to $`q`$. Its value is exactly the integrand evaluated by $`\Gamma`$ in the preceding identity. The output block matrix places $`S(u,r)`$ to the left of $`S(q,r)`$. The output kernel uses the first column block for the lift from $`u`$ to $`r`$ and the second for the descent from $`r`$ to $`q`$. Its value is

```math
\ell_S\bigl(\delta_{i+1,b}(S)H_{i,b+1}(S)G_{i,b+1}(S)F\bigr)
=\ell_S\bigl(\delta_{i+1,b}(S)G_{i+1,b+1}(S)F\bigr),
```

where the equality is the row-lift recursion for the grid path map. Substituting the square-move identity into the induction identity multiplies the two factors $`\kappa_0/c_0(\vartheta)`$ and $`\kappa_1/c_1(\vartheta)`$, whose product is $`\kappa/c(\vartheta)`$. The output order is $`n+2(i+1)`$, completing the induction.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/RowLadder.lean#L40-L62)

```lean
/-- A descent moves past a lifts. For a ≤ b < m there are κ and c(ϑ) ≠ 0 costing a squares such
that, if each edge of w avoids grid z or is (i, b) → (i+1, b) with i ≥ a, every tidy Λ of
order n has a tidy Φ of order n + 2a with Λ(path to (a, b)) = (κ/c(ϑ))·Φ(path to (a, b+1),
then descent), under linear functionals reading only w. -/
lemma Data.descent_past_gridPathMap {P} {D : Data P} {a b} (h : b < D.m) z (h' : a ≤ b) : ∃ κ, ∃ c :
    _ → ℂˣ, D.CostsSquares a (c ·) ∧ ∀ ϑ n w Λ,
  (∀ e ∈ w, z ∉ [e.1.1, e.2.1] ∨ ∃ i ≥ a, e = rowEdge z i b) → IsTidy n (w ∪ D.gridPath z a b) Λ →
  ∃ Φ, IsTidy (n + 2 * a) (insert (verticalEdge z a b) (D.gridPath z a (b + 1)) ∪ w) Φ ∧ ∀ F
  (l : EdgeTuple ϑ → _ →ₗ[ℂ] ℂ), DependsOn l w → Λ (fun S ↦ l S (gridPathMap S z a b F)) =
  κ / c ϑ * Φ fun S ↦ l S (descentMove (S (verticalEdge z a b)) (gridPathMap S z a _ F)) := by
  induction' a with a i
  · use 1, 1, .one, fun _ _ w Λ _ C ↦ ⟨Λ, by
      convert! C using 1; simp [gridPath, legEdges]; grind, by simp [gridPathMap,
      legDescents.eq_1 _ z b, h]⟩
  choose κ' c' g' H' using i (by lia)
  choose κ σ c g Q using exists_squareLaw_grid z (h.trans' h') h
  use κ' * κ, c' * c, g'.mul g .refl, fun ϑ n w Λ _ C ↦ ?_
  simp [gridPath, Finset.range_add_one] at C ⊢
  obtain ⟨Φ, C, M⟩ := H' ϑ _ _ Λ (by grind) (w.insert_union .. ▸ C)
  simp [↓Finset.insert_union, gridPath] at C
  refine (C.exists_square_move _ (.refl _) (.sumEmpty ..) (.sumEmpty _ Empty) 1 (Q ϑ) (by
    simp [IsAdmissibleFamily, Units.ext_iff, ← Matrix.ext_iff]; grind)
    (by simp [-Prod.forall]; grind [legEdges])).imp
    fun Φ' ↦ .imp_right fun M' F l hl ↦ (M F (l · ∘ₗ _) (by grind [DependsOn])).trans ?_
  simpa [Fintype.card_congr Matrix.of.symm, ← mul_assoc, div_mul_div_comm] using! congr(κ' / _ *
    $(M' (fun S _ ↦ (gridPathMap S z a _ F, l S)) (by clear * - hl; grind [DependsOn,
    gridPathMap_congr, gridPath])))
```
