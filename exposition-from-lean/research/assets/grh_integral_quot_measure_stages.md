---
type: lemma
title: "Unfolding a quotient integral in stages"
status: draft
source:
  kind: note
depends_on: [grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_subgroup_qms, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "integral_quotMeasure_stages"
  module: "Lib.Adelic.QuotientMeasure.CocompactIntegrable"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/QuotientMeasure/CocompactIntegrable.lean"
  lines: "41-49"
  statement_hash: "ea37767c9fd8"
  proof_hash: "dce96f34fa58"
---

## Statement

Let $`G`$ and $`H`$ be second-countable, locally compact Hausdorff topological groups with their Borel measurable spaces, and let $`V`$ be a real normed space with its Borel measurable space. Let $`\Gamma\leq G`$ and $`\Lambda\leq H`$ be discrete in their induced topologies, and let $`\nu`$ be a Haar measure on $`H`$. For either subgroup $`N`$ of its ambient group $`K`$, write $`\beta_N\eta`$ for the [cutoff-weighted measure](../definitions/grh_subgroup_qms.md) on $`K`$ obtained from $`\eta`$ by weighting it with the chosen measurable cutoff $`\beta_N:K\to[0,\infty]`$ satisfying $`\sum_{n\in N}\beta_N(nk)=1`$ for every $`k\in K`$.

Let $`Z`$ be a measurable space, let $`m`$ be an s-finite measure on $`Z`$, and let $`\mu`$ be a measure on $`G`$. Here s-finite means a countable sum of finite measures. Let $`T:Z\to G`$ and let $`i:H\to G`$ be an injective homomorphism. Assume that $`(z,h)\mapsto i(h)T(z)`$ is measure preserving from $`(Z\times H,m\otimes\nu)`$ to $`(G,\mu)`$ and that $`i(\Lambda)=\Gamma`$.

For every measurable $`F:G\to V`$ satisfying $`F(\gamma g)=F(g)`$ for all $`\gamma\in\Gamma`$ and $`g\in G`$ (that is, left invariant under $`\Gamma`$), assume that $`F`$ is integrable with respect to $`\beta_\Gamma\mu`$. Then the function

```math
f(z)=\int_H F(i(h)T(z))\,d(\beta_\Lambda\nu)(h)
```

is integrable with respect to $`m`$, and

```math
\int_G F(g)\,d(\beta_\Gamma\mu)(g)=\int_Z f(z)\,dm(z).
```

The integrals are Bochner integrals, with the convention that they are zero for nonintegrable integrands and when the target space $`V`$ is incomplete. The definition of $`f`$ covers every $`z\in Z`$.

## Proof

If $`V`$ is not complete, all Bochner integrals vanish by convention, $`f=0`$, and there is nothing to prove; so assume $`V`$ is complete.

Since $`G`$ and $`H`$ are locally compact, second-countable Hausdorff topological groups with their Borel measurable structures and $`\Gamma\le G`$, $`\Lambda\le H`$ are discrete in their subspace topologies, [cutoffs for discrete subgroups, part 3](grh_adelic_cutoff_finite_volume_level.md) guarantees that cutoffs exist for both $`\Gamma`$ on $`G`$ and $`\Lambda`$ on $`H`$. Hence the chosen measurable functions $`\beta_\Gamma`$ and $`\beta_\Lambda`$ satisfy $`\sum_{\gamma\in\Gamma}\beta_\Gamma(\gamma g)=1`$ for all $`g\in G`$ and $`\sum_{\lambda\in\Lambda}\beta_\Lambda(\lambda h)=1`$ for all $`h\in H`$. Because $`\Gamma`$ and $`\Lambda`$ are discrete in second-countable spaces, they are countable, so their counting measures $`\#_\Gamma`$ and $`\#_\Lambda`$ are $`\sigma`$-finite (hence s-finite), and every subset of $`\Lambda`$ is Borel measurable. Since $`H`$ is locally compact and second countable, it is $`\sigma`$-compact, and the Haar measure $`\nu`$ is finite on compact sets, hence $`\sigma`$-finite. Because $`1\in\Lambda`$ and $`\beta_\Lambda\ge 0`$, we have $`\beta_\Lambda(h)\le\sum_{\lambda\in\Lambda}\beta_\Lambda(\lambda h)=1`$ for every $`h\in H`$, so $`\beta_\Lambda\nu\le\nu`$ is also $`\sigma`$-finite (and in particular s-finite).

For each $`\lambda\in\Lambda`$, left multiplication $`h\mapsto\lambda h`$ is continuous, hence Borel measurable on $`H`$; for any Borel set $`E\subseteq H`$, its preimage under $`(h,\lambda)\mapsto\lambda h`$ is $`\bigcup_{\lambda\in\Lambda}(\lambda^{-1}E\times\{\lambda\})`$, a countable union of measurable rectangles, so $`(h,\lambda)\mapsto\lambda h`$ is measurable from $`H\times\Lambda`$ to $`H`$. For any measurable function $`b:H\to[0,\infty]`$, Tonelli's theorem for the $`\sigma`$-finite measures $`\beta_\Lambda\nu`$ and $`\#_\Lambda`$, left invariance of the Haar measure $`\nu`$ under $`h\mapsto\lambda^{-1}h`$, Tonelli's theorem for the countable sum over $`\Lambda`$, and reindexing by the bijection $`\lambda\mapsto\lambda^{-1}`$ of $`\Lambda`$ give

```math
\begin{aligned}
\int_{H\times\Lambda} b(\lambda h)\,d\bigl((\beta_\Lambda\nu)\otimes\#_\Lambda\bigr)(h,\lambda)
&=\sum_{\lambda\in\Lambda}\int_H b(\lambda h)\,\beta_\Lambda(h)\,d\nu(h)\\
&=\sum_{\lambda\in\Lambda}\int_H b(h)\,\beta_\Lambda(\lambda^{-1}h)\,d\nu(h)\\
&=\int_H b(h)\left(\sum_{\lambda\in\Lambda}\beta_\Lambda(\lambda^{-1}h)\right)d\nu(h)
=\int_H b(h)\,d\nu(h),
\end{aligned}
```

where the inner sum equals $`\sum_{\lambda\in\Lambda}\beta_\Lambda(\lambda h)=1`$ by the cutoff identity for $`\beta_\Lambda`$. Specializing to $`b=\mathbf{1}_E`$ for Borel sets $`E\subseteq H`$ shows that $`(h,\lambda)\mapsto\lambda h`$ pushes $`(\beta_\Lambda\nu)\otimes\#_\Lambda`$ forward to $`\nu`$.

Set $`Z'=Z\times H`$, $`m'=m\otimes(\beta_\Lambda\nu)`$, and $`T'(z,h)=i(h)T(z)`$. Since $`m`$ is s-finite and $`\beta_\Lambda\nu`$, $`\#_\Lambda`$ are $`\sigma`$-finite, $`m'`$ is s-finite and the threefold product measure is associative. Integrating the $`H`$-section pushforward above against $`m`$ via Tonelli's theorem shows that $`((z,h),\lambda)\mapsto(z,\lambda h)`$ is measurable and pushes $`m'\otimes\#_\Lambda`$ forward to $`m\otimes\nu`$. Composing with the measure-preserving (hence measurable) map $`T':(Z\times H,m\otimes\nu)\to(G,\mu)`$ and using that $`i`$ is a homomorphism, the map

```math
((z,h),\lambda)\longmapsto i(\lambda)\,T'(z,h)=i(\lambda h)\,T(z)
```

is measurable and pushes $`m'\otimes\#_\Lambda`$ forward to $`\mu`$.

Now let $`A\subseteq V`$ be any Borel set. Since $`F:G\to V`$ and $`\beta_\Gamma:G\to[0,\infty]`$ are measurable, $`g\mapsto\beta_\Gamma(g)\,\mathbf{1}_A(F(g))`$ is nonnegative and measurable on $`G`$. By the definition of $`\beta_\Gamma\mu`$, the pushforward identity just established, and Tonelli's theorem for the s-finite measures $`m'`$ and $`\#_\Lambda`$,

```math
\begin{aligned}
(\beta_\Gamma\mu)\bigl(F^{-1}(A)\bigr)
&=\int_G \beta_\Gamma(g)\,\mathbf{1}_A(F(g))\,d\mu(g)\\
&=\int_{Z'\times\Lambda}\beta_\Gamma\bigl(i(\lambda)T'(z,h)\bigr)\,\mathbf{1}_A\bigl(F(i(\lambda)T'(z,h))\bigr)\,d(m'\otimes\#_\Lambda)((z,h),\lambda)\\
&=\int_{Z'}\sum_{\lambda\in\Lambda}\beta_\Gamma\bigl(i(\lambda)T'(z,h)\bigr)\,\mathbf{1}_A\bigl(F(i(\lambda)T'(z,h))\bigr)\,dm'(z,h).
\end{aligned}
```

Since $`i(\Lambda)=\Gamma`$, every $`i(\lambda)`$ lies in $`\Gamma`$, so left $`\Gamma`$-invariance of $`F`$ gives $`F(i(\lambda)T'(z,h))=F(T'(z,h))`$. Moreover, $`i`$ is injective and $`i(\Lambda)=\Gamma`$, so $`i|_\Lambda:\Lambda\to\Gamma`$ is a bijection and therefore $`\sum_{\lambda\in\Lambda}\beta_\Gamma(i(\lambda)T'(z,h))=\sum_{\gamma\in\Gamma}\beta_\Gamma(\gamma T'(z,h))=1`$ for every $`(z,h)\in Z'`$. Hence

```math
(\beta_\Gamma\mu)\bigl(F^{-1}(A)\bigr)=\int_{Z'}\mathbf{1}_A\bigl(F(T'(z,h))\bigr)\,dm'(z,h)=m'\bigl((F\circ T')^{-1}(A)\bigr).
```

Thus $`F`$ under $`\beta_\Gamma\mu`$ and $`F\circ T'`$ under $`m'`$ have the same Borel pushforward measure $`\lambda_F`$ on $`V`$. Because $`F`$ is $`(\beta_\Gamma\mu)`$-integrable, $`F`$ maps a $`(\beta_\Gamma\mu)`$-full-measure set into a separable closed subspace $`V_0\subseteq V`$ and satisfies $`\int_G\|F\|\,d(\beta_\Gamma\mu)<\infty`$. Since $`V_0`$ is closed (hence Borel) and $`F\circ T'`$ is Borel measurable with pushforward $`\lambda_F`$, we have $`m'((F\circ T')^{-1}(V\setminus V_0))=(\beta_\Gamma\mu)(F^{-1}(V\setminus V_0))=0`$, so $`F\circ T'`$ is $`m'`$-a.e. strongly measurable, and $`\int_{Z'}\|F\circ T'\|\,dm'=\int_V\|v\|\,d\lambda_F(v)=\int_G\|F\|\,d(\beta_\Gamma\mu)<\infty`$. Consequently $`F\circ T'`$ is Bochner integrable with respect to $`m'`$, and both Bochner integrals equal $`\int_V v\,d\lambda_F(v)`$, so

```math
\int_{Z'} F\circ T'\,dm'=\int_G F\,d(\beta_\Gamma\mu).
```

Finally, write $`m=\sum_{j=1}^\infty m_j`$ as a countable sum of finite measures on $`Z`$. Then $`m'=\sum_{j=1}^\infty(m_j\otimes\beta_\Lambda\nu)`$, so $`\sum_{j=1}^\infty\int_{Z\times H}\|F\circ T'\|\,d(m_j\otimes\beta_\Lambda\nu)=\int_{Z'}\|F\circ T'\|\,dm'<\infty`$. For each $`j`$, $`F\circ T'`$ is integrable with respect to the product of the finite measure $`m_j`$ and the $`\sigma`$-finite measure $`\beta_\Lambda\nu`$. By Fubini's theorem for Bochner integrals on each $`(Z\times H,m_j\otimes\beta_\Lambda\nu)`$, the section $`h\mapsto F(i(h)T(z))`$ is $`(\beta_\Lambda\nu)`$-integrable for $`m_j`$-a.e. $`z\in Z`$ (hence for $`m`$-a.e. $`z\in Z`$), and the function $`f(z)=\int_H F(i(h)T(z))\,d(\beta_\Lambda\nu)(h)`$—defined for every $`z\in Z`$ by setting the integral to $`0`$ on the $`m`$-null set where the section fails to be $`(\beta_\Lambda\nu)`$-integrable, by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md)—is $`m_j`$-integrable with $`\int_Z f\,dm_j=\int_{Z\times H} F\circ T'\,d(m_j\otimes\beta_\Lambda\nu)`$ and $`\int_Z\|f\|\,dm_j\le\int_{Z\times H}\|F\circ T'\|\,d(m_j\otimes\beta_\Lambda\nu)`$. Choosing a strongly measurable function $`g:Z\times H\to V`$ equal to $`F\circ T'`$ $`m'`$-a.e. (hence $`(m_j\otimes\beta_\Lambda\nu)`$-a.e. for every $`j`$), $`f`$ agrees $`m`$-a.e. with the strongly measurable function $`z\mapsto\int_H g(z,h)\,d(\beta_\Lambda\nu)(h)`$, so $`f`$ is $`m`$-a.e. strongly measurable. Summing the norm estimates over $`j`$ gives $`\int_Z\|f\|\,dm=\sum_{j=1}^\infty\int_Z\|f\|\,dm_j\le\int_{Z'}\|F\circ T'\|\,dm'<\infty`$, so $`f`$ is $`m`$-integrable, and summing the integrals over $`j`$ yields

```math
\int_Z f\,dm=\sum_{j=1}^\infty\int_Z f\,dm_j=\sum_{j=1}^\infty\int_{Z\times H} F\circ T'\,d(m_j\otimes\beta_\Lambda\nu)=\int_{Z'} F\circ T'\,dm'=\int_G F\,d(\beta_\Gamma\mu).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/QuotientMeasure/CocompactIntegrable.lean#L41-L49)

```lean
/-- Unfolding in stages. Let i : H → G be injective, Λ and Γ = i(Λ) discrete, ν Haar on H, m
s-finite, (z,h) ↦ i(h)T(z) carry m × ν to μ. For measurable Γ-invariant F integrable on Γ\G,
z ↦ ∫_{Λ\H} F(i(h)T(z)) is m-integrable with integral ∫_{Γ\G} F. -/
lemma integral_quotMeasure_stages {Z} [MeasurableSpace Z] {m μ} [@SFinite Z _ m] (T : Z → G) {i :
  H →* G} (hi : Injective i) (h : MeasurePreserving (fun p ↦ i p.2 * T p.1) (m.prod ν) μ) (hΓ :
  Λ.map i = Γ) {F : G → V} (hF : Measurable F) (hi' : Γ.FixesLeft F) (hI : Integrable F (Γ.qms μ)) :
  let f x := ∫ h, F (i h * T x) ∂Λ.qms ν
  Integrable f m ∧ (Γ.qms μ)[F] = integral m f := (fun I ↦ have J := I.integrable_snd hI
  ⟨J.integral_prod_left, I.integral_eq ▸ integral_prod _ J⟩) (identDistrib_orbitMeasure_of_unfold
  (measurePreserving_count ((Λ.equivMapOfInjective _ hi).trans (.subgroupCongr hΓ)).1)
  (by simpa [subgroup_smul_def] using! h.comp (.comp (.prod (.id _) measurePreserving_orbitMeasure)
  (measurePreserving_prodAssoc ..))) hF h.1 (by simpa))
```
