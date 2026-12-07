---
type: lemma
title: "Rational left invariance of the triple Weil theta function in the first two variables"
status: draft
source:
  kind: note
depends_on: [grh_sum_mem_gamma, grh_mem_gamma_iff_rat_coord_matrix]
uses_definitions: [grh_space_hom, grh_flip_sum, grh_triple_weil, grh_space_gamma, grh_pair_weil, grh_pair_theta_ker, grh_weil_data, grh_space_2, grh_std_form_2, grh_flip_space, grh_norm_neg_one, grh_aut_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "theta_tripleWeil_rat_mul"
  module: "Lib.Weil.DualPair.TwoEdgesOnePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoEdgesOnePair.lean"
  lines: "155-158"
  statement_hash: "c104aa4e1bb3"
  proof_hash: "46b92288a1d4"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a fixed [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`\iota,\iota',\iota''`$ be finite index sets with sign functions $`s,s',s''`$ taking values in $`\mathbb Z^\times=\{1,-1\}`$. Let $`V,V',V''`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) of the corresponding signs. For a space $`S=(J_S,x_S)`$ of signs $`r`$, its frame satisfies $`x_S^*J_Sx_S=J_{r,\mathbb A}`$ after embedding $`J_S`$ diagonally into the adele ring. The [standard form](../definitions/grh_std_form_2.md) $`J_{r,\mathbb A}`$ is $`\mathrm{diag}(r)`$ at each infinite place and the identity at the finite adeles. Write $`G(r)=G(E,r)`$ for the unitary group of this standard adelic form and $`\Gamma_S=x_S^{-1}U(J_S)(E)x_S\subseteq G(r)`$ for the [rational subgroup in frame coordinates](../definitions/grh_space_gamma.md).

Set $`W=V^-\oplus V''`$, the [flipped orthogonal sum](../definitions/grh_flip_sum.md), and $`H=\mathrm{Hom}(V',W)`$, the [Hom space](../definitions/grh_space_hom.md). In the [opposite space](../definitions/grh_flip_space.md) $`V^-`$ the Gram matrix and signs are negated, and the frame is multiplied by the scalar idele with archimedean part $`1`$ and finite part $`\bar\varepsilon\bar\alpha/\alpha`$, where $`\varepsilon`$ is the [fixed finite unit](../definitions/grh_norm_neg_one.md) with $`\bar\varepsilon\varepsilon=-1`$ and $`\alpha`$ is the finite idele in the Weil datum. Write $`\theta_H\colon\mathcal S(H)\to\mathbb C`$ for the theta functional on the adelic Weil model of $`H`$, and $`\omega_H`$ for the Weil representation of the standard adelic unitary group attached to $`H`$.

Let $`a,b\in\widehat{[U(1)]}`$ be [continuous circle-valued characters](../definitions/grh_aut_char.md) of the norm-one adeles of $`E`$ that are trivial on diagonal rational points. Let $`\upsilon_{U(1)}`$ be the restriction of the Weil splitting character to the norm-one ideles. For a finite index set $`I`$ and a character $`\chi`$, put $`\chi_I=\chi\,\upsilon_{U(1)}^{\lfloor |I|/2\rfloor}`$. For $`g\in G(s)`$, $`g'\in G(s')`$, and $`k\in G(s'')`$, put $`D(g,k)=\mathrm{diag}(g^-,k)`$, the block diagonal matrix, where $`g^-`$ is the same matrix element viewed in $`G(-s)`$. Define

```math
C(g,g',k)=a_\iota(\det g')\,a_{\iota'}(\det g)^{-1}\,b_{\iota'}(\det k)\,b_{\iota''}(\det g')^{-1}\,\upsilon_{U(1)}(\det g)^{|\iota'|}\,\upsilon_{U(1)}(\det g')^{-|\iota|}.
```

For each $`f\in\mathcal S(H)`$, define the complex-valued function

```math
F(g,g',k)=\theta_H\left(C(g,g',k)\,\omega_H\bigl(\rho_{\mathrm{Hom}}(g',D(g,k))\bigr)f\right),
```

where the pair action $`\rho_{\mathrm{Hom}}(p,q)`$ acts on adelic matrices by $`X\mapsto qXp^{-1}`$. For every $`\gamma\in\Gamma_V`$, every $`\delta\in\Gamma_{V'}`$, and all $`g\in G(s)`$, $`g'\in G(s')`$, and $`k\in G(s'')`$, one has

```math
F(\gamma g,\delta g',k)=F(g,g',k).
```

## Proof

Fix $`f`$, then $`\gamma\in\Gamma_V`$ and $`\delta\in\Gamma_{V'}`$, and then $`g,g',k`$ in their stated groups. By the [entrywise criterion for membership in the rational unitary subgroup](grh_mem_gamma_iff_rat_coord_matrix.md), membership in the rational subgroup is equivalent to every entry of the matrix in rational coordinates lying in the diagonal image of $`E`$. The rational-coordinate matrix of $`\gamma^-`$ for $`V^-`$ equals that of $`\gamma`$ for $`V`$. Hence $`\gamma^-\in\Gamma_{V^-}`$. Since the identity belongs to $`\Gamma_{V''}`$, [membership in the rational subgroup of a block-diagonal sum](grh_sum_mem_gamma.md) gives $`D(\gamma,1)\in\Gamma_W`$. Both $`g\mapsto g^-`$ and the block diagonal sum preserve multiplication, so

```math
D(\gamma g,k)=D(\gamma,1)D(g,k).
```

For any $`S`$ here and any $`\eta\in\Gamma_S`$, the definition of $`\Gamma_S`$ expresses $`\eta`$ as $`x_S^{-1}\widetilde\eta x_S`$ for some $`\widetilde\eta\in U(J_S)(E)`$. Every $`\chi\in\widehat{[U(1)]}`$ then satisfies $`\chi(\det\eta)=1`$. Apply this to $`\gamma`$ and $`\delta`$ with the characters $`a,b,\upsilon_{U(1)}`$. The determinant and each character are multiplicative, and powers and inverses preserve the resulting products of circle values. Thus $`C`$ is multiplicative in the triple, and every factor of $`C(\gamma,\delta,1)`$ is $`1`$. Consequently

```math
C(\gamma g,\delta g',k)=C(g,g',k).
```

Apply the rational invariance property of the [theta kernel](../definitions/grh_pair_theta_ker.md) $`\mathcal K^{V',W}_{1,1}`$ for the pair $`(V',W)`$ with both characters trivial. Its functional is $`\theta_H`$, and its representation at $`(p,q)`$ is $`\omega_H(\rho_{\mathrm{Hom}}(p,q))`$, because the character factor of the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) $`\omega_{1,1}`$ is $`1`$. Use rational multipliers $`\delta`$ and $`D(\gamma,1)`$, group arguments $`g'`$ and $`D(g,k)`$, and vector $`f`$. This gives

```math
\theta_H\left(\omega_H\bigl(\rho_{\mathrm{Hom}}(\delta g',D(\gamma,1)D(g,k))\bigr)f\right)
=
\theta_H\left(\omega_H\bigl(\rho_{\mathrm{Hom}}(g',D(g,k))\bigr)f\right).
```

Substitute $`D(\gamma g,k)`$ on the left and multiply by the common scalar $`C(\gamma g,\delta g',k)=C(g,g',k)`$. By complex linearity of $`\theta_H`$ and the formula for the [triple Weil operator](../definitions/grh_triple_weil.md) $`\omega^{(3)}_{a,b}`$, the two sides are exactly $`F(\gamma g,\delta g',k)`$ and $`F(g,g',k)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoEdgesOnePair.lean#L155-L158)

```lean
lemma theta_tripleWeil_rat_mul f : let F x := (V'.hom (flipSum V V'')).θ (tripleWeil a b x f); ∀ γ ∈
    V.Γ, ∀ δ ∈ V'.Γ, ∀ g g' k, F (γ * g, δ * g', k) = F (g, g', k) := fun γ h@⟨_, e⟩ δ k@⟨_, d⟩ g g'
  l ↦ by simpa [pairWeil, ← e, ← d, ← G.sum.map_mul] using (pairThetaKer _ _ 1 1).4 (γ' := .sum
  (γ.neg, 1)) k (by simpa [↓sum_mem_Γ, mem_Gamma_iff_ratCoordMatrix] using h) g' (.sum (g.neg, l)) f
```
