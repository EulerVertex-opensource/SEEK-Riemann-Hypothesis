---
type: lemma
title: "Composition of naming operators for disjoint sets of finite places"
status: draft
source:
  kind: note
depends_on: [grh_exists_schrodinger_comb_eq, grh_u3f1_name, grh_name_schrodinger_act_box_indicator, grh_proj_on_union, grh_proj_on_u3f1, grh_weil_model_complete_schwartz_bruhat, grh_forall_psi0_mul_eq_one_iff]
uses_definitions: [grh_is_schwartz_bruhat_2, grh_name, grh_schrodinger_act, grh_fin_vec_2, grh_weil_data, grh_space_2, grh_std_lattice_psi0, grh_schrodinger_comb, grh_proj_on]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.name_union"
  module: "Lib.Weil.MixedModel.NameWeilAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameWeilAction.lean"
  lines: "164-173"
  statement_hash: "0fbc4d6f037a"
  proof_hash: "5bd0368fc619"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`I`$ be a finite index set, let $`s:I\to\mathbb Z^\times`$, and write $`X=\mathbb A_{E,f}^I`$. Fix a set $`S`$ of finite places of $`E`$, a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) $`V`$ for $`(E,I,s)`$, and a function $`\Psi:X\to\mathbb C`$ that is [Schwartz–Bruhat](../definitions/grh_is_schwartz_bruhat_2.md) above $`S`$. Here a function is Schwartz–Bruhat above a set $`R`$ if it depends only on its input at places in $`R`$, is locally constant on $`X`$, and the projections onto $`R`$ of the vectors where it is nonzero lie in a compact subset of $`X`$. The projection onto $`R`$ sets every component outside $`R`$ to zero.

Let $`\Psi':X\to\mathbb C`$ and let $`T`$ be a set of finite places of $`E`$. Suppose $`S\cup T`$ is disjoint from its complex conjugate and $`S\cap T=\varnothing`$. If $`\Psi'`$ is Schwartz–Bruhat above $`T`$, then for every $`f`$ in the adelic Banach model $`\mathcal S(V)`$,

```math
\mathcal N_{S\cup T}(\Psi\Psi')f=\mathcal N_S(\Psi)\bigl(\mathcal N_T(\Psi')f\bigr),
```

where $`\mathcal N_R(\Phi)`$ is the operator assigned to $`\Phi`$ by the [naming map](../definitions/grh_name.md) of $`V`$ above $`R`$, and $`\Psi\Psi'`$ is the pointwise product.

## Proof

Set $`U=S\cup T`$. For any set $`R`$ of finite places, write $`R\cup\overline R`$ for its conjugation closure, and let $`e_R`$ be the finite adele equal to $`1`$ on $`R`$ and $`0`$ elsewhere. Both $`S`$ and $`T`$ are disjoint from their conjugates because each is contained in $`U`$. Also $`(S\cup\overline S)\cap(T\cup\overline T)=\varnothing`$. Indeed, $`S\cap T=\varnothing`$ gives $`\overline S\cap\overline T=\varnothing`$, and $`U\cap\overline U=\varnothing`$ rules out both mixed intersections.

Write $`\mathbf 1_{\Lambda_R}`$ for the indicator of the vectors integral in each coordinate at every place of $`R`$. Write $`\sigma_R(v)`$ for the [Schrödinger translation above](../definitions/grh_schrodinger_act.md) $`R`$, so for $`v,x\in X`$ and $`F:X\to\mathbb C`$,

```math
(\sigma_R(v)F)(x)=\psi_0\!\left(\tfrac12\sum_{i\in I}\overline{v_i}\,e_R(2x_i+v_i)\right)F(x+v),
```

where $`\psi_0`$ is the [additive character attached to the Weil datum](../definitions/grh_std_lattice_psi0.md). By the [finite Schrödinger expansions of Schwartz–Bruhat functions](grh_exists_schrodinger_comb_eq.md) and the definition of the [Schrödinger combination map](../definitions/grh_schrodinger_comb.md), $`\Psi`$ is a finite complex linear combination of functions $`\sigma_S(z)\mathbf 1_{\Lambda_S}`$ and $`\Psi'`$ is a finite complex linear combination of functions $`\sigma_T(y)\mathbf 1_{\Lambda_T}`$. For fixed $`f`$, both sides of the desired identity are bilinear in the two functions. Pointwise multiplication is bilinear, the naming map is complex-linear in its function input, and its values are complex-linear operators. Expanding both finite sums therefore reduces the proof to a pair of generators $`\sigma_S(z)\mathbf 1_{\Lambda_S}`$ and $`\sigma_T(y)\mathbf 1_{\Lambda_T}`$.

Put $`a=e_{S\cup\overline S}z`$ and $`b=e_{T\cup\overline T}y`$. In $`\sigma_S(z)\mathbf 1_{\Lambda_S}`$, the indicator tests $`x+z`$ only at $`S`$, where $`z=a`$. The character argument also stays the same on replacing $`z`$ by $`a`$, since conjugation fixes $`e_{S\cup\overline S}`$ and $`e_Se_{S\cup\overline S}=e_S`$. Thus $`\sigma_S(z)\mathbf 1_{\Lambda_S}=\sigma_S(a)\mathbf 1_{\Lambda_S}`$. The same reasoning gives $`\sigma_T(y)\mathbf 1_{\Lambda_T}=\sigma_T(b)\mathbf 1_{\Lambda_T}`$.

For a character argument write $`q_R(v;x)=\tfrac12\sum_{i\in I}\overline{v_i}\,e_R(2x_i+v_i)`$. Since $`\overline a`$ is supported on $`S\cup\overline S`$ and $`U\cap(S\cup\overline S)=S`$, we have $`q_U(a;x)=q_S(a;x)`$. Likewise $`U\cap(T\cup\overline T)=T`$ and $`a`$ vanishes at $`T`$, so $`q_U(b;x+a)=q_T(b;x)`$. The vector $`x+a+b`$ is integral at all places of $`U`$ exactly when $`x+a`$ is integral at all places of $`S`$ and $`x+b`$ is integral at all places of $`T`$. This follows coordinate by coordinate because $`b`$ vanishes at $`S`$ and $`a`$ vanishes at $`T`$. Consequently, for every $`x\in X`$,

```math
\begin{aligned}
(\sigma_U(a)\sigma_U(b)\mathbf 1_{\Lambda_U})(x)
&=\psi_0(q_U(a;x))\psi_0(q_U(b;x+a))\mathbf 1_{\Lambda_U}(x+a+b)\\
&=\psi_0(q_S(a;x))\mathbf 1_{\Lambda_S}(x+a)\,\psi_0(q_T(b;x))\mathbf 1_{\Lambda_T}(x+b)\\
&=(\sigma_S(z)\mathbf 1_{\Lambda_S})(x)(\sigma_T(y)\mathbf 1_{\Lambda_T})(x).
\end{aligned}
```

Let $`P^R_V`$ be the [finite-place averaging operator](../definitions/grh_proj_on.md), write $`\varrho_V`$ for the Heisenberg operators of $`V`$, and let $`\lambda_f`$ be the [finite-place vector embedding](../definitions/grh_fin_vec_2.md), which gives a vector zero archimedean part and multiplies its finite part by the Weil idele $`\alpha`$. We verify that $`F=\sigma_U(b)\mathbf 1_{\Lambda_U}`$ is Schwartz–Bruhat above $`U`$. By parts 2 and 3 of [completeness of the vacuum model and Schwartz–Bruhat functions at finite places](grh_weil_model_complete_schwartz_bruhat.md), the box indicator $`\mathbf 1_{\Lambda_U}`$ is Schwartz–Bruhat above $`U`$, and hence so is its translate $`x\mapsto\mathbf 1_{\Lambda_U}(x+b)`$. Since $`e_U^2=e_U`$, we have $`q_U(b;e_Ux)=q_U(b;x)`$, and the translate satisfies $`\mathbf 1_{\Lambda_U}(e_Ux+b)=\mathbf 1_{\Lambda_U}(x+b)`$, so $`F(e_Ux)=F(x)`$ for all $`x\in X`$. Write $`\widehat{\mathcal O}_E\subseteq\mathbb A_{E,f}`$ for the open subring of everywhere-integral finite adeles. Applying [self-duality of the integral finite adeles under the Weil character](grh_forall_psi0_mul_eq_one_iff.md) to $`z=1\in\widehat{\mathcal O}_E`$ gives $`\psi_0(u)=1`$ for every $`u\in\widehat{\mathcal O}_E`$. Because $`\psi_0`$ is an additive character, it is constant on every coset of the open additive subgroup $`\widehat{\mathcal O}_E`$, hence locally constant on $`\mathbb A_{E,f}`$. As $`x\mapsto q_U(b;x)`$ is continuous on $`X`$, the phase $`x\mapsto\psi_0(q_U(b;x))`$ is locally constant, and therefore $`F(x)=\psi_0(q_U(b;x))\mathbf 1_{\Lambda_U}(x+b)`$ is locally constant as a product of two locally constant functions. Finally, since $`x\mapsto\mathbf 1_{\Lambda_U}(x+b)`$ is Schwartz–Bruhat above $`U`$, there is a compact set $`C\subseteq X`$ containing $`e_Ux`$ whenever $`\mathbf 1_{\Lambda_U}(x+b)\ne 0`$; whenever $`F(x)\ne 0`$ we have $`\mathbf 1_{\Lambda_U}(x+b)\ne 0`$, so $`e_Ux\in C`$. Thus $`\sigma_U(b)\mathbf 1_{\Lambda_U}`$ is Schwartz–Bruhat above $`U`$. Since $`e_{U\cup\overline U}a=a`$ and $`e_{U\cup\overline U}b=b`$, applying the [Heisenberg equivariance of the name map](grh_u3f1_name.md) and then [the operator associated to a Schrödinger translate of the box indicator](grh_name_schrodinger_act_box_indicator.md) gives

```math
\mathcal N_U(\sigma_U(a)\sigma_U(b)\mathbf 1_{\Lambda_U})f=\varrho_V(\lambda_f(a))\varrho_V(\lambda_f(b))P^U_V f.
```

Applying [the same formula](grh_name_schrodinger_act_box_indicator.md) separately above $`S`$ and $`T`$ gives

```math
\mathcal N_S(\sigma_S(z)\mathbf 1_{\Lambda_S})\bigl(\mathcal N_T(\sigma_T(y)\mathbf 1_{\Lambda_T})f\bigr)
=\varrho_V(\lambda_f(a))P^S_V\varrho_V(\lambda_f(b))P^T_V f.
```

The finite components of $`\lambda_f(b)`$ vanish on $`S\cup\overline S`$ because $`b`$ is supported on $`T\cup\overline T`$ and multiplication by $`\alpha`$ preserves vanishing at each place. Hence the [commutation of the finite-place projection with Heisenberg operators vanishing at the selected places](grh_proj_on_u3f1.md) gives $`P^S_V\varrho_V(\lambda_f(b))=\varrho_V(\lambda_f(b))P^S_V`$. By the [projection on a union of finite places](grh_proj_on_union.md), $`P^S_VP^T_V=P^U_V`$. The two operator expressions therefore agree on $`f`$, proving the generator identity. Bilinearity extends it to the original functions.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameWeilAction.lean#L164-L173)

```lean
/-- Let S, T be disjoint, with S ∪ T disjoint from its conjugate, and let Ψ, Ψ' be
Schwartz–Bruhat on S, T respectively. Then naming ΨΨ' at S ∪ T is naming Ψ' at T followed by
Ψ at S: (ΨΨ')⊗f = Ψ⊗(Ψ'⊗f). -/
lemma Space.name_union {Ψ' T} (h : (S ∪ T).IsConjDisjoint) (d : Disjoint S T) [b :
  IsSchwartzBruhat T Ψ'] f : V.name (S ∪ T) (Ψ * Ψ') f = V.name S Ψ (V.name T Ψ' f) := by
  rw [← (exists_schrodingerComb_eq _ hΨ).choose_spec, ← (exists_schrodingerComb_eq _ b).choose_spec]
  simp [sum_mul, mul_sum]; congr! 4 with y - z -
  rw [(funext _ : _ * _ = schrodingerAct _ (idem S.conjClosure • z)
    (schrodingerAct (S ∪ T) (idem T.conjClosure • y) (boxIndicator _ (S ∪ T)))),
    ← ϱ_name] <;> repeat rw [name_schrodingerAct_boxIndicator]
  rw [projOn_union, projOn_ϱ]
  all_goals simp_all [schrodingerAct, ← ite_and, Set.disjoint_left] <;> congr! 3 <;>
    simp [funext_iff, DFunLike.ext_iff, mem_integralBox, idem_mul_mem_Ô, finVec] <;> grind
```
