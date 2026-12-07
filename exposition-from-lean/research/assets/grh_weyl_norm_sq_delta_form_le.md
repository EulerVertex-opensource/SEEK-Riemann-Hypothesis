---
type: lemma
title: "Squared Weyl norm bound for a conjugated delta form"
status: draft
source:
  kind: note
depends_on: [grh_sqrt_weyl_norm_sq_sum_le, grh_weyl_norm_sq_comp_smul, grh_gram_form_apply, grh_gram_form_map_weight_rep, grh_weyl_norm_sq_nonneg]
uses_definitions: [grh_weyl_norm_sq, grh_delta_form, grh_weight_rep, grh_weyl_index, grh_gram_form]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weylNormSq_deltaForm_le"
  module: "Lib.Adelic.CuspForms.ClassReps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/ClassReps.lean"
  lines: "119-126"
  statement_hash: "0fa6f48262b7"
  proof_hash: "4699934f54c3"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place, and let $`n`$ be a finite row index set. Write $`G_f=U(I_n)(\mathbb A_{E,f})`$ for the finite adelic unitary group of the identity Hermitian form, and let $`\gamma\mapsto\gamma_f`$ be the finite adelic embedding $`U(I_n)(E)\to G_f`$, with image $`\Gamma`$. Let $`K\le G_f`$ be open and compact. Assume that $`\Gamma\backslash G_f/K`$ is finite and that $`\Gamma\cap yKy^{-1}`$ is finite for every $`y\in G_f`$.

Write $`\Phi`$ for the set of infinite places of $`E`$. Let $`\kappa:\Phi\to(\mathbb N\to\mathbb N)`$ and $`e:\Phi\to\mathbb Z`$. Put $`W=\mathbb C^{I_{n,\kappa}}`$, where the [Weyl index set](../definitions/grh_weyl_index.md) $`I_{n,\kappa}`$ indexes families of chosen standard tableaux, with row set $`n`$, height bound $`|n|`$, and column multiplicities $`\kappa(\tau)`$ at each $`\tau\in\Phi`$. Let $`\chi:K\to\mathbb C`$ be a multiplicative monoid homomorphism equal to $`1`$ on a neighborhood of the identity in $`K`$. Assume that $`\chi(k)`$ has finite multiplicative order for every $`k\in K`$.

Let $`\rho=\rho^{I_n}_{\kappa,e}`$ be the [weight representation](../definitions/grh_weight_rep.md) of weight $`(\kappa,e)`$ on $`W`$ attached to the standard space $`I_n`$, and let $`\delta_x(v)`$ denote the [delta form](../definitions/grh_delta_form.md) formed with $`\gamma\mapsto\gamma_f`$, $`\rho`$, and $`\chi`$. For $`w\in W`$ put $`Q(w)=\mathrm{Re}(w^*Hw)`$, where $`H`$ is the integer Weyl Gram matrix viewed over $`\mathbb C`$. Then for every field automorphism $`\sigma`$ of $`\mathbb C`$, every $`x\in G_f`$, every $`v\in W`$, and every $`g\in G_f`$,

```math
Q\bigl(\sigma\circ\delta_x(v)(g)\bigr)
\le |\Gamma\cap xKx^{-1}|^2\,Q(\sigma\circ v).
```

Here $`\sigma`$ acts coordinatewise and the finite cardinality is viewed as a real number.

## Proof

Fix $`\sigma,x,v,g`$ and write $`M=|\Gamma\cap xKx^{-1}|`$. For the standard space $`I_n`$, the homomorphism $`\gamma\mapsto\gamma_f`$ applies the canonical ring map $`E\to\mathbb A_{E,f}`$ entrywise; since $`E`$ is a field and $`\mathbb A_{E,f}`$ is a nontrivial ring (as the number field $`E`$ has at least one finite place), this map is injective, so $`\gamma\mapsto\gamma_f`$ is an injective group homomorphism with image $`\Gamma`$. Consider the transporter set

```math
S=\{\gamma\in U(I_n)(E):x^{-1}\gamma_fg\in K\},
```

and for $`\gamma\in S`$ put $`k_\gamma=x^{-1}\gamma_fg\in K`$. If $`\gamma\in S`$, then $`g=\gamma_f^{-1}xk_\gamma\in\Gamma xK`$, so $`\Gamma xK=\Gamma gK`$. Conversely, if $`\Gamma xK=\Gamma gK`$, then $`g=hxk`$ for some $`h\in\Gamma`$ and $`k\in K`$; writing $`h^{-1}=(\gamma_0)_f`$ for a rational element $`\gamma_0\in U(I_n)(E)`$ gives $`x^{-1}(\gamma_0)_fg=k\in K`$, so $`\gamma_0\in S`$. Thus $`S`$ is nonempty if and only if $`\Gamma xK=\Gamma gK`$, and when $`\Gamma xK\ne\Gamma gK`$ the set $`S`$ is empty, with $`|S|=0`$. When $`\Gamma xK=\Gamma gK`$, fix $`\gamma_0\in S`$ and consider the map $`\gamma\mapsto\gamma_f(\gamma_0)_f^{-1}`$ on $`S`$. For every $`\gamma\in S`$, we have $`\gamma_f(\gamma_0)_f^{-1}\in\Gamma`$ and

```math
x^{-1}\bigl(\gamma_f(\gamma_0)_f^{-1}\bigr)x=(x^{-1}\gamma_fg)\bigl(x^{-1}(\gamma_0)_fg\bigr)^{-1}=k_\gamma k_{\gamma_0}^{-1}\in K,
```

so $`\gamma_f(\gamma_0)_f^{-1}\in\Gamma\cap xKx^{-1}`$. This map is injective because $`\gamma\mapsto\gamma_f`$ and right multiplication by $`(\gamma_0)_f^{-1}`$ are injective. It is also surjective onto $`\Gamma\cap xKx^{-1}`$: given $`h\in\Gamma\cap xKx^{-1}`$, we have $`h\in\Gamma`$ and $`x^{-1}hx\in K`$, so $`h(\gamma_0)_f\in\Gamma`$ has a preimage $`\gamma\in U(I_n)(E)`$ with $`\gamma_f=h(\gamma_0)_f`$, which lies in $`S`$ since

```math
x^{-1}\gamma_fg=x^{-1}h(\gamma_0)_fg=(x^{-1}hx)\bigl(x^{-1}(\gamma_0)_fg\bigr)=(x^{-1}hx)k_{\gamma_0}\in K,
```

and satisfies $`\gamma_f(\gamma_0)_f^{-1}=h`$. Hence $`S`$ is in bijection with the finite set $`\Gamma\cap xKx^{-1}`$ whenever $`\Gamma xK=\Gamma gK`$, so $`S`$ is finite with $`|S|=M`$ if $`\Gamma xK=\Gamma gK`$ and $`|S|=0`$ otherwise; in particular, $`|S|\le M`$. Expanding the definition of $`\delta_x`$, the membership test in each summand takes the branch $`k_\gamma\in K`$, so that

```math
\delta_x(v)(g)=\sum_{\gamma\in S}w_\gamma,
\qquad w_\gamma=\chi(k_\gamma)\,\rho(\gamma^{-1})v.
```

By the [evaluation of the complex Weyl Gram form](grh_gram_form_apply.md), $`Q(w)`$ is the real part of the [Gram form](../definitions/grh_gram_form.md) $`\langle w,w\rangle_{G_{n,\kappa}}`$. Apply the [invariance of the Gram form after a complex ring endomorphism of the weight coordinates](grh_gram_form_map_weight_rep.md) to the ring homomorphism underlying $`\sigma`$, the rational unitary element $`\gamma^{-1}`$, and the pair $`(v,v)`$. Taking real parts yields

```math
Q\bigl(\sigma\circ(\rho(\gamma^{-1})v)\bigr)=Q(\sigma\circ v).
```

For each $`\gamma\in S`$, there is an integer $`m\ge 1`$ with $`\chi(k_\gamma)^m=1`$. Applying $`\sigma`$ and taking absolute values gives $`|\sigma(\chi(k_\gamma))|^m=1`$, hence $`|\sigma(\chi(k_\gamma))|=1`$. By the [scaling rule for the Weyl squared norm after composition with a multiplicative map](grh_weyl_norm_sq_comp_smul.md), scaling by $`\chi(k_\gamma)`$ before applying $`\sigma`$ multiplies the squared Gram norm by $`|\sigma(\chi(k_\gamma))|^2`$. Thus $`Q(\sigma\circ w_\gamma)=Q(\sigma\circ v)`$ for every $`\gamma\in S`$.

Now the [finite-sum triangle inequality for the twisted Weyl norm](grh_sqrt_weyl_norm_sq_sum_le.md) gives

```math
\sqrt{Q\bigl(\sigma\circ\delta_x(v)(g)\bigr)}
\le \sum_{\gamma\in S}\sqrt{Q(\sigma\circ w_\gamma)}
=|S|\sqrt{Q(\sigma\circ v)}
\le M\sqrt{Q(\sigma\circ v)}.
```

This includes the empty transporter, for which the sum is zero. By the [nonnegativity of the squared Weyl norm](grh_weyl_norm_sq_nonneg.md), both squared Gram norms are nonnegative. The two ends of the displayed inequality are therefore nonnegative, so squaring preserves the inequality and gives the stated bound.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/ClassReps.lean#L119-L126)

```lean
/-- For a level K with a character χ whose values have finite order and σ ∈ Aut ℂ, the value at
any g of the delta form δ_x(v) on U(I_n) satisfies ‖σ δ_x(v)(g)‖² ≤ |Aut(x)|²·‖σ v‖² in the
Gram norm. -/
lemma weylNormSq_deltaForm_le (hχ : ∀ k, IsOfFinOrder (χ k)) (σ : ℂ ≃+* ℂ) x v g :
  weylNormSq (σ ∘ (deltaForm stdEmbFin (Space.weightRep κ e _) χ x v).1.1 g) ≤
  Nat.card (classAut stdEmbFin.range K x) ^ 2 * weylNormSq (σ ∘ v) := by
  rw [← Real.sqrt_le_sqrt_iff (by bound)]; simp [deltaForm]
  grw [sqrt_weylNormSq_sum_le, Finset.sum_le_card_nsmul]; simp; gcongr
  grind
  intros; split; erw [weylNormSq_comp_smul, weylNormSq, ← gramForm_apply, gramForm_map_weightRep σ,
    (σ.toMonoidHom.isOfFinOrder (hχ _)).norm_eq_one]; repeat simp [weylNormSq, gramForm_apply]
```
