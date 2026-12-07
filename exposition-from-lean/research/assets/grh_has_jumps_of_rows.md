---
type: lemma
title: "Hodge–Tate jumps from the rows of an invertible matrix"
status: draft
source:
  kind: note
depends_on: [lib_infinite_galois_theory, grh_mem_span_same_weight]
uses_definitions: [grh_the_prime, grh_over_gp, grh_crystalline_chi, grh_hodge_tate_maps, grh_has_jumps, grh_jump]
tags: [lean, lean-source-deps, grh-lean, native, kb-fill]
formal:
  system: lean4
  decl: "hasJumps_of_rows"
  module: "Lib.PadicHodge.Crystalline.HodgeTateFrame"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/HodgeTateFrame.lean"
  lines: "136-143"
  statement_hash: "b281fcf27c77"
  proof_hash: "9a338e691f96"
---

## Statement

Let $`p`$ be a [prime](../definitions/grh_the_prime.md), let $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$, and let $`\mathbb C_p`$ be the completion of $`\overline{\mathbb Q}_p`$. Let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p`$ with [open image](../definitions/grh_over_gp.md). Write $`\chi\colon\Gamma\to\mathbb Z_p^\times`$ for the [cyclotomic character pulled back along](../definitions/grh_crystalline_chi.md) $`j`$. A property holds for $`g`$ near $`1`$ if it holds whenever $`j(g)`$ belongs to some neighborhood of $`1`$ in $`G_p`$.

Let $`R`$ be a commutative $`\mathbb Z_p`$-algebra algebraic over $`\mathbb Z_p`$, meaning that each element of $`R`$ is annihilated by a nonzero polynomial over $`\mathbb Z_p`$. Let $`T`$ be an $`R`$-module, let $`\rho`$ be an $`R`$-linear representation of $`\Gamma`$ on $`T`$, and let $`e=(e_l)_{l\in I}`$ be an $`R`$-basis of $`T`$ indexed by a finite set $`I`$. Let $`\gamma\colon R\to\mathbb C_p`$ be a $`\mathbb Z_p`$-algebra homomorphism. Write $`V_\gamma`$ for the $`\mathbb C_p`$-vector space of additive maps $`f\colon T\to\mathbb C_p`$ satisfying $`f(rx)=\gamma(r)f(x)`$. For each $`u\in\mathbb Z`$, let $`H_u`$ be the [space of Hodge–Tate maps of weight](../definitions/grh_hodge_tate_maps.md) $`u`$, the $`\overline{\mathbb Q}_p`$-subspace of $`V_\gamma`$ consisting of the $`f`$ for which, for every $`x\in T`$, one has
```math
f(\rho(g)x)=\chi(g)^{-u}\,j(g)\bigl(f(x)\bigr)
```
for $`g`$ near $`1`$, with the neighborhood allowed to depend on $`x`$. Here $`j(g)`$ acts on $`\mathbb C_p`$ through the Galois action, and the power of $`\chi(g)`$ is viewed as a scalar in $`\mathbb C_p`$.

Let $`Q\in\mathrm{GL}_I(\mathbb C_p)`$ and $`k\colon I\to\mathbb Z`$. Write $`A(g)=[\rho(g)]_e`$, so its $`l`$-th column gives the coordinates of $`\rho(g)e_l`$, and apply $`\gamma`$ entrywise to $`A(g)`$. Suppose that for $`g`$ near $`1`$, the following equality holds for every $`i,l\in I`$, with a single neighborhood for all pairs.
```math
\bigl(Q\,\gamma(A(g))\bigr)_{il}=\chi(g)^{-k(i)}\,j(g)(Q_{il}).
```
Then the [multiset of Hodge–Tate jumps](../definitions/grh_has_jumps.md) of $`\rho`$ at $`\gamma`$ is $`[k(i)]_{i\in I}`$. Explicitly, for every $`u\in\mathbb Z`$, its [jump multiplicity](../definitions/grh_jump.md) is given by
```math
\mathrm{finrank}_{\overline{\mathbb Q}_p} H_u=\#\{i\in I:k(i)=u\},
```
where $`\mathrm{finrank}`$ is the dimension in the finite-dimensional case and is zero in the infinite-dimensional case. Moreover, there exists a $`\mathbb C_p`$-basis $`(b_i)_{i\in I}`$ of $`V_\gamma`$ such that $`b_i\in H_{k(i)}`$ for every $`i\in I`$ and $`b_i(e_l)=Q_{il}`$ for every $`i,l\in I`$.

## Proof

Evaluation on $`e`$ gives the $`\mathbb C_p`$-linear isomorphism $`E\colon V_\gamma\to\mathbb C_p^I`$. Indeed, a row vector $`v`$ determines the unique semilinear map given by $`\sum_l a_l e_l\mapsto\sum_l\gamma(a_l)v_l`$. Right multiplication by $`Q`$ on row vectors is invertible, with inverse given by right multiplication by $`Q^{-1}`$. It sends the $`i`$-th standard row to the $`i`$-th row of $`Q`$. Taking the inverse image of these rows under $`E`$ therefore gives a basis $`(b_i)_{i\in I}`$ of $`V_\gamma`$ with $`b_i(e_l)=Q_{il}`$.

For $`i,l\in I`$, semilinearity and the column convention for $`A(g)`$ give
```math
b_i(\rho(g)e_l)=\sum_{m\in I}\gamma(A(g)_{ml})Q_{im}=\bigl(Q\,\gamma(A(g))\bigr)_{il}.
```
The second equality uses commutativity of $`\mathbb C_p`$. For fixed $`i,l`$, specialize the eventual matrix identity to $`(i,l)`$ and use $`b_i(e_l)=Q_{il}`$ to obtain, for $`g`$ near $`1`$,
```math
b_i(\rho(g)e_l)=\chi(g)^{-k(i)}\,j(g)\bigl(b_i(e_l)\bigr).
```
For $`x=\sum_l a_l e_l`$, choose for each $`l`$ a nonzero polynomial $`P_l\in\mathbb Z_p[X]`$ annihilating $`a_l`$, using the algebraicity of $`R`$. Applying $`\gamma`$ gives $`P_l(\gamma(a_l))=0`$. Since $`\mathbb Z_p`$ embeds in $`\mathbb Q_p`$, $`P_l`$ remains nonzero over $`\mathbb Q_p`$, so $`\gamma(a_l)`$ belongs to $`\overline{\mathbb Q}_p\subset\mathbb C_p`$. The finitely many $`\gamma(a_l)`$ generate a finite extension $`L/\mathbb Q_p`$. Intersect the row neighborhood with $`\mathrm{Gal}(\overline{\mathbb Q}_p/L)`$, which is open by the [Krull topology on the Galois group](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md). Whenever $`j(g)`$ lies in this intersection, it fixes every $`\gamma(a_l)`$. On this intersection, $`R`$-linearity of $`\rho(g)`$ and semilinearity of $`b_i`$ give
```math
\begin{aligned}
b_i(\rho(g)x)
&=\sum_{l\in I}\gamma(a_l)b_i(\rho(g)e_l)\\
&=\chi(g)^{-k(i)}\sum_{l\in I}\gamma(a_l)\,j(g)\bigl(b_i(e_l)\bigr)\\
&=\chi(g)^{-k(i)}\,j(g)\left(\sum_{l\in I}\gamma(a_l)b_i(e_l)\right)\\
&=\chi(g)^{-k(i)}\,j(g)\bigl(b_i(x)\bigr).
\end{aligned}
```
This is the membership condition for $`b_i\in H_{k(i)}`$, with the neighborhood permitted to depend on $`x`$.

Fix $`u\in\mathbb Z`$ and $`f\in H_u`$. The finite basis $`e`$ makes $`T`$ finitely generated over $`R`$, each $`b_i`$ has weight $`k(i)`$, and $`f`$ lies in the $`\mathbb C_p`$-span of the $`b_i`$ because they form a basis of $`V_\gamma`$. The [same-weight span lemma](grh_mem_span_same_weight.md) therefore puts $`f`$ in the $`\overline{\mathbb Q}_p`$-span of the rows $`b_i`$ with $`k(i)=u`$. These rows belong to $`H_u`$ and are linearly independent over $`\overline{\mathbb Q}_p`$ by their independence over $`\mathbb C_p`$. They thus form a basis of $`H_u`$, whose dimension is the number of occurrences of $`u`$ in $`[k(i)]_{i\in I}`$. This proves the asserted jump multiplicities, and the full row basis already has the required memberships and evaluations.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/HodgeTateFrame.lean#L136-L143)

```lean
/-- For j of open image, R algebraic over Z_p, T with finite basis e: if Q is invertible over
C_p and Q·γ(ρ(g)) = diag(χ(g)^(−k_i))·gQ near 1, the k_i are the jumps at γ and the rows of
Q give a basis of γ-semilinear forms, the i-th in `hodgeTateMaps` for k_i. -/
lemma hasJumps_of_rows {γ} (Q : GL ι _) k (h : ∀ᶠ g in nearOne Γ, ∀ i l,
    (Q.1 * ((ρ g).toMatrix e e).map γ) i l = (χ g ^ (-k i)).1 • toGp g • Q i l) : HasJumps ρ γ
  (univ.1.map k) ∧ ∃ b : Basis ι ℂ_[p] _, (∀ i, b i ∈ hodgeTateMaps ρ γ (k i)) ∧ ∀ i l, b i (e l) =
  Q i l := have he i l : Basis.ofEquivFun (evalOnBasis e ≪≫ₗ toLinearEquivRight'OfInv Q.3 Q.4) i _ =
    _ := congr($((evalOnBasis e).4 _) l).trans (by simp)
  (fun H ↦ ⟨hasJumps_of_basis (F := .of_basis e) H, _, H, he⟩) fun i ↦
    mem_hodgeTateMaps_of_span e.span_eq
  fun l ↦ h.mono fun g ↦ toLin_toMatrix e e (ρ g) ▸ by simp_all [↓toLin_self, mul_apply, mul_comm]
```
