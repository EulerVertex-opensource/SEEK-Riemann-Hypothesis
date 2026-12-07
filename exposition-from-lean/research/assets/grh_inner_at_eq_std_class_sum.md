---
type: lemma
title: "Class-sum formula for the automorphism-twisted pairing of level forms"
status: draft
source:
  kind: note
depends_on: [grh_level_of_le_kf, grh_gram_form_map_weight_rep, grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_inner_at, grh_std_class_sum, grh_level_of_2, grh_gram_form, grh_smooth_pairing, grh_level_places, grh_place_at, grh_level_form, grh_weyl_index, grh_has_finite_type, grh_class_integral, grh_is_level_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LevelPlaces.LevelForm.innerAt_eq_stdClassSum"
  module: "Lib.Adelic.CuspForms.LevelForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/LevelForms.lean"
  lines: "108-114"
  statement_hash: "5706d21952d4"
  proof_hash: "3b82c973afe8"
---

## Statement

Let $`E`$ be a CM number field equipped with a complex embedding inducing each infinite place, and let $`n`$ be a finite index type. Let $`\mathsf P`$ be a [level-places datum](../definitions/grh_level_places.md), with finite chosen and twist index sets whose disjoint union $`I`$ indexes the [finite places](../definitions/grh_place_at.md) $`w_i`$. The family is injective and satisfies $`\overline{w_i}\ne w_j`$ for every $`i,j\in I`$. For each finite place $`w`$, let $`k_w`$ be the residue field of the completion at $`w`$. Fix a subgroup $`H\le\prod_{i\in I}\mathrm{GL}_n(k_{w_i})`$, a unital multiplicative homomorphism $`\chi:H\to\mathbb C`$, and weights $`\kappa:V_E^\infty\to(\mathbb N\to\mathbb N)`$ and $`e:V_E^\infty\to\mathbb Z`$. Let $`\sigma`$ be a field automorphism of $`\mathbb C`$, and let $`\varphi,\varphi'\in\mathcal A_{\kappa,e}`$ be [level forms](../definitions/grh_level_form.md) for $`(\mathsf P,H,\chi,\kappa,e)`$.

Write $`G_f`$ for the finite adelic unitary group of the standard definite space $`I_n`$, $`\Gamma\le G_f`$ for the image of its rational unitary group, and $`K_0`$ for the stabilizer of the standard integral adelic lattice. Let $`K`$ be the [level subgroup](../definitions/grh_level_of_2.md) of $`K_0`$ attached to $`(w_i)`$ and $`H`$, consisting of the elements whose reductions at the $`w_i`$ lie in $`H`$, and let $`r:K\to H`$ be the reduction map. The level forms are functions on $`G_f`$ with values in $`\mathbb C^{I_{n,\kappa}}`$, where $`I_{n,\kappa}`$ is the [Weyl index set](../definitions/grh_weyl_index.md). They have open right stabilizers, are left equivariant under the rational unitary group through the standard weight representation $`\rho_{\kappa,e}`$, and satisfy $`\psi(gx)=\chi(r(x))\psi(g)`$ for $`g\in G_f`$ and $`x\in K`$.

Let $`G`$ be the integral Weyl Gram matrix for $`\kappa`$, viewed over $`\mathbb C`$, and apply $`\sigma`$ to vectors coordinatewise. The [twisted pairing](../definitions/grh_inner_at.md) $`\langle\cdot,\cdot\rangle_\sigma`$ is the [smooth pairing](../definitions/grh_smooth_pairing.md) for $`G`$ with scalar involution $`z\mapsto\sigma^{-1}(\overline{\sigma(z)})`$, normalized by the class integral at $`K_0`$ and multiplied by $`[K_0:K]`$. For a representative $`g_c`$ of each double coset $`c\in\Gamma\backslash G_f/K`$, one has
```math
\langle\varphi,\varphi'\rangle_\sigma
=\sigma^{-1}\!\left(\sum_{c\in\Gamma\backslash G_f/K}
\frac{\overline{\sigma(\varphi(g_c))}^{\mathsf T}G\,\sigma(\varphi'(g_c))}
{|\Gamma\cap g_cKg_c^{-1}|}\right).
```
The weighted sum inside $`\sigma^{-1}`$ is the standard [class sum](../definitions/grh_std_class_sum.md) at $`K`$.

## Proof

Let $`B_\sigma`$ be the form on the weight coordinate space obtained by applying $`z\mapsto\sigma^{-1}(\overline{\sigma(z)})`$ to each coordinate of the first vector before taking the matrix product with $`G`$ and the second vector. Since $`G`$ has integer entries, applying $`\sigma`$ to this finite matrix product gives
```math
\sigma(B_\sigma(u,v))=\overline{\sigma(u)}^{\mathsf T}G\,\sigma(v)
=\langle\sigma\circ u,\sigma\circ v\rangle_{G_{n,\kappa}},
```
the [Gram form](../definitions/grh_gram_form.md) of $`\sigma\circ u`$ and $`\sigma\circ v`$.
Put $`f(g)=B_\sigma(\varphi(g),\varphi'(g))`$. The [invariance of the Gram form under the weight representation](grh_gram_form_map_weight_rep.md) gives invariance of the right-hand side under the simultaneous replacement of $`u,v`$ by $`\rho_{\kappa,e}(\gamma)u,\rho_{\kappa,e}(\gamma)v`$ for every rational unitary element $`\gamma`$. Injectivity of $`\sigma`$ therefore gives invariance of $`B_\sigma`$ under the same action. The left equivariance of the forms now gives $`f(\delta g)=f(g)`$ for every $`\delta\in\Gamma`$.

The residue fields are finite. Since $`n`$ and $`I`$ are finite, each matrix group in the product is finite, so $`H`$ is finite. Fix $`x\in K`$ and put $`a=\sigma(\chi(r(x)))`$. By Lagrange's theorem, $`r(x)^{|H|}=1`$. Multiplicativity and preservation of $`1`$ give $`a^{|H|}=1`$. Thus $`|a|^{|H|}=1`$, and $`|H|>0`$ implies $`|a|=1`$. The right transformation law of both forms then yields
```math
\sigma(f(gx))=\overline a\,a\,\sigma(f(g))=\sigma(f(g)).
```
By injectivity, $`f`$ is right $`K`$-invariant. Both $`f`$ and $`\sigma\circ f`$ therefore take a single value on each double coset.

Put $`L=K_0\cap\mathrm{Stab}_R(f)`$, where $`\mathrm{Stab}_R(f)=\{k\in G_f:\forall g\in G_f,\,f(gk)=f(g)\}`$. By [containment of the level subgroup](grh_level_of_le_kf.md) in $`K_0`$ and right $`K`$-invariance of $`f`$, we have $`K\le L\le K_0`$. Since $`n`$ and $`I`$ are finite, $`K`$ is a [level subgroup](../definitions/grh_is_level_2.md) (open in $`G_f`$ and contained in $`K_0`$) by part 7 of [cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md). Because $`G_f`$ is a topological group and $`K`$ is open, every left coset of $`K`$ is open, so both $`L`$ and $`K_0`$ are unions of open cosets of $`K`$ and are therefore also [level subgroups](../definitions/grh_is_level_2.md). Applying part 6 of [cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md) to the definite space $`I_n`$ shows that the pairs $`(\Gamma,K)`$, $`(\Gamma,L)`$, and $`(\Gamma,K_0)`$ are all [of finite type](../definitions/grh_has_finite_type.md). In particular, $`K_0`$ is compact, the double-coset sets $`\Gamma\backslash G_f/K`$ and $`\Gamma\backslash G_f/L`$ are finite, and every stabilizer $`\Gamma\cap gKg^{-1}`$ or $`\Gamma\cap gLg^{-1}`$ ($`g\in G_f`$) is finite and nonempty (as it contains the identity), hence has positive integer order. Since the left cosets of the open subgroup $`K`$ in $`K_0`$ form a disjoint open cover of the nonempty compact set $`K_0`$, the index $`d=[K_0:K]`$ is finite and positive. Because $`K\le L\le K_0`$, multiplicativity of subgroup indices gives $`d=[K_0:L][L:K]`$, with both factors finite and positive.

We next prove the level-change identity relating the class sums of $`f`$ at $`K`$ and at $`L`$. For $`U\in\{K,L\}`$ and $`x,y\in G_f`$, put
```math
T_U(y,x)=\{\gamma\in\Gamma:y^{-1}\gamma x\in U\}.
```
If $`\Gamma yU\ne\Gamma xU`$, then $`T_U(y,x)`$ is empty. If $`\Gamma yU=\Gamma xU`$, choose $`\gamma_0\in\Gamma`$ with $`y^{-1}\gamma_0 x\in U`$; for $`\gamma\in\Gamma`$ we have $`y^{-1}\gamma x=(y^{-1}\gamma\gamma_0^{-1}y)(y^{-1}\gamma_0 x)`$, so $`\gamma\in T_U(y,x)`$ if and only if $`\gamma\gamma_0^{-1}\in\Gamma\cap yUy^{-1}`$. Thus right multiplication by $`\gamma_0^{-1}`$ gives a bijection $`T_U(y,x)\to\Gamma\cap yUy^{-1}`$, whence $`|T_U(y,x)|=|\Gamma\cap yUy^{-1}|`$. Moreover, writing $`x=\gamma_1 yu`$ with $`\gamma_1\in\Gamma`$ and $`u\in U`$, conjugation by $`\gamma_1`$ identifies $`\Gamma\cap yUy^{-1}`$ with $`\Gamma\cap xUx^{-1}`$, so $`|\Gamma\cap yUy^{-1}|=|\Gamma\cap xUx^{-1}|`$.

Choose a set $`Q`$ of left coset representatives of $`K`$ in $`L`$, so $`|Q|=[L:K]`$ and $`L=\bigsqcup_{q\in Q}qK`$. For every $`x,y\in G_f`$ and $`\gamma\in\Gamma`$, we have $`y^{-1}\gamma x\in L`$ if and only if $`(yq)^{-1}\gamma x=q^{-1}y^{-1}\gamma x\in K`$ for a unique $`q\in Q`$, and hence
```math
|T_L(y,x)|=\sum_{q\in Q}|T_K(yq,x)|.
```
Let $`y_b`$ ($`b\in\Gamma\backslash G_f/L`$) and $`g_c`$ ($`c\in\Gamma\backslash G_f/K`$) be chosen double-coset representatives. For any $`x\in G_f`$, there is a unique $`b\in\Gamma\backslash G_f/L`$ with $`\Gamma y_b L=\Gamma xL`$; since $`f`$ is left $`\Gamma`$-invariant and right $`L`$-invariant, $`f(x)=f(y_b)`$ for this $`b`$, while $`|T_L(y_b,x)|=|\Gamma\cap y_bLy_b^{-1}|>0`$ and $`|T_L(y_{b'},x)|=0`$ for all $`b'\ne b`$. Therefore
```math
f(x)=\sum_{b\in\Gamma\backslash G_f/L}\frac{|T_L(y_b,x)|}{|\Gamma\cap y_bLy_b^{-1}|}\,f(y_b).
```
Substituting $`x=g_c`$ into the class sum of $`f`$ at $`K`$, expanding $`|T_L(y_b,g_c)|=\sum_{q\in Q}|T_K(y_bq,g_c)|`$, and interchanging the finite sums yields
```math
\sum_{c\in\Gamma\backslash G_f/K}\frac{f(g_c)}{|\Gamma\cap g_cKg_c^{-1}|}
=\sum_{b\in\Gamma\backslash G_f/L}\frac{f(y_b)}{|\Gamma\cap y_bLy_b^{-1}|}\sum_{q\in Q}\sum_{c\in\Gamma\backslash G_f/K}\frac{|T_K(y_bq,g_c)|}{|\Gamma\cap g_cKg_c^{-1}|}.
```
For each $`b`$ and $`q\in Q`$, there is a unique $`c\in\Gamma\backslash G_f/K`$ with $`\Gamma y_bqK=\Gamma g_cK`$. For that $`c`$, we have $`|T_K(y_bq,g_c)|=|\Gamma\cap y_bqK(y_bq)^{-1}|=|\Gamma\cap g_cKg_c^{-1}|>0`$, while for all other $`c`$ the numerator vanishes. Hence the inner sum over $`c`$ equals $`1`$ for every $`q\in Q`$, and summing over $`q\in Q`$ gives $`|Q|=[L:K]`$. Thus
```math
\sum_{c\in\Gamma\backslash G_f/K}\frac{f(g_c)}{|\Gamma\cap g_cKg_c^{-1}|}
=[L:K]\sum_{b\in\Gamma\backslash G_f/L}\frac{f(y_b)}{|\Gamma\cap y_bLy_b^{-1}|}.
```

Since $`\Gamma\backslash G_f/L`$ is finite and $`[K_0:L]`$ and all stabilizers $`\Gamma\cap y_bLy_b^{-1}`$ are finite and positive, the definition of the [class integral](../definitions/grh_class_integral.md) at $`K_0`$ gives
```math
\int_{\Gamma\backslash G_f}f\,dg_{K_0}
=[K_0:L]^{-1}\sum_{b\in\Gamma\backslash G_f/L}\frac{f(y_b)}{|\Gamma\cap y_bLy_b^{-1}|}
=[K_0:L]^{-1}[L:K]^{-1}\sum_{c\in\Gamma\backslash G_f/K}\frac{f(g_c)}{|\Gamma\cap g_cKg_c^{-1}|}
=d^{-1}\sum_{c\in\Gamma\backslash G_f/K}\frac{f(g_c)}{|\Gamma\cap g_cKg_c^{-1}|}.
```
By the definitions of the [twisted pairing](../definitions/grh_inner_at.md) and of the [smooth pairing](../definitions/grh_smooth_pairing.md), since $`K\cap K_0=K`$ and $`d=[K_0:K]`$ is finite and positive, $`\langle\varphi,\varphi'\rangle_\sigma`$ equals $`d`$ times this class integral. Cancelling $`d`$ leaves the class sum of $`f`$ at $`K`$, where the finite-support sum is a genuine finite sum with positive integer stabilizer denominators. Applying $`\sigma`$ commutes with this finite sum and its rational stabilizer weights, since every field automorphism of $`\mathbb C`$ fixes $`\mathbb Q`$. Substituting the displayed formula for $`\sigma(f(g_c))`$ and applying $`\sigma^{-1}`$ gives the claimed identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/LevelForms.lean#L108-L114)

```lean
/-- The pairing `LevelPlaces.LevelForm.innerAt` σ of φ and φ′ is σ⁻¹ of the class sum, over the
level, of conj(σφ(g))ᵀ G σφ′(g), with G the integral Gram matrix of weight κ. -/
lemma LevelForm.innerAt_eq_stdClassSum : innerAt σ φ φ' =
  σ⁻¹ (stdClassSum (levelOf _ H) fun g ↦ gramForm (σ ∘ φ g) (σ ∘ φ' g)) := by
  unfold innerAt; generalize_proofs; dsimp [smoothPairing]
  rw [classIntegral_eq_of_le (pairing_mem_smoothInvariants ‹_› ..).1 (fun k hk g ↦ σ.injective (by
    simp [← mul_assoc, RCLike.mul_conj, ← map_pow, @Complex.norm_eq_one_of_pow_eq_one _
    (.card H), ne_of_gt, fun φ : LevelForm .. ↦ (congr($(φ.2 ⟨_, hk⟩).1 g) : φ.toSmoothForm.1 _ =
    χ _ • φ.toSmoothForm.1 g)])) (levelOf_le_Kf (H := H))]; simp [mul_comm]; rfl
```
