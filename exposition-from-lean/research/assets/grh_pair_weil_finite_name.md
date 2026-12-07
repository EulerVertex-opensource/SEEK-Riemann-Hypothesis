---
type: lemma
title: "Finite Weil action on operators named by split-level matrix functions"
status: draft
source:
  kind: note
depends_on: [grh_pair_weil_name_on, grh_disjoint_star, grh_embed_gl_mem_supported_on, grh_name_mem_finite_part, grh_local_char_det, grh_is_split_level_lift_fn_eq_residue_datum, grh_is_schwartz_bruhat_residue_datum]
uses_definitions: [grh_pair_weil_finite, grh_is_split_level_name, grh_is_split_level_lift_fn, grh_det_char_at, grh_space_char, grh_weil_data, grh_is_split_level, grh_space_finite_part, grh_name, grh_det_on_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.pairWeilFinite_name"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "430-436"
  statement_hash: "4e2937dfa885"
  proof_hash: "4faf822a8da9"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n'`$ be finite index sets, with $`d=|n|`$ and $`d'=|n'|`$. Let $`P`$ be a finite set of finite places of $`E`$, and let $`N\in\mathbb N`$ be prime. Assume that $`(P,N)`$ is a [split level](../definitions/grh_is_split_level.md), with split-level data $`\Lambda`$. Thus $`P\cap\overline P=\varnothing`$, every $`w\in P`$ has residue-field cardinality $`N`$, the image of $`N`$ in $`E_w`$ has multiplicative valuation $`\exp(-1)`$, and for every finite place $`w`$, the prime ideal of $`w`$ contains $`N`$ if and only if $`w\in P`$ or $`\bar w\in P`$.

Write $`R=\prod_{w\in P}E_w`$ and $`R_N=\prod_{w\in P}\mathbb Z/N\mathbb Z`$. Let $`I_n`$ and $`I_{n'}`$ be the standard definite Hermitian spaces with identity Gram matrices and identity adelic frames. Write $`H=\mathrm{Hom}(I_n,I_{n'})`$ and let $`\mathcal W_f(H)`$ be its [finite part](../definitions/grh_space_finite_part.md), the complex span of the finite Heisenberg translates of the vacuum in $`\mathcal S(H)`$. For a function $`F\colon\mathrm{Mat}_{n'\times n}(R)\to\mathbb C`$, let $`\mathcal N_P(F)`$ be the [split-level naming map](../definitions/grh_is_split_level_name.md) applied to $`F`$. It is the restriction to $`\mathcal W_f(H)`$ of the [naming operator](../definitions/grh_name.md) $`\mathcal N_{H,P}`$ for $`H`$ and $`P`$ applied to the pullback of $`F`$ by entrywise evaluation at $`P`$. For $`f\colon\mathrm{Mat}_{n'\times n}(R_N)\to\mathbb C`$, let $`\mathrm{infl}_\Lambda f`$ be its [lift](../definitions/grh_is_split_level_lift_fn.md), given by $`f(X\bmod N)`$ on entrywise integral matrices $`X`$ and by zero elsewhere. The reduction uses the residue-field identification with $`\mathbb Z/N\mathbb Z`$ at each $`w\in P`$. Write $`\iota_P`$ for the split-level homomorphism in either rank, the embedding into the finite adelic unitary group with the prescribed components at $`P`$ and identity components outside $`P\cup\overline P`$.

For a Hecke character $`\chi`$, an integer $`r\ge 0`$, and an invertible square matrix $`x`$ over $`R`$, the [norm-twisted determinant character](../definitions/grh_det_char_at.md) is

```math
(\chi\lvert\cdot\rvert^{-r/2})_P(\det x)=\prod_{w\in P}\chi_w(\det x_w)\,|\det x_w|_w^{-r/2}\in\mathbb C^\times,
```

where $`\chi_w`$ evaluates $`\chi`$ on the idele with the given component at $`w`$ and $`1`$ elsewhere. For an automorphic character $`c`$ of $`U(1)`$, let $`\chi_{c,r}(z)=c(z/\bar z)\upsilon(z)^{-r}`$ on ideles be its [twisted base change](../definitions/grh_space_char.md), where $`\upsilon`$ is the splitting character of the Weil datum. Let $`\omega^f_{a,b}`$ be the [finite adelic Weil representation](../definitions/grh_pair_weil_finite.md) of the pair $`I_n,I_{n'}`$ with characters $`a,b`$.

For every $`g\in\mathrm{GL}_n(R)`$, every $`f\colon\mathrm{Mat}_{n'\times n}(R_N)\to\mathbb C`$, every pair of continuous circle-valued characters $`a,b`$ of $`U(1)(\mathbb A)`$ trivial on $`U(1)(E)`$, every $`k\in\mathrm{GL}_{n'}(R)`$, and every $`v\in\mathcal W_f(H)`$, one has

```math
\omega^f_{a,b}\bigl(\iota_P(g),\iota_P(k)\bigr)\bigl(\mathcal N_P(\mathrm{infl}_\Lambda f)v\bigr)
=(\chi_{b,d'}\lvert\cdot\rvert^{-d'/2})_P(\det g)^{-1}\,(\chi_{a,d}\lvert\cdot\rvert^{-d/2})_P(\det k)\,\mathcal N_P\bigl(X\mapsto (\mathrm{infl}_\Lambda f)(k^{-1}Xg)\bigr)v.
```

## Proof

Put $`G=\iota_P(g)`$ and $`K=\iota_P(k)`$. Write $`Y\mapsto Y_P`$ for entrywise evaluation from finite adelic $`n'\times n`$ matrices to matrices over $`R`$, and identify those adelic matrices with vectors indexed by $`n'\times n`$. Set $`\Psi(Y)=(\mathrm{infl}_\Lambda f)(Y_P)`$. By the [split-level lift identity](grh_is_split_level_lift_fn_eq_residue_datum.md) for $`(P,N)`$, $`\Psi`$ is the residue datum whose test function sends a family of residue matrices $`(T_w)_{w\in P}`$ to $`f`$ of the matrix obtained by identifying each residue field with $`\mathbb Z/N\mathbb Z`$ entrywise. The family of places is the inclusion of the finite set $`P`$, so its range is $`P`$. By the [disjointness of a split level from its conjugate](grh_disjoint_star.md), $`\bar w\ne w'`$ for all $`w,w'\in P`$. The [Schwartz–Bruhat theorem for residue data](grh_is_schwartz_bruhat_residue_datum.md) therefore gives that $`\Psi`$ is Schwartz–Bruhat above $`P`$. By the [support of the split-level homomorphism](grh_embed_gl_mem_supported_on.md), $`G,K`$ are supported on $`P\cup\overline P`$. These are the hypotheses of the [action of the twisted Weil representation on a Schwartz–Bruhat name](grh_pair_weil_name_on.md) for the two standard spaces, the name of $`\Psi`$, and the underlying vector of $`v`$ in $`\mathcal S(H)`$.

By the definition of $`\omega^f_{a,b}`$, the finite action agrees in $`\mathcal S(H)`$ with the full pair action with identity archimedean components. The defining restriction in the split-level naming map likewise identifies the underlying vector of $`\mathcal N_P(\mathrm{infl}_\Lambda f)v`$ with $`\mathcal N_{H,P}(\Psi)v`$. Applying the action on a Schwartz–Bruhat name gives the ambient name of $`Y\mapsto\Psi(K^{-1}YG)`$ applied to $`v`$, multiplied by

```math
\frac{A_K}{B_G}\frac{r_G^{d'}}{r_K^d},\qquad
A_K=\chi_{a,d}(\det\nolimits_P K),\quad B_G=\chi_{b,d'}(\det\nolimits_P G),
```

where $`r_G=\sqrt{\lvert\det_P G\rvert_{\mathbb A}}`$ and $`r_K=\sqrt{\lvert\det_P K\rvert_{\mathbb A}}`$, with $`\lvert\cdot\rvert_{\mathbb A}`$ the idele norm. Here the [determinant idele](../definitions/grh_det_on_2.md) $`\det_P`$ takes the determinant components at $`P`$ and sets every other component of the idele to $`1`$.

Entrywise evaluation is induced by a ring homomorphism, so it preserves matrix products and sends the matrix underlying $`K^{-1}`$ to the inverse of the matrix underlying the evaluation of $`K`$. By the recovery of the original matrix by restriction to the split places, the evaluations of $`G,K`$ are $`g,k`$. Thus for every finite adelic matrix $`Y`$,

```math
\Psi(K^{-1}YG)=(\mathrm{infl}_\Lambda f)\bigl(k^{-1}Y_Pg\bigr).
```

The transformed function is therefore the pullback of $`X\mapsto(\mathrm{infl}_\Lambda f)(k^{-1}Xg)`$. Its ambient name applied to $`v`$ is the underlying vector of $`\mathcal N_P(X\mapsto(\mathrm{infl}_\Lambda f)(k^{-1}Xg))v`$. The restriction in the split-level naming map is valid for this function because [the naming operator preserves the finite part](grh_name_mem_finite_part.md), for any naming function and any vector of the finite part.

For the scalar, apply the [evaluation of the local character on a finite adelic determinant](grh_local_char_det.md) to $`G`$ with character $`\chi_{b,d'}`$ and exponent $`-d'`$, and to $`K`$ with character $`\chi_{a,d}`$ and exponent $`-d`$. Their local evaluations are $`g`$ and $`k`$, and by the definition of the norm-twisted determinant character the resulting identities in $`\mathbb C^\times`$ are

```math
(\chi_{b,d'}\lvert\cdot\rvert^{-d'/2})_P(\det g)=B_G r_G^{-d'},\qquad (\chi_{a,d}\lvert\cdot\rvert^{-d/2})_P(\det k)=A_K r_K^{-d}.
```

The Hecke character values are nonzero, and the idele norm is nonnegative and nonzero, which makes both square roots positive. Taking the reciprocal of the first identity and multiplying by the second gives exactly $`(A_K/B_G)(r_G^{d'}/r_K^d)`$. The equality in $`\mathcal S(H)`$ now gives the asserted equality in $`\mathcal W_f(H)`$, since inclusion of this subspace is injective.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L430-L436)

```lean
/-- Let g, k be supported on P ∪ P̄ and f a function of residue matrices mod N. For every finite
datum v, ω_{a,b}(g,k) sends the operator named by f applied to v to that named by S ↦
f(k⁻¹Sg) applied to v, times explicit characters `IsSplitLevel.detCharAt` of g⁻¹ and k. -/
lemma pairWeilFinite_name k v : pairWeilFinite _ _ a b (embedGL g,
  h.embedGL k) (name (liftFn f) v) = ((detCharAt (b.spaceChar (card n')) (card n')
  g)⁻¹ * detCharAt (a.spaceChar (card n)) (card n) k) • h.name (liftFn f <| k⁻¹.1 * · * g.1) v := by
  nth_rw 2 3 [← atPlaces_embedGL g, ← atPlaces_embedGL k]
  ext1; simp [name, pairWeil_name_on, h.disjoint_star,
    embedGL_mem_supportedOn, -coe_units_inv, -atPlaces_embedGL]
  congr; simp [-atPlaces_embedGL, field]
```
