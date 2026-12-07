---
type: lemma
title: "The negation transport intertwines the pair Weil actions of S and its negation"
status: draft
source:
  kind: note
depends_on: [grh_std_omega_map, grh_weil_multiplier_neg, grh_norm_neg_one_inv, grh_star_norm_neg_one_mul_self]
uses_definitions: [grh_weil_data, grh_space_2, grh_space_hom, grh_space_neg, grh_norm_neg_one_idele, grh_std_map, grh_aut_char, grh_upsilon_u1, grh_pair_weil, grh_g_neg, grh_std, grh_weil_multiplier, grh_space_omega, grh_norm_neg_one]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "pairWeil_negSource"
  module: "Lib.Weil.DualPair.PairSumNegation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSumNegation.lean"
  lines: "210-213"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n'`$ be finite index sets with sign functions $`s\colon n\to\mathbb Z^\times`$ and $`s'\colon n'\to\mathbb Z^\times`$, and let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n',s')`$. Let $`S^-`$ be the [negation](../definitions/grh_space_neg.md) of $`S`$: the space for $`(E,n,-s)`$ with Gram matrix $`-J_S`$ and frame $`\varepsilon_{\mathbb A}x_S`$, where $`\varepsilon_{\mathbb A}`$ is the [chosen idele with finite part of norm](../definitions/grh_norm_neg_one_idele.md) $`-1`$ (infinite components $`1`$, finite component an everywhere integral unit $`\varepsilon`$ with $`\bar\varepsilon\varepsilon=-1`$). Form the [Hom spaces](../definitions/grh_space_hom.md) $`\mathrm{Hom}(S,T)`$ and $`\mathrm{Hom}(S^-,T)`$, both indexed by $`n'\times n`$, with their adelic Weil models $`\mathcal S(\mathrm{Hom}(S,T))`$ and $`\mathcal S(\mathrm{Hom}(S^-,T))`$ (integrable functions on $`\mathbb A_E^{n'\times n}`$ in the reproducing vacuum model, with the $`L^1`$ norm).

Let $`N\colon\mathcal S(\mathrm{Hom}(S,T))\to\mathcal S(\mathrm{Hom}(S^-,T))`$ be the negation transport: the [semilinear transport](../definitions/grh_std_map.md) for complex conjugation along the adelic coordinate change given by multiplication of every coordinate by $`\varepsilon_{\mathbb A}^{-1}`$ (identity on the archimedean coordinates, multiplication by $`\varepsilon^{-1}`$ on the finite coordinates). Concretely,

```math
(N\varphi)(X)=\overline{\varphi\bigl(\varepsilon_{\mathbb A}^{-1}X\bigr)}\qquad\bigl(\varphi\in\mathcal S(\mathrm{Hom}(S,T)),\ X\in\mathbb A_E^{n'\times n}\bigr).
```

Let $`a,b`$ be [automorphic characters](../definitions/grh_aut_char.md) of the norm-one adeles of $`E`$, let $`\upsilon_1`$ be the [restriction of the splitting character to the norm-one ideles](../definitions/grh_upsilon_u1.md), and write $`\omega^{S,T}_{c,d}`$ for the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) of the pair $`(S,T)`$ with characters $`c`$ (on $`\det h`$) and $`d`$ (on $`\det g`$). For $`g\in G(E,s)`$ write $`g^-\in G(E,-s)`$ for the [same element regarded in the group of the reversed signs](../definitions/grh_g_neg.md). Then for every $`g\in G(E,s)`$, $`h\in G(E,s')`$ and $`f\in\mathcal S(\mathrm{Hom}(S,T))`$,

```math
\omega^{S^-,T}_{a^{-1}\upsilon_1^{|n|},\,b^{-1}\upsilon_1^{|n'|}}\bigl(g^-,h\bigr)(Nf)=N\bigl(\omega^{S,T}_{a,b}(g,h)f\bigr).
```

## Proof

Put $`I=n'\times n`$, $`r=|n|`$, $`r'=|n'|`$, $`H=\mathrm{Hom}(S,T)`$ and $`H^-=\mathrm{Hom}(S^-,T)`$. Write $`s_1=s'\otimes s`$ for the sign function on $`H`$ and $`s_0=s'\otimes(-s)=-s_1`$ for the sign function on $`H^-`$, and write $`\sigma(z)=\bar z`$ for complex conjugation, which is an isometric involutive ring endomorphism of $`\mathbb C`$. We first verify that the data below define an [adelic coordinate change](../definitions/grh_std.md) $`D=(\phi,\phi_\infty,\phi_f)\in\mathrm{Std}_\sigma(s_1,s_0)`$ from $`s_0`$ to $`s_1`$, so that its [semilinear transport](../definitions/grh_std_map.md) is the map $`Nf=\overline{f\circ\phi}`$ of the statement.

Let $`V_E^\infty`$ be the set of infinite places of $`E`$, and let $`\varepsilon\in\widehat{\mathcal O}_E^\times`$ be the [chosen integral finite adele unit of norm](../definitions/grh_norm_neg_one.md) $`-1`$, so that the [chosen idele](../definitions/grh_norm_neg_one_idele.md) $`\varepsilon_{\mathbb A}\in\mathbb A_E^\times`$ has inverse $`\varepsilon_{\mathbb A}^{-1}=((1)_w,\varepsilon^{-1})`$. Take $`\phi\colon\mathbb A_E^I\to\mathbb A_E^I`$ to be coordinatewise multiplication by $`\varepsilon_{\mathbb A}^{-1}`$, $`\phi_\infty\colon\mathbb C^{V_E^\infty\times I}\to\mathbb C^{V_E^\infty\times I}`$ to be the identity map, and $`\phi_f\colon\mathbb A_{E,f}^I\to\mathbb A_{E,f}^I`$ to be coordinatewise multiplication by $`\varepsilon^{-1}`$. Multiplication by a fixed unit in a topological ring is continuous and additive, with continuous additive inverse given by multiplication by its inverse unit; thus $`\phi`$ and $`\phi_f`$ are continuous additive group isomorphisms, as is the identity map $`\phi_\infty`$.

We check the six defining conditions of an [adelic coordinate change](../definitions/grh_std.md). First, for both $`s_0`$ and $`s_1`$, the orthogonal-sum coordinate map $`\Sigma_t(u,v)_i=\kappa\cdot((u_{w,i})_{w\in V_E^\infty},v_i)`$ acts by coordinatewise multiplication by the same scale idele $`\kappa`$. Because $`\varepsilon_{\mathbb A}^{-1}=((1)_w,\varepsilon^{-1})`$ is $`1`$ at every infinite place and $`\varepsilon^{-1}`$ at the finite places, commutativity of $`\mathbb A_E`$ gives $`\phi(\Sigma_{s_0}(u,v))=\Sigma_{s_1}(\phi_\infty u,\phi_f v)`$. Second, the archimedean bicharacter $`\beta_{s_1}(x,y)=\exp\!\bigl(\tfrac12\sum_{(w,i)\in V_E^\infty\times I}s_1(i)(\overline{y_{w,i}}x_{w,i}-\overline{x_{w,i}}y_{w,i})\bigr)`$ has purely imaginary exponent (equivalently, it is a unit-modulus alternating bicharacter, so $`\overline{\beta_{s_1}(x,y)}=\beta_{s_1}(y,x)`$); complex conjugation negates the exponent, which replaces $`s_1`$ by $`-s_1=s_0`$. Since $`\phi_\infty`$ is the identity, $`\overline{\beta_{s_1}(\phi_\infty x,\phi_\infty y)}=\overline{\beta_{s_1}(x,y)}=\beta_{s_0}(x,y)`$. Third, since $`\phi_\infty`$ is the identity, it trivially preserves the archimedean Gaussian: $`\varphi^\circ_\infty(\phi_\infty x)=\varphi^\circ_\infty(x)`$.

For the finite-place conditions, the [inverse formula](grh_norm_neg_one_inv.md) for $`\varepsilon`$ gives $`\varepsilon^{-1}=-\overline{\varepsilon}`$ in $`\mathbb A_{E,f}`$, so $`\overline{\varepsilon^{-1}}=-\varepsilon`$ by additivity and involutivity of the CM involution. Because $`E`$ is stably unramified as part of the [Weil datum](../definitions/grh_weil_data.md), the [norm-minus-one relation](grh_star_norm_neg_one_mul_self.md) for $`\varepsilon`$ and commutativity of $`\mathbb A_{E,f}`$ give

```math
\overline{\varepsilon^{-1}}\,\varepsilon^{-1}=(-\varepsilon)(-\overline{\varepsilon})=\overline{\varepsilon}\,\varepsilon=-1.
```

Consequently, for all $`x,y\in\mathbb A_{E,f}^I`$, the finite Hermitian pairing $`h_I(y,x)=\sum_{i\in I}\overline{y_i}x_i`$ satisfies

```math
h_I(\phi_f y,\phi_f x)=\sum_{i\in I}\overline{\varepsilon^{-1}y_i}\,(\varepsilon^{-1}x_i)=\overline{\varepsilon^{-1}}\,\varepsilon^{-1}\sum_{i\in I}\overline{y_i}x_i=-h_I(y,x).
```

Fourth, since $`\psi_0`$ is an additive character of $`\mathbb A_{E,f}`$ taking values on the complex unit circle, $`\psi_0(-u)=\psi_0(u)^{-1}`$ and complex conjugation acts on its values as inversion; hence

```math
\overline{\psi_0\!\left(\tfrac12 h_I(\phi_f y,\phi_f x)\right)}=\overline{\psi_0\!\left(-\tfrac12 h_I(y,x)\right)}=\overline{\psi_0\!\left(\tfrac12 h_I(y,x)\right)^{-1}}=\psi_0\!\left(\tfrac12 h_I(y,x)\right).
```

Fifth, setting $`y=x`$ in the pairing identity gives $`h_I(\phi_f x,\phi_f x)=-h_I(x,x)`$. Sixth, because $`\varepsilon\in\widehat{\mathcal O}_E^\times`$, both $`\varepsilon`$ and $`\varepsilon^{-1}`$ lie in the subring $`\widehat{\mathcal O}_E`$ (each has valuation $`1`$ at every finite place). Thus for every $`x\in\mathbb A_{E,f}^I`$ and every $`i\in I`$, $`\varepsilon^{-1}x_i\in\widehat{\mathcal O}_E`$ implies $`x_i=\varepsilon(\varepsilon^{-1}x_i)\in\widehat{\mathcal O}_E`$ and conversely, giving $`\phi_f x\in\widehat{\mathcal O}_E^I\iff x\in\widehat{\mathcal O}_E^I`$. Hence $`D=(\phi,\phi_\infty,\phi_f)\in\mathrm{Std}_\sigma(s_1,s_0)`$, and $`N`$ is its [semilinear transport](../definitions/grh_std_map.md).

Identify column vectors indexed by $`n'\times n`$ with $`n'\times n`$ matrices by their coordinate entries. By the [definition of the pair Weil action](../definitions/grh_pair_weil.md), the group element on $`H`$ associated with $`(g,h)`$ has matrix

```math
M=h\otimes(g^{-1})^{\mathsf T},\qquad MX=hXg^{-1}.
```

The element associated with $`(g^-,h)`$ on $`H^-`$ has the same matrix, since [sign reversal](../definitions/grh_g_neg.md) preserves the matrix of $`g`$. Denote these two elements by $`M_+`$ and $`M_-`$, respectively. Scalar multiplication by $`\varepsilon_{\mathbb A}^{-1}`$ commutes with $`X\mapsto hXg^{-1}`$, so $`\phi(M_-X)=M_+\phi(X)`$ for every $`X`$. The [multiplier identity under sign reversal](grh_weil_multiplier_neg.md) gives

```math
\overline{\Delta_{\mathbb A}(M_+)}
=\upsilon_1(\det M_+)\Delta_{\mathbb A}(M_-).
```

All hypotheses of [intertwining under a twisted coordinate change](grh_std_omega_map.md) are now satisfied, with coefficient $`\upsilon_1(\det M_+)`$. Hence

```math
N\bigl(\omega_H(M_+)f\bigr)
=\upsilon_1(\det M_+)\,\omega_{H^-}(M_-)Nf.
```

The determinant formula for a Kronecker product, applied componentwise over the commutative adele ring, gives

```math
\det M_+=(\det h)^r(\det g)^{-r'}.
```

The formula includes empty index sets, with determinant of the empty matrix equal to one. Write $`u=\det h`$ and $`v=\det g`$. The characters $`a,b,\upsilon_1`$ have modulus one on these norm-one ideles. Using the conjugate-linearity of $`N`$, the preceding intertwining identity becomes

```math
\begin{aligned}
N\bigl(\omega^{S,T}_{a,b}(g,h)f\bigr)
&=\overline{a(u)b(v)^{-1}}\,\upsilon_1(u)^r\upsilon_1(v)^{-r'}\,
\omega_{H^-}(M_-)Nf\\
&=a(u)^{-1}b(v)\,\upsilon_1(u)^r\upsilon_1(v)^{-r'}\,
\omega_{H^-}(M_-)Nf\\
&=(a^{-1}\upsilon_1^r)(u)\,(b^{-1}\upsilon_1^{r'})(v)^{-1}\,
\omega_{H^-}(M_-)Nf.
\end{aligned}
```

Since $`\det g^-=\det g=v`$, the last expression is exactly the target pair Weil action on $`Nf`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSumNegation.lean#L210-L213)

```lean
lemma pairWeil_negSource h f : pairWeil S.neg T (a⁻¹ * upsilonU1 ^ card n) (b⁻¹ * upsilonU1 ^ card
  n') (g.neg, h) (negSource.map f) = negSource.map (pairWeil S T a b (g, h) f) := by
```

The section variables supply `{E : Type} [Field E] [CMType E] [WeilData E] {n n' : Type} [Fintype n] [Fintype n'] {s : n → ℤˣ} {s' : n' → ℤˣ} {S : Space E n s} {T : Space E n' s'} (a b : AutChar E) {g : G E s}`. The map `negSource : Std E conj (homSigns s s') (homSigns (-s) s')` (same file, line 194) has adelic coordinate map `.smul (normNegOneIdele E)⁻¹`, identity real part and finite part `.smul (normNegOne)⁻¹`.
