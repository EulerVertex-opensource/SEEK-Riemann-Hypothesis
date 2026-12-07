---
type: lemma
title: "Vanishing of a Hall product sum and its translated parabolic sums"
status: draft
source:
  kind: note
depends_on: [grh_class_inner_eval_gl_prod, grh_lift_mul_2, grh_group_alg_elem_eq_zero_iff, grh_as_algebra_hom_eq_sum]
uses_definitions: [grh_lift_2, grh_descends_to, grh_has_common_lift, grh_class_inner]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "sum_evalGL_prod_eq_zero_iff"
  module: "Lib.LocalGL.Shintani.ShintaniLifting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/ShintaniLifting.lean"
  lines: "23-38"
  statement_hash: "ea403e3bc9a7"
  proof_hash: "75ba7900ba03"
---

## Statement

Let $`k`$ be a finite field, $`n`$ a finite index set, $`V`$ a complex vector space, and $`\iota`$ a finite linearly ordered set. Fix a map $`b:n\to\iota`$. Write $`G=\mathrm{GL}_n(k)`$, $`n_a=\{i\in n:b(i)=a\}`$, and $`d_a=|n_a|`$. Let $`P_b\le G`$ be the subgroup of block upper triangular matrices for $`b`$, so that $`p_{ij}=0`$ whenever $`b(i)>b(j)`$. For $`p\in P_b`$, write $`p_{aa}\in\mathrm{GL}_{n_a}(k)`$ for its diagonal block at $`a`$.

Let $`(F_a)_{a\in\iota}`$ be a family in the Hall algebra $`\mathrm{Hall}(k)`$ of complex-valued functions on similarity classes of square matrices over $`k`$ of all sizes. Assume that $`F_a`$ [lifts](../definitions/grh_lift_2.md) to $`F_a`$ over $`\mathbb N`$ for each $`a`$. This means that in each dimension $`m\in\mathbb N`$, a single nonnegative integral combination of characters of $`\mathrm{GL}_m(k)\rtimes\mathrm{Gal}(k/k)`$ [descends](../definitions/grh_descends_to.md) to $`F_a`$ on both sides of the identity extension $`k/k`$.

Write $`[F]_d`$ for the rank-$`d`$ part of $`F`$, equal to $`F`$ on similarity classes of dimension $`d`$ and zero on all other classes. In a Hall product, the product of two functions is evaluated at a matrix by summing the products of their values on its restrictions to invariant subspaces and on the corresponding quotient endomorphisms. For a Hall function $`H`$, write $`H(g)`$ for its value on the similarity class of $`g`$. Define

```math
\chi(g)=\left(\prod_{a\in\iota}^{\mathrm{Hall}} [F_a]_{d_a}\right)(g),
\qquad
\psi(p)=\prod_{a\in\iota} F_a(p_{aa}).
```

The second product is a product in $`\mathbb C`$. Empty products use the respective units, and an empty block has the trivial general linear group.

Let $`A:G\to\mathrm{End}_{\mathbb C}(V)`$ and $`v\in V`$ satisfy $`A(g)(A(x)v)=A(gx)v`$ for all $`g,x\in G`$. Then

```math
\sum_{g\in G}\overline{\chi(g)}\,A(g)v=0
\quad\Longleftrightarrow\quad
\forall y\in G,\qquad \sum_{p\in P_b}\overline{\psi(p)}\,A(py)v=0.
```

## Proof

Let $`W=\mathrm{span}_{\mathbb C}\{A(x)v:x\in G\}`$. This space is finite-dimensional because $`G`$ is finite. For each $`g\in G`$, the hypothesis gives $`A(g)(A(x)v)=A(gx)v\in W`$ on every spanning vector, so $`A(g)`$ restricts to an endomorphism $`\rho(g)`$ of $`W`$. On each spanning vector $`A(x)v`$, the operator $`\rho(1)`$ acts as the identity and $`\rho(g)\rho(h)`$ and $`\rho(gh)`$ both send it to $`A(ghx)v`$. Hence $`\rho(1)=1`$ and $`\rho(g)\rho(h)=\rho(gh)`$ on $`W`$. In particular $`\rho(g^{-1})`$ is the inverse of $`\rho(g)`$, so $`\rho`$ is a representation of $`G`$. Write $`\theta(g)=\mathrm{tr}(\rho(g))`$. Since $`\rho(xgx^{-1})=\rho(x)\rho(g)\rho(x)^{-1}`$, invariance of trace under conjugation makes $`\theta`$ a class function. Its restriction to $`P_b`$ is the character of the restricted representation.

Both $`\chi`$ and $`\psi`$ are characters. For each $`a`$, since the evaluation of a Hall function with a self-field lift is a virtual character, the assumed self-lift gives membership of the evaluation of $`F_a`$ on $`\mathrm{GL}_{n_a}(k)`$ in the natural-number character subalgebra $`\mathrm{vchar}_{\mathbb N}(\mathrm{GL}_{n_a}(k))`$. The map $`p\mapsto p_{aa}`$ is a homomorphism, so pullback of virtual characters gives the same membership for $`p\mapsto F_a(p_{aa})`$ on $`P_b`$. The subalgebra is closed under finite products, including the unit, and since natural linear combinations of characters are characters, $`\psi`$ is a character. For $`\chi`$, we construct a self-lift over $`\mathbb N`$ of each $`[F_a]_{d_a}`$ and of the Hall unit in every size $`m\in\mathbb N`$. For each $`a`$, the assumed self-lift of $`F_a`$ supplies a [common virtual-character lift](../definitions/grh_has_common_lift.md) $`\Phi_a\in\mathrm{vchar}_{\mathbb N}(\mathrm{GL}_{d_a}(k)\rtimes\mathrm{Gal}(k/k))`$ of $`F_a`$ and $`F_a`$ in size $`d_a`$. In size $`m=d_a`$, every matrix in $`\mathrm{GL}_{d_a}(k)`$ has similarity class of dimension $`d_a`$, so $`[F_a]_{d_a}`$ agrees with $`F_a`$ on $`\mathrm{GL}_{d_a}(k)`$ and the same $`\Phi_a`$ descends to $`[F_a]_{d_a}`$ on both sides. In every size $`m\ne d_a`$, every matrix in $`\mathrm{GL}_m(k)`$ has similarity class of dimension $`m\ne d_a`$, so $`[F_a]_{d_a}`$ vanishes on $`\mathrm{GL}_m(k)`$; the zero function on $`\mathrm{GL}_m(k)\rtimes\mathrm{Gal}(k/k)`$ is the character of the zero-dimensional representation, hence lies in $`\mathrm{vchar}_{\mathbb N}(\mathrm{GL}_m(k)\rtimes\mathrm{Gal}(k/k))`$ and satisfies both descent conditions to $`[F_a]_{d_a}`$. Thus $`[F_a]_{d_a}`$ lifts to itself over $`\mathbb N`$. Likewise, the Hall unit takes the value $`1`$ on the unique similarity class of dimension $`0`$ and $`0`$ on all classes of positive dimension (as the Hall product formula shows by restricting to the zero subspace or the zero quotient). In size $`m=0`$, the constant function $`1`$ on $`\mathrm{GL}_0(k)\rtimes\mathrm{Gal}(k/k)`$ is the character of the trivial one-dimensional representation, so it lies in $`\mathrm{vchar}_{\mathbb N}(\mathrm{GL}_0(k)\rtimes\mathrm{Gal}(k/k))`$ and descends to the Hall unit on both sides; in every size $`m>0`$, the Hall unit vanishes on $`\mathrm{GL}_m(k)`$ and the zero character of the zero-dimensional representation witnesses descent on both sides. Hence the Hall unit lifts to itself over $`\mathbb N`$. Starting from this self-lift of the Hall unit (which also handles the empty product) and iterating the [product rule for common lifts](grh_lift_mul_2.md) over the finite set $`\iota`$ gives a self-lift of the Hall product $`\prod_{a\in\iota}^{\mathrm{Hall}} [F_a]_{d_a}`$ over $`\mathbb N`$. Applying the virtual character property of evaluations on $`G`$ and then the character criterion gives that $`\chi`$ is a character.

Define endomorphisms of $`W`$ by

```math
T=\sum_{g\in G}\overline{\chi(g)}\,\rho(g),
\qquad
U=\sum_{p\in P_b}\overline{\psi(p)}\,\rho(p).
```

By the action of a group-algebra element as a weighted sum of group operators, these are the images of the group-algebra elements with coefficients $`\overline{\chi(g)}`$ and $`\overline{\psi(p)}`$ under the algebra maps for $`\rho`$ and its restriction, respectively. The [vanishing criterion for a character-weighted group algebra operator](grh_group_alg_elem_eq_zero_iff.md) gives $`T=0`$ if and only if $`\langle\chi,\theta\rangle_G=0`$, and $`U=0`$ if and only if $`\langle\psi,\theta|_{P_b}\rangle_{P_b}=0`$. Each inner product is the [average of the product of the conjugate of its first argument with its second](../definitions/grh_class_inner.md). Taking the full set of levels $`\iota`$ in [Frobenius reciprocity for Hall products and parabolic block averages](grh_class_inner_eval_gl_prod.md) is valid because it contains every $`b(i)`$. Applying that lemma to the class function $`\theta`$ equates the two inner products. Thus $`T=0`$ if and only if $`U=0`$.

For each $`y\in G`$, the vector $`U(A(y)v)`$ equals $`\sum_{p\in P_b}\overline{\psi(p)}A(py)v`$ by the hypothesis on $`A`$. The vectors $`A(y)v`$ span $`W`$, so the right-hand condition is equivalent to $`U=0`$.

Let $`S=\sum_{g\in G}\overline{\chi(g)}A(g)v`$. The same hypothesis on $`A`$ gives $`T(A(1)v)=S`$, so $`T=0`$ implies $`S=0`$. Conversely, $`\chi`$ is invariant under conjugation by conjugation invariance of evaluation. For every $`y\in G`$, reindex the sum for $`T(A(y)v)`$ by $`g=yhy^{-1}`$ to obtain

```math
\begin{aligned}
T(A(y)v)
&=\sum_{g\in G}\overline{\chi(g)}\,A(gy)v\\
&=\sum_{h\in G}\overline{\chi(h)}\,A(yh)v\\
&=A(y)S.
\end{aligned}
```

If $`S=0`$, this vanishes on every spanning vector of $`W`$, so $`T=0`$. The two vanishing conditions in the statement are therefore equivalent by $`T=0\Longleftrightarrow U=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Shintani/ShintaniLifting.lean#L23-L38)

```lean
/-- Let F_a be characters concentrated in the size of block a, and A_gA_x v = A_{gx}v. Then Σ_g
conj((∏F_a)(g))A_g v = 0 on GL_n(k) iff Σ_p conj(∏F_a(p_a))A_{py}v = 0 for all y, p running
over the parabolic subgroup with diagonal blocks p_a. -/
lemma sum_evalGL_prod_eq_zero_iff [LinearOrder ι] (b : n → ι) [Fintype ι] {F : ι → _} (hF : ∀ a,
  Lift ℕ (F a) (F a)) (A : GL n k → End ℂ V) {v} (h : ∀ g x, A g (A x v) = A (g * x) v) : ∑ᶠ g,
  star ((∏ a, (F a).rankPart (Fintype.card {i // b i = a})).evalGL g) • A g v = 0 ↔ ∀ y, ∑ᶠ p, star
  (∏ a, (F a).evalGL (blockHom b a p)) • A (p * y) v = 0 := by
  let L := Finsupp.lift _ ℂ _ (A · v) ∘ₗ (MonoidAlgebra.coeffLinearEquiv _).1
  let ρ := (Representation.leftRegular ..).quotient L.ker
    (A · |> L.ker_le_ker_comp |>.trans_eq (congrArg _ (by aesop) : _ = (L ∘ₗ _).ker))
  have := (isChar_of_mem_virtualChars (prod_mem fun a _ ↦ comp_mem_virtualChars (hF
    a).evalGL_mem_virtualChars (blockHom ..))).groupAlgElem_eq_zero_iff (ρ := ρ.domRestrict _).trans
    (classInner_evalGL_prod b F (mem_univ <| b ·) _ ρ.char_conj ▸ (isChar_of_mem_virtualChars
    (Lift.evalGL_mem_virtualChars (prod_hom_rel .one fun _ _ _ ↦
    .mul (.rankPart_of_descendsTo (hF ..))))).groupAlgElem_eq_zero_iff.symm)
  simp_all +zetaDelta [Submodule.linearMap_qext_iff, MonoidAlgebra.lhom_ext'_iff, Subtype.ext_iff,
    LinearMap.ext_ring_iff, ← L.quotKerEquivRange.map_eq_zero_iff, asAlgebraHom_eq_sum]
  use fun e y ↦ ((MulAut.conj y).sum_comp _).rec (by simpa [h, evalGL_conj] using congr(A y $e)),
    (by simpa using · 1)
```
