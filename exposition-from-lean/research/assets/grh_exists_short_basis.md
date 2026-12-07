---
type: lemma
title: "Existence of a short basis in an adelic lattice"
status: draft
source:
  kind: note
depends_on: [grh_exists_smul_mem_base_lattice, grh_first_minimum_pos, grh_exists_norm_sub_arch_coords_le]
uses_definitions: [grh_lattice_ball, grh_short_basis_const, grh_first_minimum, grh_arch_coords, grh_space_2, grh_base_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.exists_short_basis"
  module: "Lib.Adelic.Transference.MassBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Transference/MassBasic.lean"
  lines: "83-96"
  statement_hash: "67d8e05c6505"
  proof_hash: "a8b10b1c6ea8"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`I`$ be a finite index set, let $`s:I\to\mathbb Z^\times`$, and let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of signature $`s`$. Thus $`J`$ is an $`I\times I`$ matrix over $`E`$ and $`x\in\mathrm{GL}_I(\mathbb A_E)`$, with $`x^*Jx`$ equal to $`\mathrm{diag}(s)`$ at every infinite place and to the identity at the finite places. Here $`J`$ is mapped diagonally into the adeles and $`x^*`$ denotes the adelic conjugate transpose.

For $`y\in E^I`$, write $`A(y)=(x_V^{-1}y)_\infty`$ for the [archimedean coordinates](../definitions/grh_arch_coords.md) of $`x^{-1}y`$, where $`x_V=x`$, with their Euclidean norm. Let $`L=L_V`$ be the [base lattice](../definitions/grh_base_lattice.md), the additive subgroup of vectors $`y\in E^I`$ for which $`x^{-1}y`$ is integral at every finite place. Put $`f=|V_E^\infty|=\#\mathrm{Inf}(E)`$, $`m=|I|`$, and let $`\lambda=\lambda_V`$ be the [first minimum capped](../definitions/grh_first_minimum.md) at $`1`$,

```math
\lambda=\inf\bigl(\{1\}\cup\{\|A(y)\|:y\in L,\ y\ne0\}\bigr).
```

For every nonzero natural number $`N`$ whose image in $`\mathcal O_E`$ belongs to the different ideal $`\mathfrak D_{E/\mathbb Q}`$, there exists $`Y\in\mathrm{GL}_I(E)`$ such that for every $`j\in I`$, its column $`Y_{\cdot j}`$ belongs to $`L`$ and satisfies

```math
\|A(Y_{\cdot j})\|\le \frac{6N(fm)^2}{\lambda}.
```

## Proof

If $`I`$ is empty, the identity matrix has no columns, so the conclusion holds. In general, [positivity of the capped first minimum](grh_first_minimum_pos.md) gives $`\lambda>0`$. Set $`R=6N(fm)^2/\lambda`$, where $`6N(fm)^2`$ is the [short-basis constant](../definitions/grh_short_basis_const.md), let $`B=L_V(R)=\{y\in L:\|A(y)\|\le R\}`$ be the [lattice ball](../definitions/grh_lattice_ball.md) of radius $`R`$, and put $`W=\mathrm{span}_E B`$. By the [existence of a nonzero multiple in the base lattice](grh_exists_smul_mem_base_lattice.md), every $`y\in E^I`$ has a nonzero integer multiple in $`L`$. The corresponding scalar is nonzero in $`E`$ because $`E`$ has characteristic zero. Thus if $`L\subseteq W`$, scalar division gives $`W=E^I`$. If $`fm=0`$, the archimedean coordinate space has dimension zero and $`R=0`$, so $`B=L`$ and the spanning claim follows. Assume henceforth that $`fm>0`$, so $`R>0`$.

Take $`y\in L`$. Apply the [covering-radius bound for the archimedean image of the scaled base lattice](grh_exists_norm_sub_arch_coords_le.md) with the image of $`N`$ in $`\mathcal O_E`$ and with target $`N^{-1}A(y)`$. The image of $`N`$ is nonzero by characteristic zero and lies in the different by hypothesis. The lemma gives $`a\in L`$ with

```math
\left\|N^{-1}A(y)-A\bigl((2/N)a\bigr)\right\|\le \frac{(2fm)^2}{\lambda}.
```

The adelic map $`y\mapsto x^{-1}y`$ is linear with scalars mapped through the diagonal embedding, and each chosen complex embedding fixes rational scalars. Consequently $`A((2/N)a)=(2/N)A(a)`$. Put $`b=y-2a`$. Additivity gives $`A(b)=A(y)-2A(a)`$, so multiplying the preceding norm bound by the positive real number $`N`$ gives

```math
\|A(b)\|\le \frac{N(2fm)^2}{\lambda}=\frac{2R}{3}.
```

Since $`L`$ is an additive subgroup, $`b\in L`$ and hence $`b\in B`$. The triangle inequality applied to $`2A(a)=A(y)-A(b)`$ also gives $`\|A(a)\|\le (\|A(y)\|+2R/3)/2`$.

We prove by induction on $`k\in\mathbb N`$ that every $`y\in L`$ with $`\|A(y)\|\le R+kR/6`$ belongs to $`W`$. At $`k=0`$ this is the inclusion $`B\subseteq W`$. At the step from $`k`$ to $`k+1`$, choose $`a,b`$ as above. Then

```math
\|A(a)\|\le \frac{R+(k+1)R/6+2R/3}{2}
=\frac{(k+11)R}{12}\le R+kR/6.
```

The induction hypothesis gives $`a\in W`$, and $`b\in B\subseteq W`$. Their combination $`y=b+2a`$ lies in $`W`$. Since $`R/6>0`$, the Archimedean property gives a suitable $`k`$ for the length of each $`y\in L`$. Thus $`L\subseteq W`$, and the scalar-multiple argument gives $`W=E^I`$.

Finally, the existence of an invertible matrix with columns in a spanning set gives a matrix $`Y\in\mathrm{GL}_I(E)`$ whose columns all lie in the spanning set $`B`$. Membership in $`B`$ gives the required lattice membership and length bound for each column.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Transference/MassBasic.lean#L83-L96)

```lean
/-- For a natural number N ≠ 0 in the different of E, the lattice of V contains a basis of E^n of
vectors of length at most 6N(fn)²/λ; f counts the infinite places, λ = min(1, first minimum of the
lattice of V).

Known result: Transference theorem: covering radius of a lattice against the first minimum of its
dual. -/
lemma exists_short_basis {N} [NeZero N] (h : ↑N ∈ differentIdeal ℤ (𝓞 E)) : ∃ Y : GL n E, ∀ j,
    Y.1.col j ∈ V.latticeBall (shortBasisConst E n N / V.firstMinimum) :=
  exists_GL_col_mem_of_span _ fun y _ ↦ (V.exists_smul_mem_baseLattice
  y).rec fun M ⟨o, e⟩ ↦ (smul_mem_iff _ (mod_cast o : (M : E) ≠ 0)).1 (mod_cast by
  generalize M • y = y at e; cases isEmpty_or_nonempty n; simp [Subsingleton.elim y 0]
  have r : 0 < shortBasisConst E n N / V.firstMinimum / 6 := by simp [firstMinimum_pos, NeZero.pos]
  have ⟨k, f⟩ := Archimedean.arch (‖V.archCoords y‖ - shortBasisConst E n N / V.firstMinimum) r
  induction' k with k ih generalizing y
  aesop
  refine (V.exists_norm_sub_archCoords_le NeZero.out h ((N : ℝ)⁻¹ • V.archCoords y)).elim fun a ⟨u,
    g⟩ ↦ have :=
      norm_le_insert (V.archCoords y) ((2 : ℝ) • V.archCoords a); (sub_mem_iff_left _ (nsmul_mem (ih
    a u ?_) 2)).1 (ih _ (by bound) ?_) <;> simp [div_eq_inv_mul, -smul_add, ← smul_sub, ↓norm_smul,
   map_inv_natCast_smul _ E ℝ, two_smul, inv_mul_le_iff₀, NeZero.pos, mul_smul] at * <;> nlinarith)
```
