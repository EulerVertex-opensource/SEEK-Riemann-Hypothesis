---
type: lemma
title: "Sorted pro-$`p`$ Iwahori eigenvectors from determinant characters"
status: draft
source:
  kind: note
depends_on: [grh_sum_eval_gl_prod_eq_zero_iff, grh_lift_det_char, grh_exists_sorted_of_type]
uses_definitions: [lib_pro_p_iwahori_gln, grh_reindex_gl, grh_is_iwahori_eigen, grh_torus_char_2, grh_faithful_char, grh_compact_mean, grh_char_name, grh_lift_2, grh_int_gl_2, grh_int_gl_map, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_sorted_of_detChar"
  module: "Lib.LocalGL.Iwahori.ExponentOfLabel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Iwahori/ExponentOfLabel.lean"
  lines: "20-56"
  statement_hash: "968445e4e119"
  proof_hash: "904a9f38962e"
---

## Statement

Let $`F`$ be a field with a valuation $`v`$ taking values in the multiplicative copy of $`\mathbb Z`$ with zero adjoined. Write $`\exp(j)`$ for the value corresponding to $`j\in\mathbb Z`$. Assume that the valuation ring $`\mathcal O=\{u\in F:v(u)\le 1\}`$ is compact. Write $`k`$ for its residue field, $`q=|k|`$, and $`\bar u`$ for reduction of $`u\in\mathcal O`$. For $`u\in F^\times`$, set $`|u|_F=q^j`$ when $`v(u)=\exp(j)`$.

Let $`N\in\mathbb N`$, put $`I=\{0,\ldots,N-1\}`$ with its usual order, and let $`\rho`$ be a smooth complex representation of $`G=\mathrm{GL}_I(F)`$ on $`V`$. Let $`I(1)`$ be the subgroup of $`\mathrm{GL}_I(\mathcal O)`$ whose reduction is upper unitriangular; for $`N\ge 1`$ this is the pro-$`p`$ [Iwahori subgroup](../library/iwahori_bruhat_decomposition/definitions/lib_pro_p_iwahori_gln.md), and for $`N=0`$ the same reduction condition gives the trivial subgroup of $`\mathrm{GL}_0(F)`$. For $`w\in V`$, write $`V_w=\mathrm{span}_{\mathbb C}\{\rho(g)w:g\in G\}`$. Take $`\varpi\in F^\times`$ with $`v(\varpi)=\exp(-1)`$, and assume that $`(V_w)^{I(1)}`$ is finite-dimensional for every $`w\in V`$. Let $`B`$ be a $`\rho`$-invariant sesquilinear form on $`V`$, conjugate-linear in its first variable and linear in its second, with $`B(w,w)`$ a positive real number for every $`w\ne 0`$.

Let $`x\in V`$, let $`J`$ be a finite set with a bijection $`\phi:J\to I`$, and write $`\phi_*`$ for the induced [relabelling of matrices](../definitions/grh_reindex_gl.md). Let $`(\chi_a)_{0\le a< r}`$ be a pairwise distinct family of multiplicative characters of $`k^\times`$ with values in $`\mathbb C^\times`$, each extended by zero at $`0\in k`$. Let $`m_a\in\mathbb N`$ satisfy $`\sum_a m_a=N`$. Assume that $`\rho(\phi_*h)x=x`$ for every $`h\in\mathrm{GL}_J(\mathcal O)`$ whose reduction is the identity. Given a section $`s:\mathrm{GL}_J(k)\to\mathrm{GL}_J(\mathcal O)`$ of reduction, assume that

```math
\sum_{g\in\mathrm{GL}_J(k)}\overline{Y(g)}\,\rho(\phi_*s(g))x\ne 0.
```

Here $`Y`$ is the evaluation on $`\mathrm{GL}_J(k)`$ of the Hall product $`\prod_a [D_a]_{m_a}`$. On the similarity classes of finite-dimensional $`k`$-linear endomorphisms, $`D_a=\chi_a\circ\det`$ is the determinant character, $`D_a(T)=\chi_a(\det T)`$, and its dimension-$`m_a`$ part $`[D_a]_{m_a}`$ is $`D_a`$ in dimension $`m_a`$ and zero in every other dimension. Hall multiplication is given by

```math
(H_1*H_2)(T)=\sum_{W:\,T(W)\subseteq W} H_1(T|_W)H_2(\bar T_{E/W}),
```

where $`W`$ ranges over the subspaces of the domain $`E`$ of $`T`$ and $`\bar T_{E/W}`$ is the endomorphism induced by $`T`$ on the quotient $`E/W`$. The Hall unit has value $`1`$ in dimension zero and $`0`$ in every other dimension.

Then there are a nonzero $`y\in V_x`$ fixed by $`I(1)`$ and multiplicative homomorphisms $`\theta_i:F^\times\to\mathbb C^\times`$ for $`i\in I`$ such that for every tuple $`u=(u_i)_{i\in I}\in(F^\times)^I`$ with $`v(u_i)\le v(u_j)`$ whenever $`i\le j`$,

```math
e_{I(1)}\bigl(\rho(\mathrm{diag}(u))y\bigr)
=\left(\prod_{i\in I}\theta_i(u_i)|u_i|_F^{N-1-i}\right)y.
```

Here $`e_{I(1)}`$ is the [mean operator over the compact subgroup](../definitions/grh_compact_mean.md) $`I(1)`$, which sends $`w`$ to the normalized average of the vectors $`\rho(a^{-1}b)w`$ over $`(a,b)\in I(1)\times I(1)`$. The sequence $`i\mapsto |\theta_i(\varpi)|`$ is nonincreasing, and for every $`t\in F^\times`$ with $`v(t)=1`$ one has in $`\mathbb C[X]`$

```math
\prod_{i\in I}\bigl(X-\theta_i(t)\bigr)
=\prod_{a=0}^{r-1}\bigl(X-\chi_a(\bar t)\bigr)^{m_a},
```

with complex scalars viewed as constant polynomials.

## Proof

Since $`\mathcal O`$ is compact and its maximal ideal $`\{u\in\mathcal O:v(u)<1\}`$ is open in the valuation topology, the cosets of the maximal ideal form a disjoint open cover of $`\mathcal O`$; hence the residue field $`k`$ is finite, so the sums over the residue groups are ordinary finite sums. Give $`J`$ the order transported along $`\phi`$. Partition $`J`$ into consecutive blocks of sizes $`m_a`$ in increasing order of $`a\in\{0,\ldots,r-1\}`$, allowing empty blocks. This gives a nondecreasing map $`b:J\to\{0,\ldots,r-1\}`$ with $`|b^{-1}(a)|=m_a`$. Let $`P_b`$ be the subgroup of $`\mathrm{GL}_J(k)`$ of block upper triangular matrices for $`b`$. For $`p\in P_b`$, put

```math
\delta(p)=\prod_a\chi_a(\det p_{aa}),
```

where $`p_{aa}`$ is the diagonal block on $`b^{-1}(a)`$. The diagonal block maps $`p\mapsto p_{aa}`$ are group homomorphisms, so $`\delta`$ is a character of $`P_b`$. Its values have modulus $`1`$ because $`P_b`$ is finite. An empty block has determinant $`1`$ and contributes $`1`$.

For $`g\in\mathrm{GL}_J(k)`$ set $`A(g)=\rho(\phi_*s(g))`$. If $`h\in\mathrm{GL}_J(\mathcal O)`$ reduces to $`p`$, then $`s(pg)^{-1}hs(g)`$ reduces to the identity. By the hypothesis on $`x`$ and multiplicativity of $`\rho`$,

```math
\rho(\phi_*h)A(g)x=A(pg)x.
```

Taking $`h=s(p)`$ shows that $`A(p)A(g)x=A(pg)x`$ for all $`p,g\in\mathrm{GL}_J(k)`$, as required by the [criterion relating a Hall product sum to its translated parabolic sums](grh_sum_eval_gl_prod_eq_zero_iff.md).

To apply that criterion with the Hall functions $`D_a`$, use the [common Shintani lifts for determinant characters](grh_lift_det_char.md) with both finite fields equal to $`k`$ and with the [chosen character](../definitions/grh_faithful_char.md) $`\omega_k`$ on an algebraic closure $`\overline{k}`$ of $`k`$. To verify that $`\omega_k`$ is injective, let $`\ell`$ be the prime characteristic of the finite field $`k`$. The ring $`W(\overline{k})`$ of $`\ell`$-typical Witt vectors over the algebraically closed (hence perfect) field $`\overline{k}`$ is a discrete valuation ring, in particular an integral domain, and the embedding $`\mathbb F_\ell\hookrightarrow\overline{k}`$ induces an injective ring homomorphism $`\mathbb Z_\ell\cong W(\mathbb F_\ell)\hookrightarrow W(\overline{k})`$, so $`W(\overline{k})`$ has characteristic $`0`$. Let $`S`$ be the integral closure of $`\mathbb Z`$ in $`W(\overline{k})`$. Since $`S`$ is an integral domain of characteristic $`0`$ that is integral over $`\mathbb Z`$ and $`\mathbb C`$ is algebraically closed of characteristic $`0`$, the inclusion $`\mathbb Z\hookrightarrow\mathbb C`$ extends to a ring homomorphism $`\iota:S\to\mathbb C`$ (for instance by extending $`\mathbb Q\hookrightarrow\mathbb C`$ to the algebraic extension $`\mathrm{Frac}(S)/\mathbb Q`$). Its kernel meets $`\mathbb Z`$ trivially, and in an integral domain integral over $`\mathbb Z`$ only the zero ideal meets $`\mathbb Z`$ trivially, so $`\iota`$ is injective. Consider the Teichmüller map $`\alpha:\overline{k}\to W(\overline{k})`$, which preserves multiplication, $`0`$, and $`1`$, and has $`0`$-th Witt coordinate $`\alpha(z)_0=z`$ for every $`z\in\overline{k}`$. For each $`z\in\overline{k}`$, since $`z`$ is algebraic over the finite field $`k`$, the subalgebra $`k[z]`$ is finite-dimensional over $`k`$ and therefore finite; hence the monoid algebra $`\mathbb Z[k[z]]`$ (for the multiplicative monoid $`k[z]`$) is a finitely generated $`\mathbb Z`$-module, so its basis element corresponding to $`z`$ is integral over $`\mathbb Z`$. Extending $`\alpha|_{k[z]}`$ $`\mathbb Z`$-linearly gives a ring homomorphism $`\mathbb Z[k[z]]\to W(\overline{k})`$ sending that basis element to $`\alpha(z)`$, whence $`\alpha(z)\in S`$. Thus $`\iota\circ\alpha:\overline{k}\to\mathbb C`$ is a multiplicative character of $`\overline{k}`$ (mapping $`0`$ to $`0`$), and it is injective because $`\iota(\alpha(z_1))=\iota(\alpha(z_2))`$ implies $`\alpha(z_1)=\alpha(z_2)`$ by injectivity of $`\iota`$ and then $`z_1=z_2`$ on taking $`0`$-th Witt coordinates. Because an injective multiplicative character $`\overline{k}\to\mathbb C`$ exists, the chosen character $`\omega_k`$ is itself injective by its definition (and item 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md)), which supplies the required faithfulness. The equality of character labels required there is the equality of the [names](../definitions/grh_char_name.md) $`\mathrm{name}_{\omega_k}(\chi_a)`$ of $`\chi_a`$ with itself under the identity algebra map. Thus each $`D_a`$ satisfies the required self-lift condition, [common character lifts in every matrix size](../definitions/grh_lift_2.md) with coefficient semiring $`\mathbb N`$. By the evaluation of the determinant character on an invertible matrix, the product of the evaluations of the $`D_a`$ on the diagonal blocks of $`p`$ is $`\delta(p)`$. Because the fibre sizes of $`b`$ are $`m_a`$, the criterion identifies vanishing of the full weighted sum in the hypothesis with vanishing of the following parabolic sum for every $`g_0\in\mathrm{GL}_J(k)`$. Choose $`g_0`$ for which

```math
w_0=\sum_{p\in P_b}\overline{\delta(p)}A(pg_0)x\ne 0.
```

This vector lies in $`V_x`$. If $`h\in\mathrm{GL}_J(\mathcal O)`$ reduces to $`p_0\in P_b`$, the action identity sends the summand with index $`p`$ to the vector term with index $`p_0p`$. Changing variables to $`p'=p_0p`$ gives the coefficient

```math
\overline{\delta(p_0^{-1}p')}=\delta(p_0)\,\overline{\delta(p')}.
```

Consequently $`\rho(\phi_*h)w_0=\delta(p_0)w_0`$.

Write $`\lambda(i)=b(\phi^{-1}(i))`$ for the block label in $`I`$-coordinates. Reduction of an element of $`I(1)`$ is upper unitriangular and hence block upper triangular for the nondecreasing labels $`\lambda`$. Its diagonal blocks are upper unitriangular and have determinant $`1`$. The preceding transformation law therefore makes $`w_0`$ fixed by $`I(1)`$. To define a scalar function on the entire diagonal torus, extend reduction to a function $`R:F\to k`$ by setting $`R(u)=0`$ outside $`\mathcal O`$, and put

```math
\tau(u)=\prod_{i\in I}\chi_{\lambda(i)}(R(u_i)),\qquad u\in(F^\times)^I.
```

For a diagonal matrix in $`\mathrm{GL}_I(\mathcal O)`$, the entries $`u_i`$ and their inverses are integral, so each $`v(u_i)=1`$. Its residue has diagonal block determinants $`\prod_{\lambda(i)=a}\bar u_i`$. Multiplicativity of the $`\chi_a`$ and the transformation law give $`\rho(\mathrm{diag}(u))w_0=\tau(u)w_0`$.

For $`i\in I`$ and $`\varepsilon\in F^\times`$, let $`u^{(i,\varepsilon)}`$ be the tuple with entry $`\varepsilon`$ at $`i`$ and $`1`$ elsewhere. When $`v(\varepsilon)=1`$, one has $`\tau(u^{(i,\varepsilon)})=\chi_{\lambda(i)}(\bar\varepsilon)`$. Suppose a permutation $`\pi`$ of $`I`$ preserves these values, in the sense that $`\tau(u^{(i,\varepsilon)})=\tau(u^{(\pi(i),\varepsilon)})`$ for all such $`i,\varepsilon`$. Every nonzero residue has an integral lift of valuation $`1`$, since an integral element reduces to zero exactly when its valuation is strictly less than $`1`$. Thus $`\chi_{\lambda(i)}`$ and $`\chi_{\lambda(\pi(i))}`$ agree on $`k^\times`$. Since the characters are pairwise distinct, $`\lambda(\pi(i))=\lambda(i)`$ for every $`i`$. The permutation matrix taking the $`i`$th basis vector to the $`\pi(i)`$th is integral, since permutation matrices lie in the general linear group over every subring, and its reduction preserves each block. The transformation law shows that this matrix acts on $`w_0`$ by a scalar.

Apply the [existence of an exponent of prescribed unit type and a sorted Iwahori eigenvector](grh_exists_sorted_of_type.md) to $`w_0`$ and $`\tau`$. The preceding arguments give its fixed-vector, diagonal-action, and permutation-action hypotheses. The finite-dimensionality hypothesis applies to $`(V_{w_0})^{I(1)}`$, and the valuation of $`\varpi`$, smoothness, unitarity, and $`w_0\ne 0`$ give the other hypotheses. The lemma yields characters $`\eta_i:F^\times\to\mathbb C^\times`$ with

```math
\eta_i(t)=\tau(u^{(i,t)})=\chi_{\lambda(i)}(\bar t)\qquad\text{whenever }v(t)=1,
```

and a permutation $`\sigma`$ of $`I`$ such that $`i\mapsto |\eta_{\sigma(i)}(\varpi)|`$ is nonincreasing. It also gives a vector $`y\in V_{w_0}`$ that is an $`I(1)`$-eigenvector [↗](../definitions/grh_is_iwahori_eigen.md) for the [torus character attached to](../definitions/grh_torus_char_2.md) the family $`\theta_i=\eta_{\sigma(i)}`$. By those definitions, $`y`$ is nonzero, is fixed by $`I(1)`$, and satisfies the displayed eigenvector equation with the factor $`|u_i|_F^{N-1-i}`$ in each coordinate. The span $`V_x`$ is stable under $`G`$ because translating any orbit vector of $`x`$ gives another orbit vector of $`x`$. As $`w_0\in V_x`$, this gives $`y\in V_{w_0}\subseteq V_x`$.

Finally, for each $`t\in F^\times`$ with $`v(t)=1`$, reindex the polynomial product by $`\sigma`$ and then group the factors by $`\lambda`$. This gives

```math
\prod_{i\in I}\bigl(X-\theta_i(t)\bigr)
=\prod_{j\in I}\bigl(X-\chi_{\lambda(j)}(\bar t)\bigr)
=\prod_{a=0}^{r-1}\bigl(X-\chi_a(\bar t)\bigr)^{m_a},
```

since $`\phi`$ identifies the fibre of $`b`$ over $`a`$ with the fibre of $`\lambda`$ over $`a`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Iwahori/ExponentOfLabel.lean#L20-L56)

```lean
/-- Let ρ be smooth unitary, cyclic subrepresentations having finite-dimensional I₁-invariants;
χ_a distinct, ∑m_a = N, Y = ∏_a (χ_a∘det in dimension m_a), x fixed by 1+𝔭M_N(𝒪), ∑ conj
Y(g) g x ≠ 0. Then translates of x span a ξ-eigenvector, |ξ_i(ϖ)| non-increasing, ξ_i = χ_a
on units m_a times.

Known result: Exponents, U-operators and spherical vectors at pro-p Iwahori level; conjugacy in I t
I. -/
lemma exists_sorted_of_detChar {F} [Field F] [Valued F _] [CompactSpace 𝒪[F]] {N} {ρ : Rep ℂ (GL
  (Fin N) F)} [IsSmoothRep ρ.ρ] {ϖ B x} (hϖ : v ϖ.1 = .exp (-1)) [∀ x, Module.Finite ℂ ((cyclicSpan
  ρ.ρ x).submoduleOf (levelSpace ρ.ρ proIwahori 1))] (hB : IsUnitary ρ.ρ B) {n r χ} [Fintype n] (e :
  n ≃ _) (hχ : Injective χ) {m : Fin r → _} (hm : ∑ a, m a = N) (hx : ∀ k, intGL.map (residue 𝒪[F])
  k = 1 → ρ (reindexGL e k.1) x = x) {s : _ → _} (_ : ∀ g, intGL.map (residue _) (s g) = g) (h : ∑ᶠ
  g, star ((∏ a, (detChar (χ a)).rankPart (m a)).evalGL g) • ρ (reindexGL e (s g).1) x ≠ 0) : ∃ y ∈
  cyclicSpan ρ.ρ x, ∃ θ, IsIwahoriEigen ρ (torusChar θ) y ∧ (Antitone fun i ↦ ‖(θ i ϖ : ℂ)‖) ∧ ∀ t
  (h : v t.1 = 1), ∏ i, (X - C (θ i t).1) = ∏ a, (X - C (χ a (residue 𝒪[F] ⟨t, h.le⟩))) ^ m a := by
  let := e.linearOrder
  obtain ⟨b, hb, rfl⟩ : ∃ b, Monotone b ∧ (card {i // b i = ·}) = m := ⟨_, (Tuple.monotone_sort
    (_ ∘ equivOfCardEq (by simp_all))).comp (by tauto), funext fun a ↦ (card_congr
    ((e.trans (.trans ..)).subtypeEquivOfSubtype.trans (.sigmaSubtype a))).trans (card_fin _)⟩
  have H g z w := by simpa [inv_mul_eq_one] using hx ((s w)⁻¹ * (g * z))
  choose _ h using by simpa using (sum_evalGL_prod_eq_zero_iff b (fun _ ↦
    lift_detChar (faithfulChar 𝓀[F]) rfl) _ (by grind)).2.mt h
  set y : ρ := Finset.sum ..
  have hu g : (BlockTriangular _ e → _ = (∏ i, χ (b i) (intGL.map (residue _) g i i)) • y) ∧ (_ →
    ∃ c, ρ (reindexGL e g) y = c • y) := (fun E : ∀ h, _ = (∏ a, χ a (blockHom b a ⟨intGL.map
    (residue _) g, h⟩).1.det) • y ↦ ⟨fun h ↦ (E fun _ _ c ↦ h (hb.reflect_lt c)).trans (by
    rw [← prod_fiberwise b]; congr!; rw [det_of_isUpperTriangular h.submatrix, map_prod]; congr!
    omega), (⟨_, E ·⟩)⟩) fun h ↦ by simpa [y, Finset.smul_sum, smul_smul, *] using .symm (sum_equiv
    (.mulLeft ⟨_, h⟩⁻¹) _ _ (by simp [inv_apply', mul_assoc, star_apply', starRingEnd_apply]))
  replace hu g (h : g ∈ intGL ..) := by
    simpa [↓(reindexGL e).apply_symm_apply, reindex_equiv e.symm, reindexGL, parabolic,
      BlockTriangular] using (hu ⟨(reindexGL e).symm g, h.elim (⟨reindexGL e.symm ·, · ▸ rfl⟩)⟩)
  lift ⇑(residue 𝒪[F]) to F → 𝓀[F] using ⟨⟩ with R hR
  have k a m := congr($hR ⟨a, m⟩).trans ∘ residue_eq_one_iff_lt.2
  have ⟨_, _, _, σ, hs, z, hz, Z⟩ :=
    exists_sorted_of_type hϖ (by simp_all [mem_proIwahori_iff_blockParahoric, mem_blockParahoric,
    mem_intGL]) (fun _ o ↦ (hu _ o).1 (by simp_all [ne_of_gt])) (fun σ o ↦ (hu _
    (permGL_mem_intGL σ)).2 fun i j _ ↦ by simp [show σ.symm i ≠ j by grind [hχ (ext
    ((surjective_units_map_of_local_ringHom _ residue_surjective inferInstance).forall.2 fun a ↦ by
       simpa [mulSingle_apply, apply_ite, ← hR, *] using! o j (a.map _) ((Valuation.integer.integers
         _).valuation_unit _)))]]) hB h
  exact ⟨z, span_le.2 (by simp [y, sum_smul_mem, ← Module.End.mul_apply, ← map_mul,
    mem_span_of_mem]) hz, _, Z, hs, fun t h ↦ by simpa [mulSingle_apply, apply_ite, *] using
    (((σ.trans e.symm).prod_comp _).trans (prod_fiberwise' b fun a ↦ X - C (χ a _)).symm)⟩
```
