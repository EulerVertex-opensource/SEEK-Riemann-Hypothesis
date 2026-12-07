---
type: lemma
title: "Injectivity of the auxiliary lift"
status: draft
source:
  kind: note
depends_on: [grh_aux_lift_injective_and_has_sum_inner, grh_card_row_index, grh_exists_theta_to_principal_forms]
uses_definitions: [grh_aux_lift, grh_parameters_2, grh_data_2, grh_data_tame_char, grh_lift_index, grh_principal_forms, grh_space_w, grh_form_v, grh_aux_pair, grh_data_k]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.auxLift_injective"
  module: "New.Exchange.CharacterLiftNorm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CharacterLiftNorm.lean"
  lines: "147-148"
  statement_hash: "b3d133417f5e"
  proof_hash: "2f8a4e7778fc"
---

## Statement

Let $`P`$ be a parameter object and let $`D`$ be an admissible datum over $`P`$. For every $`\vartheta\in \mathrm{Tame}(D)`$ and every $`j\in J_{\mathrm{lift}}`$, the complex-linear auxiliary lift

```math
\theta_D^{*}(\vartheta,j):\mathcal F_D(W^{(D)}(j))\longrightarrow \mathcal F_V(O_D(\vartheta,j))
```

is injective, where $`\mathcal F_V(O_D(\vartheta,j))`$ denotes the space of algebraic forms on the definite target at the auxiliary level attached to $`O_D(\vartheta,j)`$. Explicitly, for all $`x,y\in \mathcal F_D(W^{(D)}(j))`$,

```math
\theta_D^{*}(\vartheta,j)(x)=\theta_D^{*}(\vartheta,j)(y)\quad\Longrightarrow\quad x=y.
```

## Proof

Fix $`P`$, $`D`$, $`\vartheta\in\mathrm{Tame}(D)`$, and $`j\in J_{\mathrm{lift}}`$ as in the statement. By [Definition A.373](../definitions/grh_data_2.md), $`D`$ is an admissible datum over a parameter record $`P=(N_0,d)`$ with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. These are the conditions of [Definition A.363](../definitions/grh_parameters_2.md) and of the Admissible parameters $`(N_0,d)`$: a modulus divisible by 18480 and a prime $`d`$ with $`d\equiv N_0/2-1 \pmod{N_0}`$ [↗](../definitions/grh_parameters_2.md) used in the Rallis theorem. Thus $`P`$ and $`D`$ have the parameter and datum types required by that theorem. The number of theta lifts is $`m=m_D`$ by [Definition A.353](../definitions/grh_data_k.md). By [Definition A.309](../definitions/grh_lift_index.md), $`j\in J_{\mathrm{lift}}`$ gives $`j\in\mathbb N`$ and $`1\le j\le m`$.

Put $`E=E_D`$, $`r=r_D`$, $`t=5r`$, and $`n=r+t`$. By [Lemma A.312](grh_card_row_index.md) and [Definition A.430](../definitions/grh_space_w.md), $`W^{(D)}(j)=I_{\varepsilon_j}`$ on the $`r`$-element row index set $`I_{Y_0}`$. This is the space $`W_j`$ in the Rallis theorem. By [Definition A.432](../definitions/grh_principal_forms.md), $`\mathcal F_D(W^{(D)}(j))=\mathcal P_j`$. Its elements are forms of type $`e_{l_W,\varepsilon_j}`$ fixed under right translation by the principal congruence subgroup at the chosen places above $`g_0`$ and $`g_1`$.

Definition 6.3 of the paper and the companion definition [Weight-zero automorphic characters with prescribed tame support](../definitions/grh_data_tame_char.md) used in the Rallis theorem give the same $`\mathrm{Tame}(D)`$. An element $`\eta`$ consists of a continuous circle-valued character $`\mu`$ of $`U(1)(\mathbb A_E)`$ trivial on rational points, a finite set $`Q`$ of finite places disjoint from its conjugate, and residue characters $`\psi_w`$ extended by zero at zero and trivial off $`Q`$. The product $`\prod_{w\in Q}q_w`$ of residue-field cardinalities is coprime to $`g_0g_1N`$, where $`N`$ is the chosen level prime. The character $`\mu`$ has weight zero with tame part $`\psi`$, so for every $`u\in U(1)(\mathbb A_E)`$ whose finite part $`u_f`$ is integral at every finite place,

```math
\mu(u)=\prod_{w\text{ finite}}^{\mathrm{fin}}\psi_w\bigl(\mathrm{red}_w(u_f)\bigr).
```

Here $`\mathrm{red}_w`$ denotes residue reduction at $`w`$. The product has finite support and the archimedean factor is $`1`$. In particular, $`\vartheta`$ is among the bundled tame characters quantified over by the theorem.

For each such $`\eta`$, the pair $`O_D(\eta,j)`$ of [Definition A.443](../definitions/grh_aux_pair.md) is the pair $`O_{\eta,j}`$ in the Rallis theorem. Its source is $`W_j`$, and its target has index set $`I_{Y_0}\sqcup\{0,\ldots,t-1\}`$ of size $`n`$. By [Definition A.411](../definitions/grh_form_v.md), the theorem's target $`\mathcal F_V`$ is $`\mathcal F_V(O_D(\eta,j))`$, the space of algebraic forms on the standard definite space of rank $`n`$ with weight $`(\kappa_{O_{\eta,j}},e_{O_{\eta,j}})`$ and right action of $`K_{O_{\eta,j}}`$ through the pullback of $`\bar\chi_{O_{\eta,j}}`$ by reduction.

By [Definition A.561](../definitions/grh_aux_lift.md), let $`L_{\eta,j}`$ be the forward map selected by [Lemma A.508](grh_exists_theta_to_principal_forms.md) from $`\mathcal F_V(O_D(\eta,j))`$ to $`\mathcal P_j`$. The auxiliary lift $`\theta_D^*(\eta,j)`$ is its adjoint $`L_{\eta,j}^*`$ for the restricted Petersson product on $`\mathcal P_j`$ and the level-form pairing at the identity automorphism of $`\mathbb C`$ on $`\mathcal F_V(O_D(\eta,j))`$. The companion definition [Adjoint auxiliary theta lift](../definitions/grh_aux_lift.md) identifies this adjoint with `Data.auxLift`, the map in the injectivity clause of the Rallis theorem. Thus $`\theta_D^*(\eta,j)=L_{\eta,j}^*=\theta_{\eta,j}^*`$.

Apply [Injectivity and a uniform Rallis inner product formula for the auxiliary theta lifts](grh_aux_lift_injective_and_has_sum_inner.md) to $`P,D,j`$. It gives $`A\in\mathbb C`$ with $`A\ne0`$ and, for every bundled tame character $`\eta`$ of $`D`$, injectivity of $`\theta_{\eta,j}^*`$ together with the inner-product summation identity. Specialize to $`\eta=\vartheta`$ and take the injectivity conjunct. For all $`x,y\in\mathcal F_D(W^{(D)}(j))`$ this gives

```math
\theta_D^*(\vartheta,j)(x)=\theta_D^*(\vartheta,j)(y)\quad\Longrightarrow\quad x=y.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CharacterLiftNorm.lean#L147-L148)

```lean
lemma Data.auxLift_injective : Injective (D.auxLift ϑ j) :=
  (D.auxLift_injective_and_hasSum_inner.choose_spec.2 ϑ).1
```
