---
type: lemma
title: "An inverse-discriminant sum bound for subspaces of fixed codimension"
status: draft
source:
  kind: note
depends_on: [grh_one_le_first_minimum, grh_first_minimum_le, grh_siegel_lemma]
uses_definitions: [grh_cm_type_2, grh_stably_unram, lib_unitary_group_hermitian_adelic, grh_sublattice_disc, grh_std_space_2, grh_sublattice_basis, grh_gen_index_2, grh_base_lattice, grh_arch_coords, grh_num_inf_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.tsum_sublatticeDisc_inv_le"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "65-83"
  statement_hash: "b53573967ccc"
  proof_hash: "7c5e69d8e788"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Assume that $`E`$ contains a primitive root of unity of order $`5040`$, that is, $`E`$ is [stably unramified](../definitions/grh_stably_unram.md). Let $`\kappa`$ be a finite set, put $`k=|\kappa|`$, let $`f`$ be the number of infinite places of $`E`$, and write $`\mathrm{rd}_E`$ for its root discriminant. Let $`\mathbb A_{E,f}`$ be the ring of finite adeles of $`E`$ and let $`\widehat{\mathcal O}_E`$ be its subring of adeles integral at every finite place.

For every $`u\in\mathrm{GL}_\kappa(\mathbb A_{E,f})`$ satisfying $`u^*u=I`$, where $`*`$ is conjugate transpose for the involution induced by CM conjugation, and every $`s\in\mathbb N`$, the following inequality holds in $`[0,\infty]`$:

```math
\sum_{T\le_E E^\kappa}
\begin{cases}
\max\!\left((d_u(T)^{k+1})^{-1},0\right),&\dim_E T+s=k,\\
0,&\text{otherwise}
\end{cases}
\ \le\ \max\!\left((200fk\mathrm{rd}_E)^{f(k+1)s},0\right).
```

Here $`\max(a,0)`$ is viewed in $`[0,\infty]`$, and the inverse in the summand is taken in $`\mathbb R`$ with $`0^{-1}=0`$. The quantity $`d_u(T)=\mathrm{disc}(L_{u^{-1}}\cap T)`$ is the [discriminant of the adelic sublattice](../definitions/grh_sublattice_disc.md) made integral by $`u^{-1}`$. To specify it, put $`r=\dim_E T`$. Use the [chosen adelic basis matrix](../definitions/grh_sublattice_basis.md) $`M=B_{u^{-1}}(T)`$ for the left inverse identity $`u u^{-1}=I`$. It has the form $`M=\iota(Y) A`$, where $`\iota(Y)`$ is the entrywise finite adelic image of a $`\kappa\times r`$ matrix over $`E`$ whose columns form a basis of $`T`$, and $`A\in\mathrm{GL}_r(\mathbb A_{E,f})`$. The matrix $`u^{-1}M`$ has entries in $`\widehat{\mathcal O}_E`$ and a left inverse with entries in that same ring. Then $`d_u(T)=\sqrt{\mathrm{ind}_{\mathbb A_{E,f}}(\det(M^*M))}`$. On a unit, the [generalized index](../definitions/grh_gen_index_2.md) $`\mathrm{ind}_{\mathbb A_{E,f}}`$ is the reciprocal of the factor by which multiplication scales additive Haar measure on $`\mathbb A_{E,f}`$. On a nonunit it is zero. The square root is the real square root, taken to be zero on negative inputs. Empty products and zeroth powers are $`1`$.

## Proof

Let $`V`$ be the [standard definite space](../definitions/grh_std_space_2.md) moved by $`x_V=(1,u)`$ and put $`\Lambda=L_V=E^\kappa\cap u\widehat{\mathcal O}_E^\kappa`$, the [lattice](../definitions/grh_base_lattice.md) of $`V`$, using the diagonal embedding at the finite adeles. Write $`\ell(x)=\|(x_V^{-1}x)_\infty\|`$ for the Euclidean norm of the [archimedean coordinates](../definitions/grh_arch_coords.md). The target of the additive map $`x\mapsto(x_V^{-1}x)_\infty`$ is a complex Euclidean space with $`fk`$ coordinates, hence a real normed space of dimension $`2fk`$. All the signs of $`V`$ are $`+1`$. Thus the [lower bound for the first minimum when all signs agree](grh_one_le_first_minimum.md) and the fact that [the capped first minimum is at most the length of every nonzero lattice vector](grh_first_minimum_le.md) give $`\ell(x)\ge 1`$ for every $`x\in\Lambda\setminus\{0\}`$. If $`x`$ and $`y`$ are distinct elements of this set, then $`x-y`$ is a nonzero lattice vector. Additivity gives $`\|(x_V^{-1}x)_\infty-(x_V^{-1}y)_\infty\|=\ell(x-y)\ge 1`$.

Set $`q=k+1`$ and $`n=2fq`$. A number field has at least one infinite place, so $`n=2fk+2f\ge 2fk+2`$. Put $`d=2fk`$. For $`R\ge 1`$, let $`N(R)`$ count the nonzero lattice vectors $`x`$ with $`\ell(x)\le R`$. The open balls of radius $`1/2`$ about their archimedean images are pairwise disjoint by separation and lie in the ball of radius $`R+1/2`$ about zero. Comparing volumes for any finite selection of these balls gives $`N(R)\le (1+2R)^d\le (3R)^d`$.

Since $`\ell(x)\ge 1`$, we have $`\ell(x)^{-n}=n\int_{\ell(x)}^\infty R^{-n-1}\,dR`$. Summing this identity over any finite set $`F`$ of nonzero lattice vectors gives

```math
\sum_{x\in F}\ell(x)^{-n}
\le n\int_1^\infty N(R)R^{-n-1}\,dR
\le 3^d n\int_1^\infty R^{d-n-1}\,dR
=3^d\frac{n}{n-d}.
```

As $`n-d\ge 2`$, we have $`n/(n-d)\le 1+n/2\le (3/2)^n`$ by the binomial theorem. Thus every finite subsum is at most $`3^d(3/2)^n\le (9/2)^n\le 5^n`$. The terms are nonnegative, so this uniform bound proves summability and bounds the real sum by $`5^n`$. Define the nonnegative constant $`C=(8fk\mathrm{rd}_E)^{fq}`$ and let $`w(x)=C\ell(x)^{-n}`$, viewed in $`[0,\infty]`$. Multiplying the real bound by $`C`$ and using that, for a nonnegative summable family, the sum in $`[0,\infty]`$ is the real sum, gives

```math
\sum_{x\in\Lambda\setminus\{0\}} w(x)\le C5^n.
```

For an ordered tuple $`X=(x_i)_{0\le i< s}`$ of nonzero lattice vectors, set $`W(X)=\prod_i w(x_i)`$. By the bound for the sum of products over all tuples and the preceding bound,

```math
\sum_X W(X)
\le \left(\sum_{x\in\Lambda\setminus\{0\}} w(x)\right)^s
\le (C5^n)^s
=(200fk\mathrm{rd}_E)^{fqs}.
```

The last equality uses $`n=2fq`$ and $`8\cdot 5^2=200`$. It also holds for $`s=0`$, when the tuple space consists of the empty tuple of weight $`1`$.

View $`X`$ as a matrix with the vectors $`x_i`$ as rows and let $`K(X)`$ be the kernel of the $`E`$-linear map with matrix $`(X^{\mathsf T})^*`$. Summing fiberwise expresses the sum of $`W`$ as the sum, over all subspaces $`T\le_E E^\kappa`$, of the sums over the fibers $`K(X)=T`$. Each such fiber sum bounds the corresponding summand in the statement. Indeed, if $`\dim_E T+s\ne k`$, the summand is zero. Otherwise, [Siegel's lemma for the orthogonal complement of a subspace](grh_siegel_lemma.md) provides a tuple of nonzero lattice vectors with $`K(X)=T`$ such that, with $`P=\prod_i\ell(x_i)`$,

```math
P^{2f}\le (8fs\mathrm{rd}_E)^{fs}\,d_u(T).
```

Each factor of $`P`$ is at least $`1`$, so $`P\ge 1`$, including for the empty tuple. The inequality above therefore gives $`d_u(T)>0`$, since its coefficient is nonnegative. The dimension equality gives $`s\le k`$, hence $`8fs\mathrm{rd}_E\le 8fk\mathrm{rd}_E`$. Raising the Siegel bound to the power $`q`$ and using this comparison yields

```math
P^n\le (8fs\mathrm{rd}_E)^{fqs}d_u(T)^q
\le C^s d_u(T)^q.
```

Divide by the positive product $`P^n d_u(T)^q`$ to obtain $`(d_u(T)^q)^{-1}\le C^s P^{-n}`$. Since $`a\mapsto\max(a,0)`$ is monotone and multiplicative on nonnegative reals, the image of the right-hand side in $`[0,\infty]`$ is exactly $`W(X)`$. This tuple lies in the required fiber, and its weight is at most the sum of weights in that fiber. Summing the fiber inequalities and applying the bound on $`\sum_X W(X)`$ proves the claim.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L65-L83)

```lean
/-- For finite adelic unitary u let d(T) be the discriminant `Filling.sublatticeDisc` of T ∩ uÔ^κ.
Over all subspaces T of E^κ of codimension s, ∑d(T)^(−(k+1)) ≤ (200fk·rd_E)^(f(k+1)s), where k =
|κ| and f is the number of infinite places. -/
lemma Filling.tsum_sublatticeDisc_inv_le {E} [Field E] [CMType E] [StablyUnram E] {κ} [Fintype κ]
  (u : Gf E κ) s : ∑' T : Submodule E _, ite (finrank E T + s =
  card κ) (ENNReal.ofReal (sublatticeDisc u.1.3 T ^ (card κ + 1))⁻¹) 0 ≤ .ofReal
  ((200 * (numInfPlaces E * card κ) * rootDiscr E) ^ (numInfPlaces E * (card κ + 1) * s)) := by
  have O (x : {x ∈ ((stdSpace ..).move (1, u)).baseLattice | x ≠ 0}) :=
    (one_le_firstMinimum).trans (x.2.rec firstMinimum_le)
  choose a b using tsum_inv_pow_le_of_separated one_pos (fun x y _ ↦ by
    simpa using O ⟨x - y, by aesop⟩) O
  grw [(by ring : 200 = (5 / 1 : ℝ) ^ 2 * 8), rootDiscr, mul_assoc, mul_assoc, pow_mul, mul_pow,
    ← pow_mul, ofReal_pow, ← b, ← tsum_mul_right, ofReal_tsum_of_nonneg _ ((a _).mul_right _), ←
    Fin.prod_const, ← tsum_prod_le_prod_tsum, ← tsum_fiberwise _ fun X ↦
    (Subtype.val ∘ X)ᵀᴴ.mulVecLin.ker]
  gcongr; split_ifs with hs
  choose X e h H using siegel_lemma u hs; have := Finset.univ.one_le_prod₀ fun i _ ↦ O ⟨_, h i⟩
  grw [← ENNReal.le_tsum ⟨(⟨_, h ·⟩), e⟩, ← ofReal_prod_of_nonneg, ← one_div,
    sublatticeDisc, div_le_of_le_mul₀] <;> try positivity
  simp [field, Finset.prod_pow, sublatticeDisc, rootDiscr] at *
  grw [← mul_assoc, pow_mul, H, s.le_add_left, hs]
  ring_nf; all_goals simp [mul_add, NeZero.one_le] <;> bound
```
