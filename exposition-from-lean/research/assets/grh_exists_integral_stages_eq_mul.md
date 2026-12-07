---
type: lemma
title: "Unfolding in stages with a nonzero normalization constant"
status: draft
source:
  kind: note
depends_on: [grh_integral_quot_measure_stages, grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_subgroup_qms, grh_orbit_measure, grh_has_cutoff, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "exists_integral_stages_eq_mul"
  module: "Lib.Adelic.QuotientMeasure.CocompactIntegrable"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/QuotientMeasure/CocompactIntegrable.lean"
  lines: "54-76"
  statement_hash: "7adf9919f282"
  proof_hash: "6f3438ca8fe9"
---

## Statement

Let $`G`$ and $`H`$ be second-countable locally compact Hausdorff topological groups, and let $`L`$ be a locally compact Polish topological group. Equip all three groups with their Borel measurable spaces. Let $`\mu`$, $`\nu`$, and $`\kappa`$ be left Haar measures on $`G`$, $`H`$, and $`L`$, respectively, and assume that $`\nu`$ and $`\kappa`$ are also right invariant. Let $`\Lambda\le H`$ be a discrete subgroup, and let $`i:L\times H\to G`$ be a group homomorphism that is a closed embedding. Set $`\Gamma=i(\{1_L\}\times\Lambda)`$.

For $`D=\Lambda`$ or $`\Gamma`$, write $`\beta_D m`$ for the [cutoff-weighted measure](../definitions/grh_subgroup_qms.md) on the ambient group obtained by weighting its Haar measure $`m`$ by a chosen measurable cutoff $`\beta_D`$. This cutoff satisfies $`\sum_{d\in D}\beta_D(dx)=1`$ at every point $`x`$ of the ambient group. For a left $`D`$-invariant function, integration against $`\beta_D m`$ computes integration over the left quotient. All complex integrals below are Bochner integrals, with the convention that the integral of a nonintegrable function is zero.

Fix $`g_0\in G`$ and a function $`\rho:G\to\mathbb C`$. Assume that $`\mathrm{Re}\rho(g)\ge 0`$ for every $`g\in G`$ and that $`\mathrm{Re}\rho(g)\ne 0`$ throughout some neighborhood of $`g_0`$. Then there exists $`R\in\mathbb C\setminus\{0\}`$ with the following property. For every continuous $`F:G\to\mathbb C`$ satisfying $`F(\gamma g)=F(g)`$ for all $`\gamma\in\Gamma`$ and $`g\in G`$ (that is, $`F`$ is left invariant under $`\Gamma`$), and integrable with respect to $`\beta_\Gamma\mu`$, and for every $`c\in\mathbb C`$, suppose that for every $`g\in G`$ there exists $`k\in L\times H`$ such that
```math
\int_L\int_H F\bigl(i(l,a)(i(k)g)\bigr)\,d(\beta_\Lambda\nu)(a)\,d\kappa(l)=\rho(g)c.
```
Then
```math
\int_G F(x)\,d(\beta_\Gamma\mu)(x)=Rc.
```

## Proof

We unfold the integral over $`\Gamma\backslash G`$ in two stages along the action of $`L\times H`$ using [unfolding a quotient integral in stages](grh_integral_quot_measure_stages.md), which applies under left invariance of $`\mu`$ alone. Write $`k\cdot g=i(k)g`$ for the left action of $`L\times H`$ on $`G`$, and $`dk=d(\kappa\otimes\nu)`$. Since $`L`$ is locally compact Polish and $`H`$ is locally compact, second countable, and Hausdorff, the product $`L\times H`$ is locally compact, second countable, and Hausdorff, and its Borel $`\sigma`$-algebra is the product of the Borel $`\sigma`$-algebras on $`L`$ and $`H`$. Thus $`\kappa\otimes\nu`$ is a left and right invariant Haar measure on $`L\times H`$, and left and right translations on $`L\times H`$ are continuous, hence Borel measurable. Its pushforward by inversion is again a left Haar measure (by right invariance) and agrees with $`\kappa\otimes\nu`$ on $`U\cup U^{-1}`$ for any nonempty open $`U\subseteq L\times H`$ with compact closure (a set of positive finite measure), so by uniqueness of left Haar measure $`\kappa\otimes\nu`$ is also invariant under inversion. Since $`i`$ is a closed embedding, the shear map $`(k,g)\mapsto(i(k)g,g)`$ is the composition of the closed embedding $`(k,g)\mapsto(i(k),g)`$ with the homeomorphism $`(x,g)\mapsto(xg,g)`$ of $`G\times G`$, hence a closed embedding and therefore proper (in particular, for any compact $`K_1,K_2\subseteq G`$ the set $`\{k\in L\times H:i(k)K_1\cap K_2\ne\emptyset\}=i^{-1}(K_2K_1^{-1})`$ is compact); the action is also continuous, hence jointly Borel measurable by second countability. Moreover, the homomorphism $`j\colon H\to G`$, $`j(a)=i(1_L,a)`$, is an embedding (hence injective) and maps the discrete subgroup $`\Lambda`$ homeomorphically onto $`\Gamma=j(\Lambda)`$, so $`\Gamma`$ is discrete in $`G`$.

**An orbit measure.** The ambient space $`G`$ is Hausdorff and $`\sigma`$-compact (being locally compact and second countable) with open sets Borel measurable, and $`\kappa\otimes\nu`$ is nonzero, right invariant, finite on compact sets, and $`\sigma`$-finite (hence $`s`$-finite). By part 1 of [cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md), the proper action of $`L\times H`$ on $`G`$ admits a [cutoff](../definitions/grh_has_cutoff.md) $`\beta\colon G\to[0,\infty]`$ with $`\int_{L\times H}\beta(k\cdot g)\,dk=1`$ for every $`g\in G`$; likewise, part 3 of [cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md) supplies the counting-measure cutoffs $`\beta_\Lambda`$ and $`\beta_\Gamma`$ for the discrete subgroups $`\Lambda\le H`$ and $`\Gamma\le G`$. Let $`m=\beta\mu`$ be the chosen [orbit measure](../definitions/grh_orbit_measure.md). Since $`\int_{L\times H}\beta(k\cdot g)\,dk=1<\infty`$ for every $`g\in G`$, the Borel set $`E_\infty=\{g\in G:\beta(g)=\infty\}`$ satisfies $`\int_{L\times H}\mathbf 1_{E_\infty}(k\cdot g)\,dk=0`$ for every $`g\in G`$; Tonelli's theorem for the $`\sigma`$-finite measures $`\mu`$ and $`\kappa\otimes\nu`$ and left invariance of $`\mu`$ then give $`(\kappa\otimes\nu)(L\times H)\,\mu(E_\infty)=0`$, so $`\mu(E_\infty)=0`$ (as $`\kappa\otimes\nu\ne0`$) and $`m(E_\infty)=0`$. Covering $`G`$ by countably many compact sets $`K_r`$, the sets $`\{g\in K_r:\beta(g)\le n\}`$ ($`r,n\ge1`$) together with $`E_\infty`$ cover $`G`$ and each has finite $`m`$-measure (at most $`n\mu(K_r)<\infty`$), so $`m`$ is $`\sigma`$-finite and hence $`s`$-finite. For any Borel measurable $`\varphi\colon G\to[0,\infty]`$, Tonelli's theorem for $`\mu`$ and $`\kappa\otimes\nu`$, left invariance of $`\mu`$, and inversion invariance of $`dk`$ give
```math
\int_G\int_{L\times H}\varphi(k\cdot g)\,dk\,dm(g)=\int_G\varphi(g')\int_{L\times H}\beta(k^{-1}\cdot g')\,dk\,d\mu(g')=\int_G\varphi\,d\mu.\qquad\text{(1)}
```
In particular, $`(g,k)\mapsto k\cdot g`$ carries $`m\otimes(\kappa\otimes\nu)`$ to $`\mu`$.

**Unfolding in stages.** Let $`F`$ be as in the statement and put
```math
F_1(g,l)=\int_H F\bigl(i(l,a)g\bigr)\,d(\beta_\Lambda\nu)(a),\qquad f(g)=\int_L F_1(g,l)\,d\kappa(l).
```
We claim that $`f`$ is $`m`$-integrable and $`\int_G F\,d(\beta_\Gamma\mu)=\int_G f\,dm`$. Apply [unfolding a quotient integral in stages](grh_integral_quot_measure_stages.md) with $`Z=G\times L`$ equipped with the $`s`$-finite measure $`m\otimes\kappa`$, the map $`T(g,l)=i(l,1_H)g`$, the injective homomorphism $`j(a)=i(1_L,a)`$ (which satisfies $`j(\Lambda)=\Gamma`$), and $`F`$ (continuous, hence Borel measurable, left $`\Gamma`$-invariant, and $`\beta_\Gamma\mu`$-integrable). For $`((g,l),a)\in(G\times L)\times H`$ we have $`j(a)T(g,l)=i(l,a)g`$, and $`((g,l),a)\mapsto(g,(l,a))`$ carries $`(m\otimes\kappa)\otimes\nu`$ to $`m\otimes(\kappa\otimes\nu)`$ by associativity of product measures; composing with (1) shows that $`((g,l),a)\mapsto j(a)T(g,l)`$ carries $`(m\otimes\kappa)\otimes\nu`$ to $`\mu`$. Therefore [unfolding a quotient integral in stages](grh_integral_quot_measure_stages.md) shows that $`F_1`$ is $`(m\otimes\kappa)`$-integrable and
```math
\int_G F\,d(\beta_\Gamma\mu)=\int_{G\times L}F_1(g,l)\,d(m\otimes\kappa)(g,l).
```
By Fubini's theorem for the product of the $`s`$-finite measures $`m`$ and $`\kappa`$ (so $`l\mapsto F_1(g,l)`$ is $`\kappa`$-integrable for $`m`$-a.e. $`g`$), it follows that $`f`$ is $`m`$-integrable and $`\int_G F\,d(\beta_\Gamma\mu)=\int_G f\,dm`$.

**Invariance of $`f`$.** Let $`k=(k_1,k_2)\in L\times H`$ and $`g\in G`$. We prove $`f(i(k)g)=f(g)`$ pointwise, without assuming integrability of any fiber. Fix $`y\in L`$ and put $`\Phi_{y,g}(a)=F(i(y,a)g)`$ for $`a\in H`$. Then $`\Phi_{y,g}`$ is continuous (hence Borel measurable) and left $`\Lambda`$-invariant, because $`i(1_L,\lambda)\in\Gamma`$ and $`i(1_L,\lambda)i(y,a)=i(y,\lambda a)`$ for every $`\lambda\in\Lambda`$. We claim that $`a\mapsto\Phi_{y,g}(ak_2)`$ and $`\Phi_{y,g}`$ have the same distribution under $`\beta_\Lambda\nu`$. Let $`\psi\colon\mathbb C\to[0,\infty]`$ be Borel measurable. Since $`\Lambda`$ is discrete in the second-countable group $`H`$, it is countable. Substituting $`a\mapsto ak_2^{-1}`$ by right invariance of $`\nu`$, inserting $`1=\sum_{\lambda\in\Lambda}\beta_\Lambda(\lambda a)`$, applying Tonelli's theorem for nonnegative measurable functions, substituting $`a\mapsto\lambda^{-1}a`$ by left invariance of $`\nu`$ together with left $`\Lambda`$-invariance of $`\Phi_{y,g}`$, and reindexing $`\lambda\mapsto\lambda^{-1}`$ in $`\Lambda`$, we obtain
```math
\begin{aligned}
\int_H\psi\bigl(\Phi_{y,g}(ak_2)\bigr)\,d(\beta_\Lambda\nu)(a)
&=\int_H\psi\bigl(\Phi_{y,g}(a)\bigr)\,\beta_\Lambda(ak_2^{-1})\,d\nu(a)\\
&=\sum_{\lambda\in\Lambda}\int_H\psi\bigl(\Phi_{y,g}(a)\bigr)\,\beta_\Lambda(\lambda a)\,\beta_\Lambda(ak_2^{-1})\,d\nu(a)\\
&=\sum_{\lambda\in\Lambda}\int_H\psi\bigl(\Phi_{y,g}(a)\bigr)\,\beta_\Lambda(a)\,\beta_\Lambda(\lambda^{-1}ak_2^{-1})\,d\nu(a)\\
&=\int_H\psi\bigl(\Phi_{y,g}(a)\bigr)\,\beta_\Lambda(a)\left(\sum_{\lambda\in\Lambda}\beta_\Lambda(\lambda ak_2^{-1})\right)d\nu(a)\\
&=\int_H\psi\bigl(\Phi_{y,g}(a)\bigr)\,d(\beta_\Lambda\nu)(a).
\end{aligned}
```
Taking $`\psi=\mathbf 1_B`$ for Borel $`B\subseteq\mathbb C`$ shows that $`a\mapsto\Phi_{y,g}(ak_2)`$ and $`\Phi_{y,g}`$ have the same pushforward measure on $`\mathbb C`$ under $`\beta_\Lambda\nu`$. In particular (taking $`\psi(z)=|z|`$), they have the same extended norm integral, so one is $`\beta_\Lambda\nu`$-integrable if and only if the other is; when integrable, their Bochner integrals agree (both equal to the integral of the identity against the common pushforward measure on $`\mathbb C`$), and when nonintegrable, both Bochner integrals equal $`0`$ by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Hence for every $`y\in L`$,
```math
\int_H F\bigl(i(y,ak_2)g\bigr)\,d(\beta_\Lambda\nu)(a)=\int_H F\bigl(i(y,a)g\bigr)\,d(\beta_\Lambda\nu)(a)=F_1(g,y).
```
Applying this with $`y=lk_1`$ and using $`i(l,a)i(k_1,k_2)g=i(lk_1,ak_2)g`$ gives $`F_1(i(k)g,l)=F_1(g,lk_1)`$ for every $`l\in L`$. Since right translation $`l\mapsto lk_1`$ is a $`\kappa`$-measure-preserving homeomorphism of $`L`$, it preserves $`\kappa`$-integrability and the Bochner integral (with both sides equal to $`0`$ by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md) if $`l\mapsto F_1(g,l)`$ is not $`\kappa`$-integrable). Thus $`f(i(k)g)=f(g)`$ for all $`k\in L\times H`$ and $`g\in G`$. By hypothesis, each $`g`$ has some $`k`$ with $`f(i(k)g)=\rho(g)c`$, so
```math
f(g)=\rho(g)\,c\qquad(g\in G).
```

**The constant.** Put $`R=\int_G\rho\,dm`$ if this Bochner integral (with item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md)) is nonzero, and $`R=1`$ otherwise; $`R`$ is independent of $`F`$ and $`c`$, and $`R\ne0`$. Let $`F`$ and $`c`$ satisfy the hypotheses. If $`c=0`$, then $`f=0`$ and $`\int_G F\,d(\beta_\Gamma\mu)=0=Rc`$. If $`c\ne0`$, then $`\rho=f/c`$ is $`m`$-integrable and left invariant under $`i(L\times H)`$, and $`\int_G F\,d(\beta_\Gamma\mu)=c\int_G\rho\,dm`$. It remains to see that $`\int_G\rho\,dm\ne0`$. Suppose otherwise that $`\int_G\rho\,dm=0`$. Since $`\rho`$ is $`m`$-integrable, taking real parts gives $`\int_G\mathrm{Re}\rho\,dm=0`$ with $`\mathrm{Re}\rho\ge0`$ everywhere, so $`\mathrm{Re}\rho(g)=0`$ for $`m`$-a.e. $`g\in G`$; that is, $`g\in S=\{x\in G:\mathrm{Re}\rho(x)=0\}`$ for $`m`$-a.e. $`g\in G`$. Because $`\rho`$ is left invariant under $`i(L\times H)`$, the set $`S`$ is invariant under the action of $`L\times H`$, so for every $`g\in S`$ and $`k\in L\times H`$ we have $`k\cdot g\in S\subseteq\overline{S}`$. Setting $`E=G\setminus\overline{S}`$ (an open, hence Borel measurable, set), we have $`\int_{L\times H}\mathbf 1_E(k\cdot g)\,dk=0`$ for every $`g\in S`$ and hence for $`m`$-a.e. $`g\in G`$. Equation (1) applied to $`\varphi=\mathbf 1_E`$ gives
```math
\mu(E)=\int_G\int_{L\times H}\mathbf 1_E(k\cdot g)\,dk\,dm(g)=0.
```
Since the Haar measure $`\mu`$ is positive on every nonempty open set, $`E=\emptyset`$, so $`S`$ is dense in $`G`$ and $`g_0\in\overline{S}`$. This contradicts the hypothesis that $`\mathrm{Re}\rho\ne0`$ throughout a neighborhood of $`g_0`$. Hence $`\int_G\rho\,dm\ne0`$, so $`R=\int_G\rho\,dm`$ and $`\int_G F\,d(\beta_\Gamma\mu)=Rc`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/QuotientMeasure/CocompactIntegrable.lean#L54-L76)

```lean
/-- Unfolding in stages: i : L × H → G closed, L, H unimodular, Λ ⊂ H discrete, Γ = i(Λ), Re ρ ≥ 0,
nonzero near a point. Some R ≠ 0 gives ∫_{Γ\G} F = Rc for continuous integrable F whenever each g
has k in L × H with ∫_L ∫_{Λ\H} F(lakg) = ρ(g)c. -/
lemma exists_integral_stages_eq_mul {L} [Group L] [TopologicalSpace L] [IsTopologicalGroup L]
  [PolishSpace L] [LocallyCompactSpace L] [MeasurableSpace L] [BorelSpace L] κ [IsHaarMeasure κ]
  [κ.IsMulRightInvariant] [ν.IsMulRightInvariant] (i : L × H →* G) (hi : IsClosedEmbedding i) {g₀}
  (ρ : _ → ℂ) (h₀ : ∀ g, 0 ≤ (ρ g).re) (h₁ : ∀ᶠ g in 𝓝 g₀, (ρ g).re ≠ 0) : let Γ := Λ.map (i.comp
  (.inr ..)); ∃ R ≠ 0, ∀ F, Continuous F → Γ.FixesLeft F → Integrable F (Γ.qms μ) → ∀ c, (∀ g,
  ∃ k, ∫ l, ∫ a, F (i (l, a) * (i k * g)) ∂Λ.qms ν ∂κ = ρ g * c) → (Γ.qms μ)[F] = R * c := by
  intro Γ
  let := compHom G i
  obtain ⟨_ : SMulInvariantMeasure (L × H) G μ, _, j⟩ := ⟨by simp [compHom_smul_def]⟩,
    properSMul_of_isClosedEmbedding (X := G) i hi (by tauto), hi.1.comp (isEmbedding_prodMkRight 1)
  use update id 0 1 (orbitMeasure (κ.prod ν) μ)[ρ], by grind, fun F hF hΓ hI c h ↦ ?_
  obtain ⟨_ : DiscreteTopology Γ, _⟩ := (j.homeomorphImage Λ).discreteTopology, hi.measurable
  obtain ⟨I, J⟩ := integral_quotMeasure_stages _ _ (fun (g, y) ↦ i (y, 1) * g) j.2 (by
    simpa using! measurePreserving_orbitMeasure (c := hasCutoff_of_proper).comp
      (measurePreserving_prodAssoc _ κ ν)) rfl hF.measurable hΓ hI
  have K := I.integral_prod_left.div_const c
  have m u v g := (integral_mul_right_eq_self _ u).trans (congrArg _ (funext fun y ↦
    (identDistrib_orbitMeasure_mul_right v fun ⟨γ, h⟩ a ↦ .trans (by simp) (hΓ _ ⟨γ, h, rfl⟩ _)
    ).integral_eq) : _ = ∫ y, ∫ a, F (i (y, a) * g) ∂Λ.qms ν ∂κ)
  by_contra; simp_all [integral_prod]
  exact mem_closure_iff_frequently.1 (dense_of_ae_orbitMeasure (c :=
    hasCutoff_of_proper) (have := h <| i ·
      * ·; by aesop) ((integral_eq_zero_iff_of_nonneg h₀ K.re).1 (integral_re K ▸ by grind)) _) h₁
```
