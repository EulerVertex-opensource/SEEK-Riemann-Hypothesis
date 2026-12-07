---
type: lemma
title: "Adelic quotient integration as a finite-adelic class integral"
status: draft
source:
  kind: note
depends_on: [lib_class_sum_compact_at_infinity, grh_exists_is_compact_of_definite, grh_adelic_cutoff_finite_volume_level, grh_exists_is_compact_finite_part]
uses_definitions: [grh_space_quot_measure, grh_class_integral, grh_space_is_std, grh_class_sum, grh_is_level_2, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "Space.integral_eq_classIntegral_of_isLevel"
  module: "Lib.Adelic.CuspForms.AlgebraicForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/AlgebraicForms.lean"
  lines: "28-34"
  statement_hash: "405ebad7b810"
  proof_hash: "deeea8b574ec"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, let $`n`$ be a finite index set, and let $`s:n\to\{\pm1\}`$ be a sign vector. Let $`V=(J,x_V)`$ be a space over $`E`$ with signs $`s`$. Thus $`J`$ is an $`n\times n`$ matrix over $`E`$, $`x_V\in\mathrm{GL}_n(\mathbb A_E)`$, and $`x_V^*J_{\mathbb A_E}x_V`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Assume $`V`$ is [standard](../definitions/grh_space_is_std.md), so all the signs are $`+1`$ and $`x_V=1`$.

Write $`G=G_\infty\times G_f`$, where $`G_\infty=\prod_{w\mid\infty}U(\mathrm{diag}(s))(\mathbb C)`$ and $`G_f=U(I_n)(\mathbb A_{E,f})`$. Let $`\Gamma_V`$ be the image in $`G`$ of $`U(J)(E)`$ under the adelic embedding conjugated by $`x_V^{-1}`$. Let $`\mu_V`$ be the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) on $`G`$, obtained by weighting the ambient volume measure by the chosen cutoff for counting measure on $`\Gamma_V`$. Suppose $`F:G\to\mathbb C`$ is continuous, left $`\Gamma_V`$-invariant, and right invariant under $`\{1\}\times L`$ for some open subgroup $`L\le G_f`$. Let $`\Gamma_{I_n,f}`$ be the image of $`U(I_n)(E)`$ in $`G_f`$, and put $`f(y)=\int_{G_\infty}F(x,y)\,dx`$ for $`y\in G_f`$.

For every open subgroup $`K\le K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$, one has

```math
\int_G F(g)\,d\mu_V(g)
=[K_0:K]^{-1}\int_{\Gamma_{I_n,f}\backslash G_f}f(y)\,dy_K.
```

Here the right-hand integral is the [class integral normalized](../definitions/grh_class_integral.md) at $`K`$, and $`dx`$ is the volume measure on $`G_\infty`$ fixed in the setup. The integrals are totalized Bochner integrals, with value zero when the integrand is nonintegrable. The index $`[K_0:K]`$ is finite and its inverse is taken in $`\mathbb C`$.

For a function $`f:G_f\to\mathbb C`$, put $`H=\{h\in G_f:f(yh)=f(y)\text{ for all }y\in G_f\}`$. The class integral at $`K`$ is the [stabilizer-weighted class sum](../definitions/grh_class_sum.md) $`\Sigma_{\Gamma_{I_n,f}\backslash G_f/(H\cap K)}(f)`$ at $`H\cap K`$ multiplied by the reciprocal of the index $`[K:H\cap K]`$. The class sum $`\Sigma_{\Gamma_{I_n,f}\backslash G_f/M}(f)`$ at a subgroup $`M`$ uses one chosen representative $`y`$ per double coset in $`\Gamma_{I_n,f}\backslash G_f/M`$ and weights $`f(y)`$ by the reciprocal of $`\#(\Gamma_{I_n,f}\cap yMy^{-1})`$. The sum is a finite-support sum, which is zero for infinite support. The cardinality and index conventions assign zero to infinite cardinalities and indices, and the reciprocal of zero is zero.

## Proof

Since $`V`$ is standard, $`x_V=1`$ and all signs are $`+1`$, so the defining identity reads $`J_{\mathbb A_E}=I_n`$; as $`E`$ embeds in $`\mathbb A_E`$, this gives $`J=I_n`$. Hence $`G_\infty=\prod_{w\mid\infty}U(I_n)(\mathbb C)`$ is compact, and $`\Gamma_V`$ is the diagonal image of $`U(I_n)(E)`$ in $`G`$. Its projection to $`G_f`$ is $`\Gamma_{I_n,f}`$, and the projection $`\Gamma_V\to\Gamma_{I_n,f}`$ is a bijection, since $`U(I_n)(E)`$ embeds in $`\mathrm{GL}_n(\mathbb A_{E,f})`$. Let $`F_0`$ be the totally real subfield of $`E`$. The group $`\mathbf G=\mathrm{Res}_{F_0/\mathbb Q}U(I_n)`$ is connected reductive over $`\mathbb Q`$, with $`\mathbf G(\mathbb R)\cong G_\infty`$ compact, $`\mathbf G(\mathbb A_f)=G_f`$, and $`\mathbf G(\mathbb Q)=\Gamma_{I_n,f}`$. The subgroup $`K_0`$ is open in $`G_f`$ because requiring all entries of a matrix and its inverse to lie in the open subring $`\widehat{\mathcal O}_E`$ is an open condition. As an open subgroup contained in itself, $`K_0`$ is a level subgroup, so part 6 of [cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md) gives its compactness for the definite standard space. Applying [the class-sum formula for a group compact at infinity](../library/gross_algebraic_modular_forms/assets/lib_class_sum_compact_at_infinity.md) with $`U=K_0`$ gives discreteness of $`\Gamma_{I_n,f}`$ in $`G_f`$. Since the continuous projection $`\Gamma_V\to\Gamma_{I_n,f}`$ is injective, $`\Gamma_V`$ is also discrete in $`G`$ (each singleton is the preimage of an open singleton in $`\Gamma_{I_n,f}`$). Both $`G_f`$ and $`G=G_\infty\times G_f`$ are locally compact, second-countable Hausdorff topological groups with their Borel measurable structures, as $`G_\infty`$ is a finite product of compact unitary groups and $`G_f`$ is a closed subgroup of $`\mathrm{GL}_n(\mathbb A_{E,f})`$. By part 3 of [cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md), cutoffs exist for counting measure on $`\Gamma_V`$ acting on $`G`$ and for counting measure on $`\Gamma_{I_n,f}`$ acting on $`G_f`$. Write $`dx`$ and $`dy`$ for the Haar measures on $`G_\infty`$ and $`G_f`$ in the definition of $`\mu_V`$, so $`\mu_G=dx\otimes dy`$ is a left Haar measure on $`G`$ and $`dy(K_0)=1`$. By the definition of the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) and item 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md), the existence of a cutoff guarantees that the chosen weight $`\beta`$ in $`\mu_V=\beta\,\mu_G`$ is genuinely a cutoff for $`\Gamma_V`$: $`\beta`$ is measurable and $`\sum_{\gamma\in\Gamma_V}\beta(\gamma g)=1`$ for every $`g\in G`$ (in particular, $`0\le\beta(g)\le 1`$ everywhere).

**Step 1: reduction to $`G_f`$.** By [cocompactness for definite spaces](grh_exists_is_compact_of_definite.md), there is a compact set $`C\subseteq G`$ such that every $`g\in G`$ satisfies $`\gamma g\in C`$ for some $`\gamma\in\Gamma_V`$. Since $`F`$ is continuous on $`G`$, it is bounded on $`C`$, and left $`\Gamma_V`$-invariance implies that $`F`$ is bounded on $`G`$. Moreover, $`\mu_V`$ is finite: this is given by part 5 of [cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md), and also follows directly from the compact orbit cover $`C`$. Indeed, $`\Gamma_V`$ is countable (being discrete in the second-countable space $`G`$), $`\mu_G`$ is $`\sigma`$-finite, $`C`$ is closed (hence Borel), and $`1\le\sum_{\gamma\in\Gamma_V}\mathbf 1_C(\gamma g)`$ for every $`g\in G`$; Tonelli's theorem and left invariance of $`\mu_G`$ (via the substitution $`g\mapsto\gamma^{-1}g`$ in each term) therefore give
```math
\mu_V(G)=\int_G\beta(g)\,d\mu_G(g)\le\int_G\beta(g)\sum_{\gamma\in\Gamma_V}\mathbf 1_C(\gamma g)\,d\mu_G(g)=\int_C\sum_{\gamma\in\Gamma_V}\beta(\gamma^{-1}g)\,d\mu_G(g)=\mu_G(C)<\infty,
```
using $`\sum_{\gamma\in\Gamma_V}\beta(\gamma^{-1}g)=1`$ by reindexing $`\gamma\mapsto\gamma^{-1}`$ and finiteness of Haar measure on compact sets. Since $`F`$ is bounded and continuous and $`\mu_V(G)<\infty`$, $`F`$ is $`\mu_V`$-integrable. For any other cutoff $`\beta'`$ of $`\Gamma_V`$ on $`G`$, we have $`0\le\beta'\le 1`$, and Tonelli's theorem on the $`\sigma`$-finite product $`\Gamma_V\times G`$ gives
```math
\sum_{\gamma\in\Gamma_V}\int_G |F(g)|\beta(g)\beta'(\gamma g)\,d\mu_G(g)=\int_G |F(g)|\beta(g)\sum_{\gamma\in\Gamma_V}\beta'(\gamma g)\,d\mu_G(g)=\int_G |F|\,d\mu_V<\infty.
```
By left invariance of $`\mu_G`$ and of $`F`$, the substitution $`g\mapsto\gamma^{-1}g`$ preserves each term, so the same finite bound holds for $`|F(g)|\beta(\gamma^{-1}g)\beta'(g)`$; hence $`F\beta'`$ is $`\mu_G`$-integrable and Fubini's theorem applies to both exchanges, yielding
```math
\int_G F\,d\mu_V=\sum_{\gamma\in\Gamma_V}\int_G F(g)\beta(g)\beta'(\gamma g)\,d\mu_G(g)=\sum_{\gamma\in\Gamma_V}\int_G F(g)\beta(\gamma^{-1}g)\beta'(g)\,d\mu_G(g)=\int_G F(g)\beta'(g)\,d\mu_G(g).
```
Now let $`\beta_f`$ be a cutoff for $`\Gamma_{I_n,f}`$ acting on $`G_f`$, as supplied above. Since $`\Gamma_V\to\Gamma_{I_n,f}`$ is bijective and the projection $`G\to G_f`$ is continuous, $`\beta'(x,y)=\beta_f(y)`$ is measurable and satisfies $`\sum_{\gamma\in\Gamma_V}\beta'(\gamma(x,y))=\sum_{\gamma_f\in\Gamma_{I_n,f}}\beta_f(\gamma_f y)=1`$, so $`\beta'`$ is a cutoff for $`\Gamma_V`$ on $`G`$. Because $`F\beta'`$ is $`(dx\otimes dy)`$-integrable, $`dx`$ and $`dy`$ are $`\sigma`$-finite, and $`0\le\beta_f(y)\le 1`$ is finite for every $`y\in G_f`$, Fubini's theorem gives
```math
\int_GF\,d\mu_V=\int_{G_f}\beta_f(y)\int_{G_\infty}F(x,y)\,dx\,dy=\int_{G_f}\beta_f(y)f(y)\,dy.
```
The function $`f`$ is continuous, since $`F`$ is continuous and $`G_\infty`$ is compact with $`dx(G_\infty)<\infty`$, and bounded, since $`F`$ is bounded. It is left $`\Gamma_{I_n,f}`$-invariant: for $`\gamma\in\Gamma_V`$ with components $`(\gamma_\infty,\gamma_f)`$, left invariance of $`F`$ and of $`dx`$ give $`f(\gamma_fy)=\int_{G_\infty} F(\gamma_\infty x,\gamma_fy)\,dx=f(y)`$. By [cocompactness of the finite adelic image](grh_exists_is_compact_finite_part.md), a compact set $`C_f\subseteq G_f`$ meets every $`\Gamma_{I_n,f}`$-orbit, so the same Tonelli bound gives $`\int_{G_f}\beta_f\,dy\le dy(C_f)<\infty`$; thus $`\beta_f f`$ is $`dy`$-integrable. Write $`q\colon G_f\to\Gamma_{I_n,f}\backslash G_f`$ for the quotient map and set $`m=q_*(\beta_f\,dy)`$. For every nonnegative compactly supported continuous function $`u`$ on $`G_f`$, the orbit sum $`y\mapsto\sum_{\gamma\in\Gamma_{I_n,f}}u(\gamma y)`$ descends to $`\Gamma_{I_n,f}\backslash G_f`$, and integrating it against $`m`$ gives $`\int_{G_f}\beta_f(y)\sum_{\gamma\in\Gamma_{I_n,f}}u(\gamma y)\,dy`$. By Tonelli's theorem (since $`\Gamma_{I_n,f}`$ is discrete in the second-countable group $`G_f`$, hence countable, and $`dy`$ is $`\sigma`$-finite) and left invariance of $`dy`$ via the substitution $`y\mapsto\gamma^{-1}y`$ in each term, this equals $`\int_{G_f}u(y)\sum_{\gamma\in\Gamma_{I_n,f}}\beta_f(\gamma^{-1}y)\,dy=\int_{G_f}u(y)\,dy`$ (as $`\sum_{\gamma\in\Gamma_{I_n,f}}\beta_f(\gamma^{-1}y)=1`$ by reindexing $`\gamma\mapsto\gamma^{-1}`$). This quotient-integral formula identifies $`m`$ with the quotient measure on $`\Gamma_{I_n,f}\backslash G_f`$ normalized by $`dy`$ and counting measure on $`\Gamma_{I_n,f}`$. Since $`f`$ is left $`\Gamma_{I_n,f}`$-invariant and $`\beta_f f`$ is $`dy`$-integrable, the pushforward formula for Bochner integrals identifies $`\int_{G_f}\beta_f(y)f(y)\,dy`$ with $`\int_{\Gamma_{I_n,f}\backslash G_f}f(y)\,dy`$ (the integral against $`m`$ of the function induced by $`f`$ on the quotient).

**Step 2: the class-sum formula.** Let $`H=\{h\in G_f:f(yh)=f(y)\text{ for all }y\}\cap K`$. Right invariance of $`F`$ under $`\{1\}\times L`$ gives $`L\subseteq\{h:f(\cdot\,h)=f\}`$, so $`H`$ is a subgroup containing the open subgroup $`L\cap K`$ and is therefore open; since $`H\subseteq K\subseteq K_0`$, it is a [level subgroup](../definitions/grh_is_level_2.md), hence open and compact by part 6 of [cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md) (which also shows that $`\Gamma_{I_n,f}\backslash G_f/H`$ and the stabilizers $`\Gamma_{I_n,f}\cap g_cHg_c^{-1}`$ are finite). The function $`f`$ is right invariant under $`H`$, so [the class-sum formula for a group compact at infinity](../library/gross_algebraic_modular_forms/assets/lib_class_sum_compact_at_infinity.md), applied to $`\mathbf G`$ with $`U=H`$, gives
```math
\int_{\Gamma_{I_n,f}\backslash G_f}f(y)\,dy=dy(H)\sum_{c\in\Gamma_{I_n,f}\backslash G_f/H}\frac{f(g_c)}{\#(\Gamma_{I_n,f}\cap g_cHg_c^{-1})}.
```

**Step 3: the normalization.** The compact group $`K_0`$ is the disjoint union of finitely many cosets of the open subgroup $`H`$, each of measure $`dy(H)`$, so $`dy(H)=[K_0:H]^{-1}`$, and $`[K_0:H]=[K_0:K]\,[K:H]`$ with all indices finite. Combining with Steps 1 and 2,
```math
\int_GF\,d\mu_V=[K_0:K]^{-1}\,[K:H]^{-1}\sum_{c\in\Gamma_{I_n,f}\backslash G_f/H}\frac{f(g_c)}{\#(\Gamma_{I_n,f}\cap g_cHg_c^{-1})}=[K_0:K]^{-1}\int_{\Gamma_{I_n,f}\backslash G_f}f(y)\,dy_K,
```
the last equality being the definition of the [class integral normalized](../definitions/grh_class_integral.md) at $`K`$, whose finite-support sum here has finite support.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/AlgebraicForms.lean#L28-L34)

```lean
/-- Let V be standard, F automorphic, and K an open subgroup of K₀. Then ∫_{Γ\G} F equals
[K₀:K]⁻¹ times the integral over Γ\G_f, with vol K = 1, of g ↦ ∫_{G_∞} F(x, g) dx. -/
lemma integral_eq_classIntegral_of_isLevel {F} (hF : V.IsAutomorphic F) {K} (o : IsLevel K) : ∫ g,
  F g ∂V.quotMeasure = (stdLevelIndex K : ℂ)⁻¹ * classIntegral stdRatPoints K (∫ x, F ⟨x, ·⟩) := by
  have ⟨a, b, L, k⟩ := hF; induction i
  simp [inf_of_le_left, integral_quotMeasure_eq_classSum b (by tauto) _ (o :=
    ⟨inf_le_of_right_le o.1, (isOpen_mono (H₂ := rightStab _) (show ∀ _ ∈ L.1, ∀ _, _ from
      (by simp [← k · · ⟨_, ·⟩])) L.2).inter o.2⟩) inf_le_left a,
    classIntegral, ← relIndex_inf_mul_relIndex, Rat.smul_def, o.1, field]
```
