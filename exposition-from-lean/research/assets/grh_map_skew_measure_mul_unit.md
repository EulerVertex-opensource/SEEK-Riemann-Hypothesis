---
type: lemma
title: "Scaling of skew Haar measure under multiplication by a self-adjoint unit"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_place_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Place.map_skewMeasure_mul_unit"
  module: "Lib.General.Measure.Place"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Measure/Place.lean"
  lines: "153-160"
  statement_hash: "667d09ca86b1"
  proof_hash: "5286e134cd04"
---

## Statement

Let $`A`$ be a commutative ring with involution $`x\mapsto\bar x`$, equipped with a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$. Write $`A^-=\{x\in A:\bar x=-x\}`$ for the set of skew-adjoint elements with its induced measurable structure, $`\mathrm{vol}_{A^-}`$ for its additive Haar measure supplied by $`P`$, and $`\mathrm{mod}_A\colon A\to[0,\infty]`$ for the modulus. Let $`\tau`$ be the trace-one element supplied by $`P`$, so that $`\tau+\bar\tau=1`$, and write $`x-\bar x\in A^-`$ for the skew part of $`x`$. For every unit $`u\in A^\times`$ whose underlying element satisfies $`\bar u=u`$, the map $`f_u\colon A^-\to A^-`$ given by $`f_u(\beta)=\tau u\beta-\overline{\tau u\beta}`$ satisfies

```math
(f_u)_*\mathrm{vol}_{A^-}=\bigl(\mathrm{mod}_A(u)^{1/2}\bigr)^{-1}\,\mathrm{vol}_{A^-}.
```

The power is the extended nonnegative real power with real exponent $`1/2`$, and the scalar multiplies the measure.

## Proof

Since $`\bar u=u`$ and $`\bar\beta=-\beta`$ for every $`\beta\in A^-`$, we have $`\overline{\tau u\beta}=-\bar\tau u\beta`$ and hence $`f_u(\beta)=(\tau+\bar\tau)u\beta=u\beta`$. Because $`A`$ is a topological ring with continuous involution and carries its Borel $`\sigma`$-algebra, the map $`x\mapsto\tau ux-\overline{\tau ux}`$ is continuous on $`A`$, so its restriction $`f_u\colon A^-\to A^-`$ is measurable for the induced measurable structure. Moreover, $`A`$ is locally compact and Polish (in particular Hausdorff), so $`A^-=\{x\in A:\bar x=-x\}`$ is closed in $`A`$ and therefore locally compact and Polish (hence second-countable and $`\sigma`$-compact); consequently its additive Haar measure $`\mathrm{vol}_{A^-}`$ is $`\sigma`$-finite, and both $`\mathrm{vol}_{A^-}`$ and its pushforward $`\eta=(f_u)_*\mathrm{vol}_{A^-}`$ are $`s`$-finite.

Let $`\delta\in A^\times`$ be the skew unit of $`P`$ (so $`\bar\delta=-\delta`$), let $`\mu`$ be the volume measure on $`A`$, and let $`F\colon A^-\times A^-\to A`$ be the map $`F(s,t)=\tau\delta^{-1}s+t`$. By the axioms of $`P`$, $`F`$ is measurable and satisfies $`F_*(\mathrm{vol}_{A^-}\otimes\mathrm{vol}_{A^-})=\mu`$. Writing $`m_u\colon A\to A`$ for multiplication by $`u`$, which is continuous and hence Borel measurable, we have $`F(f_u(s),f_u(t))=\tau\delta^{-1}(us)+ut=u(\tau\delta^{-1}s+t)=m_u(F(s,t))`$ for all $`(s,t)\in A^-\times A^-`$. Applying the matrix-scaling axiom of $`P`$ to a one-element index set $`I`$ and the $`1\times 1`$ matrix $`(u)`$ (whose determinant is the unit $`u`$) under the volume-preserving identification $`A^I\cong A`$ yields $`(m_u)_*\mu=\mathrm{mod}_A(u)^{-1}\mu`$. Since $`\mathrm{vol}_{A^-}`$ is $`s`$-finite and $`f_u`$ is measurable, $`\eta\otimes\eta=(f_u\times f_u)_*(\mathrm{vol}_{A^-}\otimes\mathrm{vol}_{A^-})`$, and pushing forward by $`F`$ gives

```math
F_*(\eta\otimes\eta) = (F\circ(f_u\times f_u))_*(\mathrm{vol}_{A^-}\otimes\mathrm{vol}_{A^-}) = (m_u\circ F)_*(\mathrm{vol}_{A^-}\otimes\mathrm{vol}_{A^-}) = (m_u)_*\mu = \mathrm{mod}_A(u)^{-1}\mu = F_*\bigl(\mathrm{mod}_A(u)^{-1}(\mathrm{vol}_{A^-}\otimes\mathrm{vol}_{A^-})\bigr).
```

To cancel $`F_*`$, define $`G\colon A\to A^-\times A^-`$ by $`G(x)=\bigl(\delta(x+\bar x),\,x-\tau(x+\bar x)\bigr)`$. Both coordinates lie in $`A^-`$: from $`\bar\delta=-\delta`$ we get $`\overline{\delta(x+\bar x)}=\bar\delta(\bar x+x)=-\delta(x+\bar x)`$, and from $`\tau+\bar\tau=1`$ we get $`\overline{x-\tau(x+\bar x)}=\bar x-(1-\tau)(x+\bar x)=-(x-\tau(x+\bar x))`$. Since $`A`$ is a topological ring with continuous involution and carries its Borel $`\sigma`$-algebra, both coordinate maps $`A\to A`$ are continuous and hence Borel measurable, so $`G`$ is continuous and measurable for the product of the induced measurable structures on $`A^-`$. Applying the involution to $`\delta\delta^{-1}=1`$ gives $`(-\delta)\overline{\delta^{-1}}=1`$, hence $`\overline{\delta^{-1}}=-\delta^{-1}`$. Thus for every $`(s,t)\in A^-\times A^-`$,

```math
F(s,t)+\overline{F(s,t)} = (\tau\delta^{-1}s+t)+(\bar\tau\delta^{-1}s-t) = (\tau+\bar\tau)\delta^{-1}s = \delta^{-1}s,
```

whence $`\delta\bigl(F(s,t)+\overline{F(s,t)}\bigr)=s`$ and $`F(s,t)-\tau\bigl(F(s,t)+\overline{F(s,t)}\bigr)=t`$, so $`G\circ F=\mathrm{id}_{A^-\times A^-}`$ (and direct substitution likewise gives $`F\circ G=\mathrm{id}_A`$). Pushing the equality of $`F`$-pushforwards forward by the measurable map $`G`$ yields $`\eta\otimes\eta=\mathrm{mod}_A(u)^{-1}(\mathrm{vol}_{A^-}\otimes\mathrm{vol}_{A^-})`$.

Finally, for every measurable set $`E\subseteq A^-`$, since $`\eta`$ and $`\mathrm{vol}_{A^-}`$ are $`s`$-finite, evaluating both sides on $`E\times E`$ gives

```math
\eta(E)^2 = (\eta\otimes\eta)(E\times E) = \mathrm{mod}_A(u)^{-1}(\mathrm{vol}_{A^-}\otimes\mathrm{vol}_{A^-})(E\times E) = \mathrm{mod}_A(u)^{-1}\mathrm{vol}_{A^-}(E)^2 = \Bigl(\bigl(\mathrm{mod}_A(u)^{1/2}\bigr)^{-1}\mathrm{vol}_{A^-}(E)\Bigr)^2,
```

where the last step uses $`\bigl((a^{1/2})^{-1}\bigr)^2=\bigl((a^{1/2})^2\bigr)^{-1}=a^{-1}`$ for all $`a\in[0,\infty]`$. Since squaring is injective on $`[0,\infty]`$, it follows that $`\eta(E)=\bigl(\mathrm{mod}_A(u)^{1/2}\bigr)^{-1}\mathrm{vol}_{A^-}(E)`$ for every measurable $`E\subseteq A^-`$, which is the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Measure/Place.lean#L153-L160)

```lean
/-- For a unit u with ū = u, the image of the Haar measure ν on the skew elements under
multiplication by u (written as the skew projection of τuβ) is md(u)^{−1/2} ν. -/
lemma map_skewMeasure_mul_unit (h : star u.1 = u) : skewMeasure.map (skewPart <| P.τ * u * ·.1) =
  (P.md u ^ (2⁻¹ : ℝ))⁻¹ • skewMeasure := by
  ext; apply rpow_left_injective two_ne_zero; simp [↓mul_pow, ← inv_rpow, ↓← rpow_mul_natCast, sq,
    ← prod_prod]; refine congr($((measurePreserving_split.1.measurableEmbedding fun a b e ↦ by grind
    [by simpa using (star_inj.2 e)]).map_injective
    ((measurePreserving_split.smul_measure (_ : ℝ≥0∞)).2.trans ?_).symm) _)
  simp (disch := with_unfolding_all fun_prop) [map_prod_map, ↓← map_mul_volume,
    ← measurePreserving_split.2, Measure.map_map, comp_def]; grind
```
