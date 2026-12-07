---
type: lemma
title: "Shintani descent of a character induced from tensor-product units"
status: draft
source:
  kind: note
depends_on: [grh_exists_norm_char_semidirect, grh_exists_is_root_choice_gl, grh_exists_is_root_choice, grh_rank_inner_green_cuspidal_mul_mu, grh_induce, grh_conj_count_conj, grh_irreducible_criteria_of_is_class_function]
uses_definitions: [grh_descends_to, grh_hall_green_cuspidal, grh_fin_mean, grh_is_char_2, grh_conj_count, grh_class_inner]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_torus_induced_descendsTo"
  module: "Lib.LocalGL.Shintani.LabelCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/LabelCharacters.lean"
  lines: "363-388"
  statement_hash: "e7009b45d998"
  proof_hash: "123740623d87"
---

## Statement

Let $`k`$, $`k'`$, and $`L`$ be finite fields, with specified $`k`$-algebra structures on $`k'`$ and $`L`$. Let $`K`$ be a field with compatible $`k`$- and $`k'`$-algebra structures, so that the map $`k\to K`$ is the composite through $`k'`$. Let $`\theta`$ be a complex multiplicative character of $`K`$, viewed as a function on $`K`$ by extending it by zero at $`0`$. Let $`m\in\mathbb N`$ satisfy $`\dim_k L=m`$, set $`A=k'\otimes_k L`$, and let $`\phi\colon A\to K`$ be a $`k'`$-algebra homomorphism. Write $`\Gamma=\mathrm{Gal}(k'/k)`$ and $`E=\mathrm{GL}_m(k')\rtimes\Gamma`$, with $`\Gamma`$ acting on the matrix entries. Write $`\pi\colon E\to\Gamma`$ for the projection.

For a field $`F`$, let $`\mathrm{Hall}(F)`$ denote the complex-valued functions on similarity classes of finite-dimensional $`F`$-linear endomorphisms of all dimensions, and write $`[g]_F`$ for the similarity class of $`g`$. For finite $`F`$, the pairing $`\langle U,V\rangle_{m,F}`$ is the normalized average of $`\overline{U([g]_F)}V([g]_F)`$ over $`g\in\mathrm{GL}_m(F)`$. Let $`\mu`$ be the inverse of the constant-one function $`\mathbf 1`$ under the Hall induction product $`*`$ over $`k`$, whose value at $`g`$ is obtained by summing products of the two factors evaluated on the restriction and quotient over all $`g`$-stable subspaces. Put $`C_\theta=(\beta_\theta\cdot\mu)*\mathbf 1`$, where $`\beta_\theta([g]_k)`$ is the sum of $`\theta`$ over the roots in $`K`$ of the characteristic polynomial of $`g`$, counted with multiplicity. The dot denotes pointwise multiplication.

For $`F=k`$ or $`k'`$, say that $`\Phi\colon E\to\mathbb C`$ descends to $`Y\in\mathrm{Hall}(F)`$ if for every $`\sigma\in\Gamma`$ whose fixed field is the image of $`F`$ in $`k'`$, every $`s\in E`$, and every $`\gamma\in\mathrm{GL}_m(F)`$, the conditions $`\pi(s)=\sigma`$ and $`s^{\mathrm{ord}(\sigma)}=(\gamma_{k'},1)`$ imply $`\Phi(s)=Y([\gamma]_F)`$. Here $`\gamma_{k'}`$ is obtained by extending scalars to $`k'`$.

There exists a character $`\Phi`$ of a finite-dimensional complex representation of $`E`$ that descends to $`C_\theta\cdot\mu`$ over $`k`$ and has the following property. For every $`X\in\mathrm{Hall}(k')`$, if for every $`B\in\mathrm{Hall}(k')`$ one has

```math
\langle X,B\rangle_{m,k'}=\frac{1}{|A^\times|}\sum_{t\in A^\times}\overline{\theta\!\left(\phi\!\left(\prod_{\tau\in\Gamma}(\tau\otimes\mathrm{id}_L)(t)\right)\right)}\,B([\ell_t]_{k'}),
```

where $`\ell_t`$ is left multiplication by $`t`$ on the $`k'`$-vector space $`A`$, then $`\Phi`$ descends to $`X`$ over $`k'`$.

## Proof

Choose a $`k`$-basis $`b_1,\ldots,b_m`$ of $`L`$. The elements $`e_i=1\otimes b_i`$ form a $`k'`$-basis of $`A`$. Write $`M(z)`$ and $`M'(t)`$ for the matrices of left multiplication on $`L`$ and $`A`$ in these bases, respectively. In particular, each of these maps sends units to invertible matrices. Put $`g_\tau=\tau\otimes\mathrm{id}_L`$. In the basis $`(e_i)`$, the map $`g_\tau`$ applies $`\tau`$ to each coefficient, since $`g_\tau(\sum_i a_i e_i)=\sum_i\tau(a_i)e_i`$. Applying this identity to $`t e_j`$ and using $`g_\tau(e_j)=e_j`$ gives $`M'(g_\tau(t))=\tau(M'(t))`$ entrywise. Thus the action of $`\Gamma`$ on $`A^\times`$ through the $`g_\tau`$ gives a semidirect product $`D=A^\times\rtimes\Gamma`$ and a homomorphism $`\rho\colon D\to E`$ given by $`\rho(t,\tau)=(M'(t),\tau)`$. The composite $`\pi\rho`$ is the surjective projection onto $`\Gamma`$. Because $`k'`$ is finite and $`A`$ has dimension $`m`$ over $`k'`$, the sets $`A`$, $`A^\times`$, $`\mathrm{GL}_m(k')`$, and $`\Gamma`$ are finite; since a semidirect product is bijective as a set with the Cartesian product of its factors, both $`D`$ and $`E`$ are finite.

Apply the [norm character construction on a semidirect product](grh_exists_norm_char_semidirect.md) to the action on $`A^\times`$ and the multiplicative map $`\nu=\theta\circ\phi`$ on $`A`$. It gives a character $`\vartheta`$ of $`D`$ with

```math
\vartheta(t,\tau)=\prod_{\lambda\in\Gamma}\nu(g_\lambda(t))=\theta\!\left(\phi\!\left(\prod_{\lambda\in\Gamma}g_\lambda(t)\right)\right).
```

It also gives the following coset descent identity. If the fixed field of $`\sigma`$ is the image of $`k`$, $`d\in D`$ lies over $`\sigma`$, and $`d^{\mathrm{ord}(\sigma)}=(u,1)`$ for $`u\in A^\times`$, then $`\vartheta(d)=\nu(u)`$. For $`s,t\in E`$, let $`C(s,t)=\#\{x\in\ker\pi:xtx^{-1}=s\}`$ be the [number of conjugators in the kernel](../definitions/grh_conj_count.md), viewed in $`\mathbb C`$, and define $`\Phi\colon E\to\mathbb C`$ by

```math
\Phi(s)=[D:\ker(\pi\rho)]\,\langle C(s,\rho(\cdot)),\vartheta\rangle_D,
```

where $`\langle\cdot,\cdot\rangle_D`$ is the [averaged conjugate pairing](../definitions/grh_class_inner.md) on $`D`$. This $`\Phi`$ is precisely the function $`I`$ attached to $`\rho`$ and $`\vartheta`$ in [induction preserves descent on a coset](grh_induce.md).

We verify that $`\Phi`$ is a character of $`E`$. First, $`\Phi`$ is a class function on $`E`$: for any $`s,y\in E`$, surjectivity of $`\pi\rho`$ supplies $`x\in D`$ with $`\pi(\rho(x))=\pi(y)`$, and reindexing the average over $`D`$ by the conjugation bijection $`d\mapsto xdx^{-1}`$ gives $`\Phi(ysy^{-1})=\Phi(s)`$, since $`C(ysy^{-1},\rho(x)\rho(d)\rho(x)^{-1})=C(s,\rho(d))`$ by the [invariance of the kernel conjugator count under conjugation](grh_conj_count_conj.md) and $`\vartheta(xdx^{-1})=\vartheta(d)`$ because the character $`\vartheta`$ is a class function. Next, let $`\chi`$ be the character of any finite-dimensional complex representation $`V`$ of $`E`$. Since each $`C(s,\rho(d))`$ is a nonnegative integer and hence real, expanding the averages and interchanging the finite sums yields

```math
\begin{aligned}
\langle\chi,\Phi\rangle_E
&=\frac{[D:\ker(\pi\rho)]}{|E|\,|D|}\sum_{d\in D}\sum_{x\in\ker\pi}\sum_{s\in E}\mathbf 1_{x\rho(d)x^{-1}=s}\,\overline{\chi(s)}\,\vartheta(d)\\
&=\frac{[D:\ker(\pi\rho)]}{|E|\,|D|}\sum_{d\in D}\sum_{x\in\ker\pi}\overline{\chi(x\rho(d)x^{-1})}\,\vartheta(d)
=\frac{[D:\ker(\pi\rho)]\,|\ker\pi|}{|E|}\,\langle\chi\circ\rho,\vartheta\rangle_D,
\end{aligned}
```

using that $`\chi`$ is a class function on $`E`$. Because $`\pi\rho\colon D\to\Gamma`$ is surjective, $`\pi\colon E\to\Gamma`$ is also surjective, so $`[D:\ker(\pi\rho)]=|\Gamma|=[E:\ker\pi]`$ by the first isomorphism theorem, and Lagrange's theorem gives $`[D:\ker(\pi\rho)]\,|\ker\pi|=|E|>0`$. Hence $`\langle\chi,\Phi\rangle_E=\langle\chi\circ\rho,\vartheta\rangle_D`$. Let $`V_\rho`$ be the pullback of $`V`$ to $`D`$ along $`\rho`$, with character $`\chi\circ\rho`$, and let $`U`$ be a finite-dimensional complex representation of $`D`$ with character $`\vartheta`$. Because $`D`$ is finite, every $`d\in D`$ acts on $`V_\rho`$ with finite order, so its eigenvalues (counted with algebraic multiplicity) are roots of unity whose reciprocals equal their complex conjugates; hence the dual representation $`V_\rho^*`$, on which $`d`$ acts as the transpose of $`d^{-1}`$, has character $`d\mapsto(\chi\circ\rho)(d^{-1})=\overline{(\chi\circ\rho)(d)}`$. The tensor product $`W=V_\rho^*\otimes_{\mathbb C}U`$ then has character $`\overline{\chi\circ\rho}\,\vartheta`$. The averaging operator $`P\in\mathrm{End}_{\mathbb C}(W)`$ given by $`P(w)=|D|^{-1}\sum_{d\in D}d\cdot w`$ satisfies $`P^2=P`$ with image equal to the $`D`$-invariant subspace $`W^D`$, so

```math
\langle\chi,\Phi\rangle_E
=\langle\chi\circ\rho,\vartheta\rangle_D
=\frac{1}{|D|}\sum_{d\in D}\mathrm{tr}_W(d)
=\mathrm{tr}_W(P)
=\dim_{\mathbb C}(W^D)\in\mathbb N.
```

Applying part (2) of the [character criteria for class functions on a finite group](grh_irreducible_criteria_of_is_class_function.md) with the commutative semiring $`Z=\mathbb N`$ and its canonical inclusion into $`\mathbb C`$ shows that $`\Phi`$ belongs to the $`\mathbb N`$-span of the characters of $`E`$. Since the zero function is the character of the zero representation and the sum of two characters is the character of the direct sum of their representations, every finite $`\mathbb N`$-linear combination of characters of $`E`$ is a character of $`E`$. Thus $`\Phi`$ is a character of $`E`$.

Fix $`\sigma\in\Gamma`$ whose fixed field is the image of $`k`$. Let $`\iota\colon L\to A`$ be $`z\mapsto 1\otimes z`$. The basis $`(e_i)`$ shows that $`\iota`$ is injective and that every $`g_\sigma`$-fixed element of $`A`$ has a unique expression $`\sum_i a_i e_i`$ with all $`a_i`$ in the image of $`k`$. These are exactly the elements of $`\iota(L)`$. A fixed unit is therefore $`\iota(z)`$ for some $`z\ne 0`$, and every such $`\iota(z)`$ is a fixed unit with inverse $`\iota(z^{-1})`$. Also, $`g_\sigma`$ acts on the embedded scalars $`a\otimes 1`$ by $`\sigma`$. These facts verify the hypotheses of the [existence of conjugation-equivariant root choices for fixed units](grh_exists_is_root_choice.md) for the ring map $`g_\sigma`$ and the unit embedding $`L^\times\to A^\times`$. It supplies a root choice over $`\sigma`$ for the embedding $`z\mapsto(\iota(z),1)`$ into $`D`$. The target root choice for $`\gamma\mapsto(\gamma_{k'},1)`$ into $`E`$ is supplied by the [root choices in the Galois semidirect product](grh_exists_is_root_choice_gl.md). The embeddings are compatible with $`\rho`$ and $`z\mapsto M(z)`$ because the matrix of multiplication by $`\iota(z)`$ is the scalar extension of $`M(z)`$, as is seen by multiplying each $`1\otimes b_j`$ by $`1\otimes z`$.

The coset identity for $`\vartheta`$ now gives source descent to $`f_0(z)=\theta(\phi(\iota(z)))`$ on $`L^\times`$. For target descent, apply [induction preserves descent on a coset](grh_induce.md) with the two root choices, the compatible map $`z\mapsto M(z)`$, and the target function obtained by evaluating $`C_\theta\cdot\mu`$ on $`\mathrm{GL}_m(k)`$. The source character is a class function because characters are class functions, and the target evaluation is a class function by conjugation invariance of evaluation on similarity classes. The remaining premise is equality of the normalized inner products against every class function $`\chi`$ on $`\mathrm{GL}_m(k)`$ and its pullback along $`M`$.

By the extension of class functions on $`\mathrm{GL}_m`$ to all similarity classes, write $`\chi(g)=B([g]_k)`$ for some $`B\in\mathrm{Hall}(k)`$. Then the class-function inner product on $`\mathrm{GL}_m(k)`$ identifies the target inner product with $`\langle C_\theta\cdot\mu,B\rangle_{m,k}`$. The reality of $`\mu`$ (its values are fixed by complex conjugation) lets us move $`\mu`$ from the first factor to the second inside the average, giving $`\langle C_\theta,B\cdot\mu\rangle_{m,k}`$. The map $`\phi\circ\iota`$ is a $`k`$-algebra homomorphism by the compatibility of the scalar maps. Applying the [expression of the Green cuspidal pairing as a mean over extension-field units](grh_rank_inner_green_cuspidal_mul_mu.md) to this homomorphism and using $`\dim_k L=m`$ identifies the last pairing with

```math
\frac{1}{|L^\times|}\sum_{z\in L^\times}\overline{f_0(z)}\,B([\ell_z]_k),
```

where $`\ell_z`$ is left multiplication on $`L`$. Since $`M(z)`$ represents $`\ell_z`$, their similarity classes agree. The average is therefore the source inner product against $`\chi\circ M`$. This verifies the premise of [induction preserves descent on a coset](grh_induce.md). Since $`\sigma`$ was arbitrary with the specified fixed field, $`\Phi`$ descends to $`C_\theta\cdot\mu`$.

Now let $`X\in\mathrm{Hall}(k')`$ satisfy the pairing hypothesis. If the fixed field of $`\sigma`$ is the image of $`k'`$ under its identity map, then $`\sigma`$ fixes every element of $`k'`$ and is the identity. Use the [root choices in the Galois semidirect product](grh_exists_is_root_choice_gl.md) for the target over this identity element. For the source, the embedding $`t\mapsto(t,1)`$ is itself a root choice over $`1`$. It is injective, its projection is $`1`$, its first power is the embedded element, and it preserves conjugation. Every element of $`D`$ in the kernel of the projection is in the image of this embedding, which gives the last root-choice condition. Since $`\mathrm{ord}(1)=1`$, the source descent equality holds with $`f_1(t)=\vartheta(t,1)`$ directly from the definition. The two embeddings are compatible with $`\rho`$ and $`t\mapsto M'(t)`$.

Apply [induction preserves descent on a coset](grh_induce.md) with these choices and the evaluation of $`X`$, which is a class function by conjugation invariance. For an arbitrary target class function $`\chi`$, represent it as $`\chi(g)=B([g]_{k'})`$ by the extension to all similarity classes. The target inner product is $`\langle X,B\rangle_{m,k'}`$ by the class-function inner product on $`\mathrm{GL}_m(k')`$. Since $`M'(t)`$ represents $`\ell_t`$, the source inner product is the normalized average of $`\overline{f_1(t)}B([\ell_t]_{k'})`$ over $`A^\times`$. The formula for $`\vartheta`$ identifies this with the right-hand side of the assumed pairing identity, verifying the remaining premise. Thus the same $`\Phi`$ descends to every such $`X`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Shintani/LabelCharacters.lean#L363-L388)

```lean
/-- Let [L:k] = m and φ : k'⊗L → K be a k'-algebra map. Some character Φ of GL_m(k')⋊Gal(k'/k)
descends (`DescendsTo`) to C_θ·μ over k, and to every X over k' with ⟨X, B⟩ in rank m the mean
over units t of conj θ(φ(∏_τ τt))·B(t), for all B. -/
lemma exists_torus_induced_descendsTo (r : finrank k L = m) (φ : k' ⊗[k] L →ₐ[k'] K) : ∃ Φ :
  GalSemidirect k k' (Fin m) → ℂ, IsChar Φ ∧ DescendsTo Φ (greenCuspidal k θ).mulMu ∧ ∀ X, (∀ B,
  rankInner m X B = finMean fun t : _ˣ ↦ conj (θ (φ (∏ τ : Gal(k'/k), Algebra.TensorProduct.map
  τ.toAlgHom (.id k L) t.1))) * B (simClassOf (mulLeft k' t.1))) → DescendsTo Φ X := by
  let b := finBasisOfFinrankEq k L r; let B := TensorProduct.basis k' b; have := fintypeOfFintype B
  let g (σ : Gal(k'/k)) := congr σ (1 : Gal(L/k))
  have q σ x j : B.repr (g σ x) j = σ (B.repr x j) := by induction x <;> aesop
  let β := MonoidHom.mk' (Units.mapEquiv <| g · |>.toMulEquiv) (by aesop (add simp B.ext_elem_iff))
  let ⟨ϑ, a, u, w⟩ := exists_norm_char_semidirect β (θ.comp φ)
  refine ⟨induceClassFn _ (SemidirectProduct.map (Units.map (leftMulMatrix B).1.1) (.id _)
    fun σ ↦ by ext; simp [galActionGL, β, ← q, B, g, Units.mapEquiv]) ϑ, isChar_of_mem_virtualChars
    (induceClassFn_mem_virtualChars rightHom_surjective a.mem_virtualChars), fun σ s ↦ .induce
    (exists_isRootChoice_GL s).choose_spec.1 a.isClassFunction (Units.map (leftMulMatrix b).1.1)
    (fun _ ↦ by ext <;> simp [B]) (exists_isRootChoice (g σ) (by tauto) (by tauto)
    (Units.map_injective includeRight.injective) fun x ↦ ⟨by rintro ⟨_, rfl⟩; ext; simp [β, g],
    fun h ↦ ?_⟩).choose_spec.1 (w σ s · <| ·.map _) evalGL_conj fun _ c ↦ (exists_eq_evalGL
    c).choose_spec ▸ classInner_evalGL.trans ?_, fun X h σ s ↦ .induce (exists_isRootChoice_GL
    s).choose_spec.1 a.isClassFunction (·.map (leftMulMatrix B)) (f := ϑ ∘ inl) ?_ (r' :=
    inl) ⟨inl_injective, ?_, ?_, ?_⟩ ?_ evalGL_conj fun _ c ↦
    (exists_eq_evalGL c).choose_spec ▸ classInner_evalGL.trans (by aesop)⟩
  · choose c hc using (s.ge <| q σ x · ▸ congr(B.repr $h _))
    have : 1 ⊗ₜ ∑ i, c i • b i = x.1 := B.ext_elem (by simpa [B, Finsupp.single_apply])
    exact ⟨.mk0 _ (x.ne_zero <| by simp [← this, ·]), Units.ext this⟩
  iterate 5 simp_all [range_inl_eq_ker_rightHom, σ.ext (g := 1) (s.le ⟨·, rfl⟩)]
  simpa [← r, rankInner.eq_1, mul_right_comm, mul_assoc] using
    rankInner_greenCuspidal_mulMu θ ((AlgHom.liftEquiv ..).2 φ) _
```
