---
type: lemma
title: "The Bessel graph measure is right invariant"
status: draft
source:
  kind: note
depends_on: [grh_is_unimodular_haar_of_free_entries, grh_measure_preserving_free_entries_bessel_haar, grh_injective_free_entries_bessel_u, grh_mem_bessel_u, grh_bessel_s_le_normalizer_bessel_u, grh_measure_preserving_conj_bessel, grh_to_bessel_h_mem, grh_mem_unitri_group_of_mem_floor_group, grh_measure_preserving_haar_u, grh_is_probability_measure_haar_u]
uses_definitions: [grh_shape_2, grh_bessel_graph, grh_bessel_graph_chart, grh_bessel_graph_measure, grh_bessel_haar, grh_embed_h, grh_to_bessel_h, grh_bessel_u, grh_haar_u, grh_fi_level, grh_floor_of, grh_free_entries]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Shape.besselGraphMeasure_isMulRightInvariant"
  module: "New.DiscreteSeries.BesselExistence"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/DiscreteSeries/BesselExistence.lean"
  lines: "59-63"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a [shape](../definitions/grh_shape_2.md), let $`\mathrm{Gr}_{\mathfrak s}\subseteq G_1\times U(\kappa)`$ be its [Bessel graph](../definitions/grh_bessel_graph.md), and let $`\nu_{\mathfrak s}`$ be the [Bessel graph measure](../definitions/grh_bessel_graph_measure.md), the pushforward of $`du_{\mathfrak s}\otimes d\mu_{I_\kappa}`$ under the [chart](../definitions/grh_bessel_graph_chart.md) $`\phi_{\mathfrak s}(u,h)=(\iota(h)u,h)`$, where $`du_{\mathfrak s}`$ is the [measure on the Bessel unipotent subgroup](../definitions/grh_bessel_haar.md). Then $`\nu_{\mathfrak s}`$ is right invariant: for every $`t\in\mathrm{Gr}_{\mathfrak s}`$, the right translation $`R_t(s)=st`$ of $`\mathrm{Gr}_{\mathfrak s}`$ satisfies $`(R_t)_*\nu_{\mathfrak s}=\nu_{\mathfrak s}`$.

## Proof

Throughout, $`\iota=\iota_{\mathfrak s,1}`$ is the [embedding](../definitions/grh_embed_h.md) of $`U(\kappa)=U(I_\kappa)`$ into $`G_1`$. It is the value at $`N=1`$ of the [block-diagonal embedding](../definitions/grh_to_bessel_h.md) and a group homomorphism. Write $`\mathsf U`$ for the [Bessel unipotent subgroup](../definitions/grh_bessel_u.md), $`\mathrm{lev}`$ for the [level](../definitions/grh_fi_level.md), $`\mathrm{fl}`$ for the [floor](../definitions/grh_floor_of.md), and $`n=\varrho+1`$. Let

```math
\mathsf S=Q_n=\{g\in G_1: g_{ij}=\delta_{ij}\text{ whenever }\mathrm{lev}(j)\le\mathrm{lev}(i)\text{ and }\max(\mathrm{fl}(j),\mathrm{lev}(j))< n\}
```

be the Bessel subgroup. Write $`\mu=\mu_{I_\kappa}`$ for the [Cayley-chart measure](../definitions/grh_haar_u.md) on $`U(\kappa)`$ and $`du=du_{\mathfrak s}`$.

*Measurability conventions.* All groups here are subspaces of finite-dimensional complex matrix spaces, so they are second countable and metrizable. Each carries its Borel $`\sigma`$-algebra. Products carry the product $`\sigma`$-algebra, which equals the Borel $`\sigma`$-algebra of the product topology by second countability. $`\mathrm{Gr}_{\mathfrak s}`$ carries the trace $`\sigma`$-algebra, which is the Borel $`\sigma`$-algebra of its subspace topology. Hence every continuous map between these spaces is measurable. In particular, the homeomorphism $`\phi_{\mathfrak s}`$ of the [chart](../definitions/grh_bessel_graph_chart.md) is measurable, and so is each right translation $`R_t`$ of the topological group $`\mathrm{Gr}_{\mathfrak s}`$.

**Step 1 ($`du`$ is a right-invariant, $`\sigma`$-finite Haar measure on $`\mathsf U`$).** Apply [the unimodularity criterion via free entries](grh_is_unimodular_haar_of_free_entries.md) with $`S=\mathsf U`$, $`\nu=du`$, and the relation $`P(i,j)\iff\mathrm{lev}(j)\le\mathrm{lev}(i)`$. Its hypotheses hold for the following reasons.

- *Entrywise description.* By [the membership criterion](grh_mem_bessel_u.md) for $`\mathsf U`$, with middle block $`T=T_1=\mathrm{diag}(I_\kappa,-1)`$, $`u\in\mathsf U`$ if and only if $`u_{ij}=\delta_{ij}`$ for all $`i,j`$ with $`P(i,j)`$.
- *The predicate $`p`$.* Since $`\mathrm{lev}(e_a)=a`$, the required predicate is $`p(a,i)\iff a<\mathrm{lev}(i)<2\varrho-a`$. We check that it is exactly the index set $`P'`$ of the free coordinates in [the free-coordinate measure lemma](grh_measure_preserving_free_entries_bessel_haar.md): $`(a,j)`$ with $`j`$ a middle index, or $`j=e_b`$ or $`j=e_b^*`$ with $`a< b`$. Fix $`a<\varrho`$.
  - For a middle index, $`\mathrm{lev}=\varrho`$ and $`a<\varrho<2\varrho-a`$, so $`p`$ holds.
  - For $`j=e_b`$ ($`b<\varrho`$), $`\mathrm{lev}=b`$. Then $`p`$ holds iff $`a< b<2\varrho-a`$, which is equivalent to $`a< b`$ because $`b<\varrho<2\varrho-a`$.
  - For $`j=e_b^*`$, $`\mathrm{lev}=2\varrho-b`$. Here $`a<2\varrho-b`$ always holds (as $`a,b<\varrho`$), and $`2\varrho-b<2\varrho-a`$ iff $`a< b`$.

  So $`p`$ defines $`P'`$, and the [free-entry map](../definitions/grh_free_entries.md) $`\mathrm{ent}_p`$ restricted to $`\mathsf U`$ is the map $`F`$ of that lemma.
- *Normalizer and inclusion.* By [the normalizer lemma](grh_bessel_s_le_normalizer_bessel_u.md) (with $`T=T_1`$), $`\mathsf S\le N_{G_1}(\mathsf U)`$. Also $`S=\mathsf U\le\mathsf U`$ trivially.
- *Injectivity and measure preservation.* $`u\mapsto\mathrm{ent}_p(u)`$ is injective on $`\mathsf U`$ by [injectivity of the free-entry coordinates](grh_injective_free_entries_bessel_u.md). It sends $`du`$ to Lebesgue measure on $`\mathbb C^{P'}\times\mathbb R^{\{0,\dots,\varrho-1\}}`$ by [the free-coordinate measure lemma](grh_measure_preserving_free_entries_bessel_haar.md).

The criterion therefore shows three things. First, $`du`$ is a left Haar measure on the topological group $`\mathsf U`$. Second, $`du`$ is invariant under right translations: for every $`u_0\in\mathsf U`$, the map $`u\mapsto uu_0`$ (continuous, hence measurable) satisfies $`(u\mapsto uu_0)_*du=du`$. Third, $`du`$ is $`\sigma`$-finite.

**Step 2 (properties of $`\mu`$).** By [the total-mass lemma](grh_is_probability_measure_haar_u.md), $`\mu(U(\kappa))=1`$, so $`\mu`$ is finite and in particular $`\sigma`$-finite. Fix $`h_0\in U(\kappa)`$. Apply [Haar preservation under two-sided multiplication](grh_measure_preserving_haar_u.md) with $`J=J'=I_\kappa`$ (a Hermitian involution), $`a=I`$, $`b=h_0`$, $`\varepsilon=1`$, and the bijection $`B\colon U(\kappa)\to U(\kappa)`$, $`B(h)=hh_0`$. The bijectivity comes from the inverse $`h\mapsto hh_0^{-1}`$. The hypothesis $`b^*(\varepsilon J)b=h_0^*h_0=I_\kappa=J'`$ holds. Hence $`B`$ is measurable and $`B_*\mu=\mu`$.

**Step 3 (writing $`t`$ through the chart).** Fix $`t\in\mathrm{Gr}_{\mathfrak s}`$. The chart $`\phi_{\mathfrak s}`$ is a bijection $`\mathsf U\times U(\kappa)\to\mathrm{Gr}_{\mathfrak s}`$, so $`t=\phi_{\mathfrak s}(u_0,h_0)=(\iota(h_0)u_0,h_0)`$ for a unique $`(u_0,h_0)\in\mathsf U\times U(\kappa)`$. Put

```math
\gamma=\iota(h_0)^{-1}=\iota(h_0^{-1})\in G_1.
```

We claim $`\gamma\in\mathsf S`$. By [the middle unitary group lemma](grh_to_bessel_h_mem.md) (over $`\mathbb C`$ with $`N=1`$, applied to $`h_0^{-1}\in U(I_\kappa)`$), $`\gamma`$ fixes each $`e_a`$, each $`e_a^*`$, and $`z`$. Equivalently, its column at index $`j`$ is the $`j`$-th unit vector, $`\gamma_{ij}=\delta_{ij}`$ for all $`i`$, for every $`j\in\{e_a,e_a^*,z\}`$. The floor takes the values $`\mathrm{fl}(e_a)=\mathrm{fl}(e_a^*)=a< n`$, $`\mathrm{fl}(z)=\varrho< n`$ and $`\mathrm{fl}(x_k)=n`$ on the indices $`x_k`$, $`k\in\kappa`$, of $`X_0`$. So these are exactly the indices $`j`$ with $`\mathrm{fl}(j)< n`$, and $`\gamma`$ lies in the floor group $`H_n=\{g:g_{ij}=\delta_{ij}\text{ whenever }\mathrm{fl}(j)< n\}`$. By [the floor group inclusion](grh_mem_unitri_group_of_mem_floor_group.md) with $`T=T_1`$ and $`l=n`$, $`\gamma\in Q_n=\mathsf S`$.

**Step 4 (the first factor preserves $`du`$).** Since $`\gamma\in\mathsf S\le N_{G_1}(\mathsf U)`$ (Step 1), conjugation $`C(u)=\gamma u\gamma^{-1}`$ maps $`\mathsf U`$ into $`\mathsf U`$. Apply [Bessel conjugation invariance](grh_measure_preserving_conj_bessel.md) with $`L=\mathsf U`$, the predicate $`P`$ of Step 1 (the entrywise description of $`\mathsf U`$), the Haar measure $`du`$ on $`\mathsf U`$ (Step 1), $`\mathsf S\le N_{G_1}(\mathsf U)`$, and $`s=\gamma\in\mathsf S`$. It gives that $`C`$ is measurable and $`C_*du=du`$. Define

```math
A\colon\mathsf U\to\mathsf U,\qquad A(u)=\gamma u\gamma^{-1}u_0 .
```

Then $`A`$ is $`C`$ followed by right translation by $`u_0`$, so $`A`$ is measurable. By Step 1, $`A_*du=(u\mapsto uu_0)_*C_*du=(u\mapsto uu_0)_*du=du`$.

**Step 5 (the product map preserves the product measure).** Let $`\Psi=A\times B\colon\mathsf U\times U(\kappa)\to\mathsf U\times U(\kappa)`$, $`\Psi(u,h)=(A(u),B(h))`$, with $`B(h)=hh_0`$ as in Step 2. $`\Psi`$ is measurable for the product $`\sigma`$-algebra, because its components are measurable. For measurable $`E\subseteq\mathsf U`$ and $`F\subseteq U(\kappa)`$ we have $`\Psi^{-1}(E\times F)=A^{-1}(E)\times B^{-1}(F)`$. Hence, by Steps 2 and 4,

```math
\Psi_*(du\otimes\mu)(E\times F)=du(A^{-1}E)\,\mu(B^{-1}F)=du(E)\,\mu(F)=(du\otimes\mu)(E\times F).
```

So the measures $`\Psi_*(du\otimes\mu)`$ and $`du\otimes\mu`$ agree on the measurable rectangles. These form a $`\pi`$-system generating the product $`\sigma`$-algebra. By Step 1 there are measurable $`E_1\subseteq E_2\subseteq\cdots`$ with $`\bigcup_kE_k=\mathsf U`$ and $`du(E_k)<\infty`$. The rectangles $`E_k\times U(\kappa)`$ increase to $`\mathsf U\times U(\kappa)`$ and have finite measure $`du(E_k)\mu(U(\kappa))`$ under both measures. By the uniqueness theorem for measures agreeing on a generating $`\pi`$-system with such an exhausting sequence (Dynkin's $`\pi`$-$`\lambda`$ theorem), $`\Psi_*(du\otimes\mu)=du\otimes\mu`$.

**Step 6 (semiconjugacy).** We claim $`\phi_{\mathfrak s}\circ\Psi=R_t\circ\phi_{\mathfrak s}`$ on $`\mathsf U\times U(\kappa)`$. Elements of $`\mathrm{Gr}_{\mathfrak s}`$ are equal exactly when their underlying pairs in $`G_1\times U(\kappa)`$ are equal, and the product is componentwise. Let $`(u,h)\in\mathsf U\times U(\kappa)`$. Since $`\iota`$ is a homomorphism, $`\iota(hh_0)\gamma=\iota(h)\iota(h_0)\iota(h_0)^{-1}=\iota(h)`$ and $`\gamma^{-1}=\iota(h_0)`$. Therefore

```math
\phi_{\mathfrak s}(\Psi(u,h))=\bigl(\iota(hh_0)\,\gamma u\gamma^{-1}u_0,\;hh_0\bigr)=\bigl(\iota(h)\,u\,\iota(h_0)u_0,\;hh_0\bigr).
```

On the other hand,

```math
R_t(\phi_{\mathfrak s}(u,h))=(\iota(h)u,h)\cdot(\iota(h_0)u_0,h_0)=\bigl(\iota(h)u\,\iota(h_0)u_0,\;hh_0\bigr).
```

The two agree.

**Step 7 (conclusion).** Let $`X\subseteq\mathrm{Gr}_{\mathfrak s}`$ be measurable. Since $`R_t`$ and $`\phi_{\mathfrak s}`$ are measurable, the sets $`R_t^{-1}X`$, $`\phi_{\mathfrak s}^{-1}X`$ and $`\phi_{\mathfrak s}^{-1}R_t^{-1}X=\Psi^{-1}\phi_{\mathfrak s}^{-1}X`$ (Step 6) are measurable. By the definition of the [Bessel graph measure](../definitions/grh_bessel_graph_measure.md) and Step 5,

```math
\nu_{\mathfrak s}(R_t^{-1}X)=(du\otimes\mu)\bigl(\phi_{\mathfrak s}^{-1}R_t^{-1}X\bigr)=(du\otimes\mu)\bigl(\Psi^{-1}\phi_{\mathfrak s}^{-1}X\bigr)=\Psi_*(du\otimes\mu)\bigl(\phi_{\mathfrak s}^{-1}X\bigr)=(du\otimes\mu)\bigl(\phi_{\mathfrak s}^{-1}X\bigr)=\nu_{\mathfrak s}(X).
```

Thus $`(R_t)_*\nu_{\mathfrak s}=\nu_{\mathfrak s}`$. The element $`t\in\mathrm{Gr}_{\mathfrak s}`$ was arbitrary, so $`\nu_{\mathfrak s}`$ is right invariant. $`\blacksquare`$

## Formalization

```lean
instance Shape.besselGraphMeasure_isMulRightInvariant : 𝔰.besselGraphMeasure.IsMulRightInvariant :=
  ⟨(reindex_equiv 𝔰.besselGraphChart).1.2 fun t ↦ ((𝔰.besselGraphChart.measurable.measurePreserving
  _).of_semiconj (((measurePreserving_conj_bessel mem_besselU besselS_le_normalizer_besselU
  (mem_unitriGroup_of_mem_floorGroup (toBesselH_mem t.2⁻¹))).mul_right _ t.1).prod
  (measurePreserving_mul_right _ t.2)) (by intro; ext1; simp; group) (by fun_prop)).2⟩
```
