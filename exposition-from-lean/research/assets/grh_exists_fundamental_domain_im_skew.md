---
type: lemma
title: "Fundamental domain for scaled imaginary parts of skew algebraic integers"
status: draft
source:
  kind: note
depends_on: [grh_abs_discr_eq_discr_sq, grh_exists_i_c0]
uses_definitions: [grh_stably_unram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.exists_fundamental_domain_im_skew"
  module: "Lib.General.NumberTheory.FundamentalDomains"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/FundamentalDomains.lean"
  lines: "56-74"
  statement_hash: "c6783d9bfa32"
  proof_hash: "fcb68a14adaa"
---

## Statement

Let $`E`$ be a CM number field containing a primitive $`5040`$th root of unity, that is, a [stably unramified](../definitions/grh_stably_unram.md) CM field. Write $`V_E^\infty`$ for the set of infinite places of $`E`$, and let $`\Phi_v\colon E\hookrightarrow\mathbb C`$ be the chosen complex embedding inducing $`v`$ for each $`v\in V_E^\infty`$. Let $`t\colon V_E^\infty\to\mathbb R`$ satisfy $`t(v)\ne0`$ for every $`v\in V_E^\infty`$. Define the additive subgroup

```math
L=\{(t(v)\mathrm{Im}\Phi_v(s))_{v\in V_E^\infty}:s\in\mathcal O_E,\ \bar s=-s\}\subseteq\mathbb R^{V_E^\infty},
```

where $`\bar s`$ denotes CM conjugation. There exists a measurable set $`F\subseteq\mathbb R^{V_E^\infty}`$ whose real-valued volume is

```math
\left(\prod_{v\in V_E^\infty}|t(v)|\right)\sqrt{\sqrt{|\mathrm{disc}(E)|}},
```

and such that for every $`x\in\mathbb R^{V_E^\infty}`$ there is exactly one $`\ell\in L`$ with $`\ell+x\in F`$. The volume is taken with respect to product Lebesgue measure, with the convention that an infinite measure has real value zero.

## Proof

Let $`K=E^+`$ be the maximal real subfield. By [the existence of an element of square](grh_exists_i_c0.md) $`-1`$ in a stably unramified CM field, there is an element $`\iota\in\mathcal O_E`$ with $`\iota^2=-1`$ and $`\bar\iota=-\iota`$. Its inverse is $`-\iota`$. If $`s\in\mathcal O_E`$ satisfies $`\bar s=-s`$, then $`\iota^{-1}s`$ is integral and fixed by conjugation, so it lies in $`\mathcal O_K`$. Here we use that the fixed field is $`K`$ and that an element of $`K`$ integral over $`\mathbb Z`$ lies in $`\mathcal O_K`$. Conversely, for every $`a\in\mathcal O_K`$, the element $`\iota a`$ is integral and satisfies $`\overline{\iota a}=-\iota a`$. Thus the skew algebraic integers are exactly $`\iota\mathcal O_K`$.

Put $`\sigma_v=\Phi_v|_K`$, viewed as a real embedding since $`K`$ is totally real. Each real embedding of $`K`$ has two extensions to $`E`$ because $`E/K`$ is quadratic and separable. Complex conjugation interchanges them because $`E`$ has no real embeddings. The two extensions therefore give one infinite place of $`E`$, so the $`\sigma_v`$ enumerate the real embeddings of $`K`$ exactly once. Since $`\Phi_v(\iota)^2=-1`$, we have $`\Phi_v(\iota)=\varepsilon_v i`$ for some $`\varepsilon_v\in\{1,-1\}`$. It follows that

```math
 t(v)\mathrm{Im}\Phi_v(\iota a)=t(v)\varepsilon_v\sigma_v(a)
 \qquad(a\in\mathcal O_K).
```

Choose an integral basis $`b_1,\ldots,b_d`$ of $`K`$, so $`d=[K:\mathbb Q]=|V_E^\infty|`$. Let $`A`$ be the real matrix with entries $`A_{vj}=\sigma_v(b_j)`$. The formula for the field trace as the sum over embeddings gives

```math
 (A^{\mathsf T}A)_{jk}=\sum_{v\in V_E^\infty}\sigma_v(b_jb_k)=\mathrm{Tr}_{K/\mathbb Q}(b_jb_k).
```

The determinant of this trace matrix is $`\mathrm{disc}(K)`$ by the definition of the field discriminant in an integral basis. It is nonzero by nondegeneracy of the trace pairing for the separable extension $`K/\mathbb Q`$. Consequently $`A`$ is invertible and $`|\det A|=\sqrt{|\mathrm{disc}(K)|}`$. Let $`D`$ be the diagonal map on $`\mathbb R^{V_E^\infty}`$ with entries $`t(v)\varepsilon_v`$, and put $`B=DA`$. All the diagonal entries are nonzero, so $`B`$ is invertible. The coordinate formula above and the integral basis give $`L=B\mathbb Z^d`$.

Take $`F=B([0,1)^d)`$. The half-open cube is Borel, and its image under the linear homeomorphism $`B`$ is Borel. Given $`x\in\mathbb R^{V_E^\infty}`$, put $`y=B^{-1}x`$. Taking $`m_j=-\lfloor y_j\rfloor`$ gives $`m\in\mathbb Z^d`$ and $`y+m\in[0,1)^d`$, hence $`Bm+x\in F`$. For each coordinate, the condition $`0\le y_j+m_j<1`$ forces $`m_j=-\lfloor y_j\rfloor`$. Since each element of $`L`$ has a unique form $`Bm`$ with $`m\in\mathbb Z^d`$, this proves the required uniqueness for every $`x`$.

The cube has volume one. Linear change of variables gives $`F`$ the finite volume

```math
 |\det B|=|\det D|\,|\det A|=\left(\prod_{v\in V_E^\infty}|t(v)|\right)\sqrt{|\mathrm{disc}(K)|}.
```

Finally, [the discriminant formula for a CM field containing a primitive](grh_abs_discr_eq_discr_sq.md) $`5040`$th root of unity gives $`|\mathrm{disc}(E)|=\mathrm{disc}(K)^2`$ under the stated root-of-unity hypothesis. Taking two successive nonnegative square roots gives $`\sqrt{\sqrt{|\mathrm{disc}(E)|}}=\sqrt{|\mathrm{disc}(K)|}`$, which yields the stated formula.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/FundamentalDomains.lean#L56-L74)

```lean
/-- For E stably unramified and nonzero reals t_v, the group of vectors (t_v Im Φ_v(s))_v, s an
integer of E with s̄ = −s, has a measurable fundamental domain in ℝ^(infinite places) of
volume ∏|t_v|·√|disc E⁺|. -/
lemma Filling.exists_fundamental_domain_im_skew [StablyUnram E] (t : _ → ℝ) (ht : ∀ v, t v ≠ 0) :
  ∃ F, MeasurableSet F ∧
  volume.real F = (∏ v, |t v|) * √√|NumberField.discr E| ∧ ∀ x, ∃! l : (skewAdjoint (𝓞 E)).map
  (.mk' (fun s v ↦ t v * (Φ v s.val).im) (by simp [funext_iff, mul_add])), l.1 + x ∈ F := by
  obtain ⟨⟨ι, _, h⟩, f, hf, _⟩ := ‹StablyUnram E›.exists_i_c₀,
    exists_mixedEquiv_maximalReal (E := E)
  have {v} : (Φ v ι.val).re = 0 ∧ |(Φ v ι).im| = 1 := by
    cases mul_self_eq_mul_self_iff.1 (by simp [h, ← map_mul] : Φ v ι * _ = _ * .I) <;> aesop
  have k := isUnit_of_mul_isUnit_left (h.1 ▸ isUnit_neg_one)
  refine ⟨_, ?_, ?_, ((Equiv.subtypeEquivRight fun l ↦ .trans ?_ k.unit.mulLeft.exists_congr_right
    ).existsUnique_congr_right.1 <| exist_unique_vadd_mem_fundamentalDomain (((latticeBasis _).map
    f).map ((diagonal fun v ↦ t v * (Φ v ι).im).toLin'.equivOfDetNeZero
    (by simp_all [prod_eq_zero_iff, ← abs_pos]))) ·)⟩
  repeat (try erw [← map_fundamentalDomain, Measure.real, volume.addHaar_image_linearMap, ←
    hf.measure_preimage, ← map_fundamentalDomain, f.preimage_image]) <;> simp [← Int.cast_abs,
    abs_discr_eq_discr_sq, Real.sqrt_sq_eq_abs, norm, k.ne_zero, *, abs_prod, prod_nonneg,
    fundamentalDomain_measurableSet, volume_fundamentalDomain_latticeBasis, ← ZSpan.map,
    mem_span_latticeBasis, funext_iff, mul_assoc, skewAdjoint.mem_iff]
  simp [star, IsCMField.ringOfIntegersComplexConj_eq_self_iff, ← funext_iff]; rfl
```
