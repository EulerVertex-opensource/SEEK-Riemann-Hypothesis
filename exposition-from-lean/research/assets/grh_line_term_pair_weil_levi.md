---
type: lemma
title: "Levi equivariance of the two line terms in the pair Weil representation"
status: draft
source:
  kind: note
depends_on: [grh_g_mat_inv, grh_gap_hom_source_zero_term_pair_weil, grh_gap_hom_target_zero_term_pair_weil]
uses_definitions: [grh_line_term, grh_pair_weil, grh_upsilon_u1, grh_line_levi, grh_space_char, grh_splitting_levi, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "lineTerm_pairWeil_levi"
  module: "Lib.Weil.DualPair.TwoLineTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoLineTerms.lean"
  lines: "174-184"
  statement_hash: "9a00fbdbb513"
  proof_hash: "791128d3038e"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_E`$ for its adele ring, $`\mathbb A_E^\times`$ for its idele group, and $`x\mapsto\bar x`$ for its involution. Let $`n,n',r,r'`$ be finite index sets with sign vectors $`s,s',t,t'`$ in $`\mathbb Z^\times`$, respectively. Let $`W,W',V,V'`$ be framed Hermitian spaces on those index sets with the indicated signs. For each such space $`Y`$, write $`G_Y`$ for its adelic unitary group in standard coordinates, with the indicated diagonal sign form at each infinite place and the identity form at the finite adeles.

Fix one-line splittings $`A`$ of $`W'`$ over $`W`$ and $`X`$ of $`V'`$ over $`V`$. A one-line splitting consists of isotropic columns $`q,l`$ over $`E`$ with $`l^*Jq=1`$, together with an isometric inclusion of the smaller space orthogonal to both columns. The larger space has rank two more than the smaller space. For a splitting $`D`$, write $`m_D(v,j)`$ for the [Levi element](../definitions/grh_splitting_levi.md) acting on the $`q`$-line by $`v`$, on the smaller space by $`j`$, and on the $`l`$-line by $`\bar v^{-1}`$. Write $`\mathsf m_X(c,h)=m_X(c^{-1},h)`$ for the [Levi homomorphism for an isotropic line](../definitions/grh_line_levi.md).

Let $`u\in\mathbb A_E^\times`$ satisfy $`u=1`$ or $`|r|=|n|`$. For every continuous circle-valued character $`a`$ of the norm-one ideles that is trivial on rational points, every $`\beta\in\{\mathrm{true},\mathrm{false}\}`$, every $`\xi\in\mathbb A_E`$, every $`g\in G_W`$, every $`c\in\mathbb A_E^\times`$, every $`h\in G_V`$, and every $`f\in\mathcal S(\mathrm{Hom}(W',V'))`$, put $`x=cu`$, $`m=|n|`$, and $`k=|r|`$. Let $`\upsilon`$ be the splitting character in the Weil datum and let $`\upsilon_{U(1)}`$ be its [restriction to the norm-one ideles](../definitions/grh_upsilon_u1.md). Write $`d(y)=\sqrt{|y|_{\mathbb A}}`$ for the positive square root of the idele module and $`\chi_{a,j}(y)=a(y/\bar y)\upsilon(y)^{-j}`$ for the [twisted base change](../definitions/grh_space_char.md) of $`a`$. Set $`\delta_\beta=0`$ and $`\eta_\beta(x)=x`$ when $`\beta`$ is true, and set $`\delta_\beta=2`$ and $`\eta_\beta(x)=\overline{x^{-1}}`$ when $`\beta`$ is false. Products involving $`\xi`$ use the underlying adeles of the ideles.

Write $`\omega_{a,b}(g,h)`$ for the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md), the operator on the Weil model $`\mathcal S(\mathrm{Hom}(S,T))`$ obtained from the Weil action associated to the matrix map $`Y\mapsto hYg^{-1}`$, multiplied by $`a(\det h)b(\det g)^{-1}`$. Write $`L^\beta_{A,X}(\xi)`$ for the [line-term operator](../definitions/grh_line_term.md) with splittings $`A,X`$. Then the following equality holds in $`\mathcal S(\mathrm{Hom}(W,V))`$, with the displayed coefficient acting by complex scalar multiplication.

```math
L^\beta_{A,X}(\xi)\Bigl(\omega_{a\upsilon_{U(1)},a\upsilon_{U(1)}}\bigl(m_A(u,g),\mathsf m_X(c,h)\bigr)f\Bigr)
=
\frac{d(u)^{2k+2}}{\chi_{a,m}(x)\,d(x)^{m+\delta_\beta}}
\omega_{a,a}(g,h)\Bigl(L^\beta_{A,X}\bigl(\xi\eta_\beta(x)\bigr)f\Bigr).
```

## Proof

Put $`G'=m_A(u,g)`$ and $`H'=\mathsf m_X(c,h)`$, and use the same symbols for their matrices in standard adelic coordinates when multiplying matrices. For either splitting $`D`$, denote its adelic frame columns by $`K_D,L_D`$, its adelic inclusion by $`I_D`$, and its coordinate projections by $`p_{K,D},p_{L,D},p_{I,D}`$. Each projection returns the corresponding coordinate and kills the other two frame blocks, and the frame blocks reconstruct the identity. Thus the defining formula for the Levi matrix acts blockwise in these coordinates. In particular,

```math
\begin{aligned}
H'^{-1}K_X&=cK_X, & H'^{-1}L_X&=\bar c^{-1}L_X,\\
p_{K,A}G'&=u p_{K,A}, & p_{L,A}G'&=\bar u^{-1}p_{L,A}.
\end{aligned}
```

The $`K`$-frame scalars of $`G'`$ and $`H'`$ are $`u`$ and $`c^{-1}`$, respectively. The matrices induced on the smaller spaces are exactly $`g`$ and $`h`$, since $`p_{I,A}G'I_A=g`$ and $`p_{I,X}H'I_X=h`$. These are the frame-action and smaller-space hypotheses in the two zero-term equivariance lemmas. The determinants of the one-by-one frame matrices are their scalar entries. Also, since the larger space of a one-line splitting has rank two more than the smaller one, $`\mathrm{rk}W'=m+2`$ and $`\mathrm{rk}V'=k+2`$.

Write $`\varrho(B)`$ for the Heisenberg operator whose translation vector is the vectorization of the matrix $`B`$. By the definitions of $`L^\beta_{A,X}`$ and of the source term, the true branch translates by $`B=\xi K_Xp_{K,A}`$, then takes the source zero term for $`A`$ and the target zero term for $`X`$. The false branch translates by $`B=\xi L_Xp_{L,A}`$, then takes the target zero term for $`X`$ and the source zero term for $`A`$. Here each zero term uses the induced splitting of the current Hom space. By the Heisenberg covariance of the dual-pair Weil representation, moving a translation past the pair operator puts the pair operator on the outside and changes the translation matrix from $`B`$ to $`H'^{-1}BG'`$. The four block identities give, in the two branches,

```math
\begin{aligned}
H'^{-1}(\xi K_Xp_{K,A})G'&=\xi x K_Xp_{K,A},\\
H'^{-1}(\xi L_Xp_{L,A})G'&=\xi\overline{x^{-1}}L_Xp_{L,A}.
\end{aligned}
```

Consequently, after moving the translation, the two zero terms act on the pair operator applied to the translated vector with parameter $`\xi\eta_\beta(x)`$.

For the source zero term, the [equivariance of the source zero term under the pair Weil representation](grh_gap_hom_source_zero_term_pair_weil.md) removes one factor of $`\upsilon_{U(1)}`$ from the first character and contributes $`\chi_{b,j}(u)^{-1}d(u)^j`$, where $`b`$ is the second character and $`j`$ is the current target rank. For the target zero term, the [equivariance of the target zero term under the pair Weil representation](grh_gap_hom_target_zero_term_pair_weil.md) removes one factor of $`\upsilon_{U(1)}`$ from the second character and contributes $`\chi_{b_1,j}(c^{-1})d(c^{-1})^j`$, where $`b_1`$ is the first character and $`j`$ is the current source rank. Both statements specialize to these formulas because the splitting index set has one element and the frame determinants are $`u`$ and $`c^{-1}`$. Since $`\upsilon_{U(1)}(y/\bar y)=\upsilon(y)^2`$, we have $`\chi_{a\upsilon_{U(1)},j+2}=\chi_{a,j}`$ for every natural number $`j`$.

If $`\beta`$ is true, apply the source lemma with target $`V'`$ and characters $`(a\upsilon_{U(1)},a\upsilon_{U(1)})`$. It reduces the source to $`W`$, leaves characters $`(a,a\upsilon_{U(1)})`$ and contributes $`\chi_{a\upsilon_{U(1)},k+2}(u)^{-1}d(u)^{k+2}`$. Apply the target lemma with source $`W`$ to reduce the target to $`V`$. It leaves characters $`(a,a)`$ and contributes $`\chi_{a,m}(c^{-1})d(c^{-1})^m`$. If $`\beta`$ is false, apply the target lemma first with source $`W'`$ and characters $`(a\upsilon_{U(1)},a\upsilon_{U(1)})`$. It reduces the target to $`V`$, leaves characters $`(a\upsilon_{U(1)},a)`$ and contributes $`\chi_{a\upsilon_{U(1)},m+2}(c^{-1})d(c^{-1})^{m+2}`$. The source lemma with target $`V`$ then reduces the source to $`W`$, leaves characters $`(a,a)`$ and contributes $`\chi_{a,k}(u)^{-1}d(u)^k`$. The zero terms are complex-linear, so the two scalars multiply in each branch. The remaining vector in both branches is $`\omega_{a,a}(g,h)L^\beta_{A,X}(\xi\eta_\beta(x))f`$.

The idele module is a monoid homomorphism and is positive on ideles. Its positive square root $`d`$ is therefore multiplicative. The character values lie on the unit circle. Using multiplicativity, inversion, and the identity for $`\chi_{a\upsilon_{U(1)},j+2}`$, the two scalar products become

```math
\begin{aligned}
C_{\mathrm{true}}&=\frac{d(u)^{k+2}}{\chi_{a,k}(u)\chi_{a,m}(c)\,d(c)^m},\\
C_{\mathrm{false}}&=\frac{d(u)^k}{\chi_{a,k}(u)\chi_{a,m}(c)\,d(c)^{m+2}}.
\end{aligned}
```

If $`u=1`$, all factors at $`u`$ are $`1`$ and $`x=c`$, so each scalar is the one in the statement. If $`k=m`$, the product $`\chi_{a,k}(u)\chi_{a,m}(c)`$ is $`\chi_{a,m}(x)`$. In the true branch, multiplying numerator and denominator by $`d(u)^m`$ replaces $`d(c)^m`$ by $`d(x)^m`$ and gives numerator exponent $`k+2+m=2k+2`$. In the false branch, multiplying by $`d(u)^{m+2}`$ replaces $`d(c)^{m+2}`$ by $`d(x)^{m+2}`$ and gives numerator exponent $`k+m+2=2k+2`$. These are the asserted coefficients in both Boolean cases.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoLineTerms.lean#L174-L184)

```lean
/-- If u = 1 or rk V = rk W, the Levi elements (u, g), (c, h) pass through `lineTerm`:
with x = cu, ξ becomes ξx for β true and ξx̄⁻¹ otherwise, up to `AutChar.spaceChar` a (rk W) at
x⁻¹ and powers of |u|, |x|. -/
lemma lineTerm_pairWeil_levi {u} (hu : u = 1 ∨ card r = card n) a β ξ g c h f : let x := c * u
  lineTerm A X β ξ (pairWeil _ _ (a * upsilonU1) (a * upsilonU1) (A.levi (.scalar _ u, g),
    lineLevi X (c, h)) f) = (√(ideleAbs u) ^ (2 * card r + 2) /
    ((a.spaceChar (card n)).1 x * √(ideleAbs x) ^ (card n + ite β 0 2)) :
    ℂ) • pairWeil W V a a (g, h) (lineTerm A X β (ξ * ite β ↑x (star ↑x⁻¹)) f) := by
  rcases @homTarget_zeroTerm_pairWeil (hk := X.levi_mul_kAdelic (.scalar _ c⁻¹) h),
    @homSource_zeroTerm_pairWeil (hk := A.levi_mul_kAdelic (.scalar _ u) g)
  revert β; simp_all [lineLevi, A.card_eq, X.card_eq, Pi.star_def, smul_smul, varrho_pairWeil,
    pow_mul', conjTranspose_coord, G.mat_inv, ← smul_eq_diagonal_mul, mul_pow,
    AutChar.spaceChar, -matToVec_smul, Splitting.levi, -Subtype.forall]
  cases hu <;> simp [*] <;> constructor <;> field_simp <;> ring
```
