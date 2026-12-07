---
type: lemma
title: "Trivial lift equals the class sum of the right-translated kernel form"
status: draft
source:
  kind: note
depends_on: [grh_kernel_form_invariant]
uses_definitions: [grh_trivial_lift, grh_std_class_sum, grh_l_value_data_chosen_level, grh_kernel_form, grh_weil_data, grh_l_value_data, grh_form_v, grh_class_sum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LValueData.trivialLift_eq_stdClassSum_translate"
  module: "New.Exchange.AlgebraicPartDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/AlgebraicPartDefs.lean"
  lines: "161-164"
  statement_hash: "372808217d90"
  proof_hash: "f6d2d0652120"
---

## Statement

Let $`E`$ be a CM field with a CM type, $`n`$ a finite index set, $`\mathcal W_E`$ [Weil data](../definitions/grh_weil_data.md) on $`E`$, and $`\mathcal X`$ a [level, jet and character datum](../definitions/grh_l_value_data.md) for $`(E,n)`$. Write $`G=G_f(E,1)`$ for the finite adelic unitary group of rank one, $`\Gamma=\Gamma_{I_1,f}`$ for the image of the rational points of the standard definite line $`I_1`$, $`K=K_{\mathrm{chosen}}`$ for the [principal congruence subgroup at the chosen places](../definitions/grh_l_value_data_chosen_level.md), and $`f(g)=K_{\mathcal X,g}`$ for the [kernel form](../definitions/grh_kernel_form.md), a function $`G\to\mathcal F_V`$ with values in the [space of algebraic forms at auxiliary level](../definitions/grh_form_v.md). For every $`g\in G`$,
```math
\Xi=\Sigma_{\Gamma\backslash G/K}\bigl(h\mapsto f(hg)\bigr).
```
Here the [trivial lift](../definitions/grh_trivial_lift.md) $`\Xi`$ is by definition $`\Sigma_{\Gamma\backslash G/K}(f)`$, where the [stabilizer-weighted sum](../definitions/grh_class_sum.md) is $`\Sigma_{\Gamma\backslash G/K}(F)=\sum_c \bigl(\#(\Gamma\cap g_cKg_c^{-1})\bigr)^{-1}F(g_c)`$, summed over the double cosets $`c`$ with fixed representatives $`g_c`$. So the claim is that $`\Sigma_{\Gamma\backslash G/K}(f)`$ is unchanged when $`f`$ is replaced by its right translate $`h\mapsto f(hg)`$.

## Proof

1. **Expansion of definitions.** Set $`F(h)=f(hg)`$ for $`h\in G`$. By the definitions of the [trivial lift](../definitions/grh_trivial_lift.md), the [class sum for the standard definite space](../definitions/grh_std_class_sum.md), and the [stabilizer-weighted sum](../definitions/grh_class_sum.md), we have $`\Xi=\Sigma_{\Gamma\backslash G/K}(f)`$, and for any function $`H\colon G\to\mathcal F_V`$ (note that $`\mathcal F_V`$ is a complex vector space, hence a $`\mathbb Q`$-module),

   $`\displaystyle \Sigma_{\Gamma\backslash G/K}(H)=\sum_{c\in\Gamma\backslash G/K}^{\mathrm{fin}} a_c^{-1}\cdot H(g_c),`$

   where $`g_c\in G`$ is the fixed representative of the double coset $`c`$, $`a_c\in\mathbb N`$ is the cardinality of the stabilizer $`\Gamma\cap g_cKg_c^{-1}`$ when finite and $`0`$ when infinite (viewed in $`\mathbb Q`$ with $`0^{-1}=0`$), and the finite-support sum adds the nonzero terms if finitely many are nonzero and equals $`0`$ otherwise. We must show $`\Sigma_{\Gamma\backslash G/K}(f)=\Sigma_{\Gamma\backslash G/K}(F)`$.
2. **Commutativity and right-translation bijection on double cosets.** By definition, $`G=G_f(E,1)=\{u\in\mathrm{GL}_1(\mathbb A_{E,f}):u^*u=I_1\}`$ consists of $`1\times 1`$ matrices over the commutative ring $`\mathbb A_{E,f}`$, so $`G`$ is abelian. Define $`\phi_g\colon\Gamma\backslash G/K\to\Gamma\backslash G/K`$ by

   $`\displaystyle \phi_g(\Gamma hK)=\Gamma(hg)K.`$

   This is well-defined: if $`\Gamma h_1K=\Gamma h_2K`$, then $`h_2\in\Gamma h_1K`$, so $`h_2=\gamma h_1k`$ for some $`\gamma\in\Gamma`$ and $`k\in K`$; because $`G`$ is abelian, $`h_2g=\gamma h_1kg=\gamma(h_1g)k\in\Gamma(h_1g)K`$, and hence $`\Gamma(h_2g)K=\Gamma(h_1g)K`$. The same argument gives a well-defined map $`\phi_{g^{-1}}(\Gamma hK)=\Gamma(hg^{-1})K`$, which is a two-sided inverse to $`\phi_g`$ since $`(hg)g^{-1}=h=(hg^{-1})g`$. Therefore $`\phi_g`$ is a bijection of $`\Gamma\backslash G/K`$ onto itself.
3. **Matching weights and values.** Fix $`c\in\Gamma\backslash G/K`$. Since $`g_c`$ represents $`c`$, we have $`c=\Gamma g_cK`$ and $`d:=\phi_g(c)=\Gamma(g_cg)K`$. Since $`G`$ is abelian, conjugation by any element of $`G`$ is the identity, so

   $`\displaystyle \Gamma\cap g_cKg_c^{-1}=\Gamma\cap K=\Gamma\cap g_dKg_d^{-1},`$

   and therefore the stabilizer weights coincide: $`a_c=a_d`$. Moreover, because $`g_d`$ is a representative of $`d=\Gamma(g_cg)K`$, there exist $`\gamma\in\Gamma`$ and $`k\in K`$ such that $`g_d=\gamma(g_cg)k`$. By the [rational and principal congruence invariance of the kernel form](grh_kernel_form_invariant.md), $`f`$ is left $`\Gamma`$-invariant and right $`K`$-invariant, so

   $`\displaystyle f(g_d)=f\bigl(\gamma(g_cgk)\bigr)=f\bigl((g_cg)k\bigr)=f(g_cg)=F(g_c).`$

   Consequently, for every $`c\in\Gamma\backslash G/K`$,

   $`\displaystyle a_c^{-1}\cdot F(g_c)=a_{\phi_g(c)}^{-1}\cdot f(g_{\phi_g(c)}).`$

4. **Reindexing the sum.** Let $`S_F=\{c\in\Gamma\backslash G/K : a_c^{-1}\cdot F(g_c)\ne 0\}`$ and $`S_f=\{d\in\Gamma\backslash G/K : a_d^{-1}\cdot f(g_d)\ne 0\}`$. Because $`\phi_g`$ is a bijection satisfying $`a_c^{-1}\cdot F(g_c)=a_{\phi_g(c)}^{-1}\cdot f(g_{\phi_g(c)})`$ for all $`c`$, it restricts to a bijection $`S_F\xrightarrow{\sim}S_f`$. If $`S_F`$ is finite, then $`S_f`$ is finite and reindexing the finite sum along $`\phi_g|_{S_F}`$ yields

   $`\displaystyle \Sigma_{\Gamma\backslash G/K}(F) =\sum_{c\in S_F} a_c^{-1}\cdot F(g_c) =\sum_{c\in S_F} a_{\phi_g(c)}^{-1}\cdot f(g_{\phi_g(c)}) =\sum_{d\in S_f} a_d^{-1}\cdot f(g_d) =\Sigma_{\Gamma\backslash G/K}(f).`$

   If $`S_F`$ is infinite, then $`S_f`$ is also infinite, so both finite-support sums equal $`0`$. In either case, $`\Xi=\Sigma_{\Gamma\backslash G/K}(f)=\Sigma_{\Gamma\backslash G/K}(F)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/AlgebraicPartDefs.lean#L161-L164)

```lean
lemma LValueData.trivialLift_eq_stdClassSum_translate g : X.trivialLift = stdClassSum X.chosenLevel
  (X.kernelForm <| · * g) := by rw [stdClassSum, classSum_eq_relIndex_smul le_rfl g _
  fun _ ↦ X.kernelForm_invariant.elim apply_doubleCoset_out _] <;> simp [trivialLift,
  SetLike.ext_iff, mul_comm' g]
```
