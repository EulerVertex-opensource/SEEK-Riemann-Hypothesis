---
type: lemma
title: "A measurable chart for the ascending convolution of complex cell laws"
status: draft
source:
  kind: note
depends_on: [grh_cell_chart_mem_2, grh_commute_weyl_elem, grh_weyl_elem_succ, grh_big_cell_measurable_and_conv_sfinite]
uses_definitions: [grh_shape_n, grh_weyl_elem, grh_cell_chart_2, grh_asc_conv, grh_cell_law, grh_cell_density, grh_floor_weyl]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_chart_ascConv_cellLaw"
  module: "Lib.DiscreteSeries.Bruhat.ComplexFloorMeasure"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/ComplexFloorMeasure.lean"
  lines: "54-62"
  statement_hash: "77db90fc21f4"
  proof_hash: "b7b2564d2f0f"
---

## Statement

Let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic planes, a finite index set $`\kappa`$ with distinguished element $`k_0`$, and $`n=\varrho+1`$ the [number of frame vectors](../definitions/grh_shape_n.md). Let $`T_1`$ be the [middle Gram matrix](../definitions/grh_middle_gram.md) over $`\mathbb C`$ at $`N=1`$. Let $`G_1=U(J_{T_1})`$ be the complex unitary group of the whole space, with the hyperbolic pairings, the identity form on the summand indexed by $`\kappa`$, and Gram entry $`-1`$ on the remaining line. Set $`I_j=\{0,\ldots,j-1\}`$ and let $`\lambda_j`$ be product Lebesgue measure on $`\mathbb C^{I_j}`$, with the empty product giving mass $`1`$ to its single point.

Write $`s^{\mathrm{cell}}_l(c)`$ for the [cell chart](../definitions/grh_cell_chart_2.md) and $`D^{\mathrm{cell}}_l(c)`$ for the [cell density](../definitions/grh_cell_density.md). Let $`\omega^{\mathrm{cell}}_l`$ be the [cell law](../definitions/grh_cell_law.md), the pushforward of $`D^{\mathrm{cell}}_l\,d\lambda`$ on $`\mathbb C`$ under $`c\mapsto s^{\mathrm{cell}}_l(c)^{-1}`$, where $`\lambda`$ is planar Lebesgue measure. Define the [ascending convolutions](../definitions/grh_asc_conv.md) $`\mu_j=\omega^{\mathrm{cell}}_0\ast_m\cdots\ast_m\omega^{\mathrm{cell}}_{j-1}`$ by $`\mu_0=\delta_1`$ and $`\mu_{l+1}=\mu_l\ast_m\omega^{\mathrm{cell}}_l`$. Write $`w_{T_1,l}(p)`$ for the [Weyl element](../definitions/grh_weyl_elem.md) that sends $`e_a`$ to $`p(a)e_a^*`$ and $`e_a^*`$ to $`e_a/\overline{p(a)}`$ on the first $`l`$ hyperbolic pairs and fixes the other basis vectors.

For every $`j\in\mathbb N`$ there exists a measurable map $`g:\mathbb C^{I_j}\to G_1`$ with the following properties. For every $`p:\mathbb N\to\mathbb C^\times`$, if $`j\le n`$, then

```math
g(p|_{I_j})=\begin{cases}
w_{T_1,j}(p),&j\le\varrho,\\
w_{T_1,\varrho}(p)\,s^{\mathrm{cell}}_\varrho(p(\varrho)),&\varrho< j.
\end{cases}
```

For every measurable $`X:G_1\to[0,\infty]`$,

```math
\int_{G_1} X(x)\,d\mu_j(x)
=\int_{\mathbb C^{I_j}}\left(\prod_{a\in I_j}D^{\mathrm{cell}}_a(z_a)\right)X\bigl(g(z)^{-1}\bigr)\,d\lambda_j(z).
```

Both integrals are nonnegative Lebesgue integrals. The bound $`j\le n`$ applies only to the evaluation on $`p|_{I_j}`$.

## Proof

We argue by induction on $`j`$. For $`j=0`$, take the constant map $`g_0=1`$, which is measurable. The empty product is $`1`$, so the integral formula at $`j=0`$ gives $`X(1)`$ on both sides, and the Weyl element of length zero is the identity.

For the successor step, identify $`\mathbb C^{I_{j+1}}`$ with $`\mathbb C^{I_j}\times\mathbb C`$ by splitting off the last coordinate $`c=z_j`$ from $`u=z|_{I_j}`$, and set $`g_{j+1}(u,c)=s^{\mathrm{cell}}_j(c)\,g_j(u)`$. Since $`J_{T_1}`$ is Hermitian and invertible (indeed $`J_{T_1}^2=I`$), every $`h\in G_1`$ satisfies $`h^{-1}=J_{T_1}^{-1}h^*J_{T_1}`$, so inversion is continuous in the matrix entries and $`G_1`$ embeds as a closed subspace of complex matrices. Thus $`G_1`$ is second-countable with the matrix subspace Borel $`\sigma`$-algebra, continuous multiplication and inversion on $`G_1`$ are Borel measurable, and a map into $`G_1`$ is measurable if and only if each of its matrix entries is Borel measurable. In the [cell chart](../definitions/grh_cell_chart_2.md), $`a(c)=c/\min(1,|c|)`$ satisfies $`a(0)=0`$ and $`|a(c)|=\max(1,|c|)\ge 1`$ for $`c\in\mathbb C\setminus\{0\}`$, so the boost branch applies precisely when $`j=\varrho`$ and $`c\in\mathbb C\setminus\{0\}`$; its only nonconstant matrix entries are $`\overline{a(c)}`$, $`-a(c)`$, and $`\pm\sqrt{|a(c)|^2-1}`$, all continuous on the open set $`\mathbb C\setminus\{0\}`$, while $`s^{\mathrm{cell}}_\varrho(0)=I`$. In the [floor Weyl](../definitions/grh_floor_weyl.md) branch, for $`j<\varrho`$ the only nonconstant matrix entries on $`\mathbb C\setminus\{0\}`$ are $`c`$ and $`1/\overline c`$, both continuous there, and the matrix is the identity at $`c=0`$; for $`j>\varrho`$ the matrix is the identity for every $`c\in\mathbb C`$. Combining these Borel pieces shows that $`c\mapsto s^{\mathrm{cell}}_j(c)`$ and $`c\mapsto s^{\mathrm{cell}}_j(c)^{-1}`$ are measurable into $`G_1`$. Hence $`g_{j+1}`$ is measurable by the induction hypothesis, measurability of the coordinate projections, and joint measurability of multiplication on $`G_1`$.

Since $`k=|\kappa|\ge 1`$, each $`D^{\mathrm{cell}}_j`$ is a continuous finite nonnegative function of $`|c|`$, hence measurable and bounded on bounded annuli. Restricting $`D^{\mathrm{cell}}_j\,d\lambda`$ to $`m\le |c|< m+1`$ for $`m=0,1,\ldots`$ gives finite measures whose pushforwards under the measurable inverse chart sum to $`\omega^{\mathrm{cell}}_j`$. Hence every cell law is s-finite, and [s-finiteness of ascending convolution, part 7](grh_big_cell_measurable_and_conv_sfinite.md) applies to this family to give s-finiteness of every $`\mu_j`$. For $`j>\varrho`$ the chart at floor $`j`$ is constant at the identity, so the infinite mass of the weighted plane gives a single infinite atom in $`\omega^{\mathrm{cell}}_j`$.

In $`\mu_{j+1}=\mu_j\ast_m\omega^{\mathrm{cell}}_j`$, multiplication pushes forward the s-finite product, the sum of the products of the finite summands of the two measures. Finite-measure Tonelli applied to the nonnegative measurable function $`(x,y)\mapsto X(xy)`$ on each such product, followed by monotone convergence, shows that $`y\mapsto\int_{G_1}X(xy)\,d\mu_j(x)`$ is measurable and gives the iterated integral $`\int_{G_1}\bigl(\int_{G_1}X(xy)\,d\mu_j(x)\bigr)\,d\omega^{\mathrm{cell}}_j(y)`$. Pulling the $`y`$-integral back through the measurable map $`c\mapsto s^{\mathrm{cell}}_j(c)^{-1}`$ supplies the factor $`D^{\mathrm{cell}}_j(c)`$. For each fixed $`c`$, $`x\mapsto X\bigl(x\,s^{\mathrm{cell}}_j(c)^{-1}\bigr)`$ is measurable, so the induction hypothesis applies to the $`x`$-integral and gives $`X\bigl(g_j(u)^{-1}s^{\mathrm{cell}}_j(c)^{-1}\bigr)=X\bigl(g_{j+1}(u,c)^{-1}\bigr)`$ with the first $`j`$ density factors. Moving $`D^{\mathrm{cell}}_j(c)`$ inside the $`u`$-integral and applying $`\sigma`$-finite Tonelli to the jointly measurable nonnegative integrand on $`\mathbb C^{I_j}\times\mathbb C`$ converts the iterated integral into an integral against $`\lambda_j\otimes\lambda`$. Appending $`c`$ as the last coordinate carries $`\lambda_j\otimes\lambda`$ to $`\lambda_{j+1}`$ and completes the product of densities.

For the evaluation formula at $`j+1\le n=\varrho+1`$, we have $`j\le\varrho`$, so the induction hypothesis gives $`g_j(p|_{I_j})=w_{T_1,j}(p)`$ and hence $`g_{j+1}(p|_{I_{j+1}})=s^{\mathrm{cell}}_j(p(j))\,w_{T_1,j}(p)`$. When $`j<\varrho`$ (so $`j+1\le\varrho`$), the cell chart at the unit $`p(j)`$ is the floor Weyl element $`s_j(p(j))`$, so the [successor identity for Weyl elements](grh_weyl_elem_succ.md) gives $`w_{T_1,j+1}(p)`$. When $`j=\varrho`$ (so $`\varrho< j+1`$), the [cell chart lies in the floor subgroup](grh_cell_chart_mem_2.md) $`H_\varrho`$. The [commutation identity](grh_commute_weyl_elem.md) therefore moves $`s^{\mathrm{cell}}_\varrho(p(\varrho))`$ to the right of $`w_{T_1,\varrho}(p)`$, giving $`w_{T_1,\varrho}(p)\,s^{\mathrm{cell}}_\varrho(p(\varrho))`$ as required.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/ComplexFloorMeasure.lean#L54-L62)

```lean
lemma exists_chart_ascConv_cellLaw j : ∃ g : (Fin j → ℂ) → 𝔰.G₁, Measurable g ∧ (∀ p : ℕ → ℂˣ, j ≤
  𝔰.n → g (p ·) = if j ≤ 𝔰.ϱ then weylElem j p else weylElem 𝔰.ϱ p * cellChart 𝔰 𝔰.ϱ (p 𝔰.ϱ)) ∧ ∀ X,
  Measurable X → ∫⁻ x, X x ∂ascConv cellLaw j = ∫⁻ z, (∏ a : Fin j, cellDensity 𝔰 a (z a)) * X
  (g z)⁻¹ := j.rec ⟨1, by simp! [measurable_one, univ_eq_empty, volume_pi]⟩ fun j ⟨g, m, e⟩ ↦
  ⟨fun z ↦ cellChart 𝔰 j (z (.last j)) * g (z ·.castSucc), by fun_prop,
  by simp! +contextual (disch := with_unfolding_all fun_prop) [lintegral_mconv, *, mul_assoc,
  (measurePreserving_piFinSuccAbove _ (.last j)).symm.lintegral_map_equiv, lintegral_prod_symm,
  volume_pi, lintegral_map, lintegral_withDensity_eq_lintegral_mul,
  Fin.prod_univ_castSucc]; grind [cellChart, weylElem_succ, (commute_weylElem cellChart_mem).eq]⟩
```
