---
type: lemma
title: "Conjugation of the Weil Multiplier under Reversal of Signs"
status: draft
source:
  kind: note
depends_on: [grh_upsilon_eq_prod_mul_of_v_eq, grh_coe_det, grh_upsilon_mul_fin_multiplier, grh_det_snd]
uses_definitions: [grh_g_mat, grh_weil_multiplier, grh_upsilon_u1, grh_g_neg, grh_real_multiplier, grh_fin_multiplier]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weilMultiplier_neg"
  module: "Lib.Weil.DualPair.PairSumNegation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSumNegation.lean"
  lines: "200-203"
  statement_hash: "2d45b269d3c2"
  proof_hash: "2177b156bb18"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and a Weil datum. Let $`n`$ be a finite index set and let $`s\colon n\to\mathbb Z^\times`$ be a sign function. Write $`G(E,s)`$ for the adelic unitary group with form $`\mathrm{diag}(s)`$ at every infinite place and the identity form over the finite adeles. Let $`g\in G(E,s)`$. For any sign function $`t\colon n\to\mathbb Z^\times`$ and any $`g_1\in G(E,t)`$, if $`s=-t`$ pointwise and $`g`$ and $`g_1`$ have the same underlying matrix over the adele ring of $`E`$, then

```math
\overline{\Delta_{\mathbb A}(g_1)}=\upsilon_{U(1)}(\det g_1)\,\Delta_{\mathbb A}(g).
```

Here $`\Delta_{\mathbb A}`$ is the complex-valued [adelic Weil multiplier](../definitions/grh_weil_multiplier.md) for the corresponding sign function, $`\det g_1`$ is the norm-one adelic determinant, and $`\upsilon_{U(1)}`$ is the [restriction](../definitions/grh_upsilon_u1.md) of the splitting character $`\upsilon`$ in the Weil datum to the norm-one ideles, with its values viewed in $`\mathbb C`$.

## Proof

Use $`s=-t`$ to identify the target of the [sign-reversal map](../definitions/grh_g_neg.md) $`g\mapsto g^-`$, $`G(E,t)\to G(E,-t)`$, with $`G(E,s)`$. At each infinite place this map regards a matrix preserving $`\mathrm{diag}(t)`$ as a matrix preserving $`-\mathrm{diag}(t)`$, since multiplying the form by $`-1`$ preserves the unitary matrix equation. The map is the identity on the finite component. In particular, sign reversal preserves the adelic matrix, so $`g_1^-`$ has the same adelic matrix as $`g_1`$. The matrix equality in the hypothesis and the fact that an element of the adelic unitary group is determined by its matrix now give $`g=g_1^-`$. Write $`M_w`$ for their common matrix at an infinite place $`w`$ and $`h`$ for their common finite component.

Let $`P=\{i\in n:t(i)=-1\}`$. Because the only units of $`\mathbb Z`$ are $`1`$ and $`-1`$, the negative coordinates for $`s`$ form $`P^c=n\setminus P`$. Write $`m_A(M)`$ for the principal minor on $`A`$, with the empty minor equal to $`1`$. The archimedean factors of $`\Delta_{\mathbb A}(g_1)`$ and $`\Delta_{\mathbb A}(g)`$ at $`w`$ are therefore $`\overline{m_P(M_w)}`$ and $`\overline{m_{P^c}(M_w)}`$, respectively, by the definition of the [archimedean multiplier](../definitions/grh_real_multiplier.md) $`\Delta_\infty`$. For each infinite place $`w`$, write $`M=M_w`$ and $`J=\mathrm{diag}(t)`$ as complex $`n\times n`$ matrices. Since $`M`$ belongs to the unitary group for $`t`$, we have $`M^*JM=J`$, and since $`t(i)\in\{1,-1\}`$ for every $`i`$, we have $`J^2=I`$ and $`\det(J)=\prod_{i\in n}t(i)\in\{1,-1\}`$. Taking determinants of $`M^*JM=J`$ yields $`\overline{\det(M)}\det(J)\det(M)=\det(J)`$; cancelling the nonzero factor $`\det(J)`$ gives $`|\det(M)|^2=1`$, so $`|\det(M)|=1`$ and in particular $`\det(M)\neq 0`$.

Next we establish the complementary principal-minor identity for $`M`$. Let $`E_P`$ and $`E_{P^c}=I-E_P`$ be the diagonal coordinate projections onto $`P`$ and $`P^c`$, respectively. For any $`n\times n`$ complex matrix $`X`$, the matrix $`E_{P^c}+E_PX`$ agrees with the identity on rows in $`P^c`$ and has $`(P,P)`$-block $`X_{P,P}`$; after simultaneously permuting rows and columns to list $`P`$ before $`P^c`$, it is block-triangular with diagonal blocks $`X_{P,P}`$ and $`I_{P^c}`$, so $`\det(E_{P^c}+E_PX)=m_P(X)`$, including when $`P`$ or $`P^c`$ is empty by the empty-determinant convention. By the same reasoning, $`\det(E_P+E_{P^c}X)=m_{P^c}(X)`$. Multiplying $`E_{P^c}+E_PM^{-1}`$ on the right by $`M`$ gives $`(E_{P^c}+E_PM^{-1})M=E_P+E_{P^c}M`$, and taking determinants yields Jacobi's complementary principal-minor identity,

```math
m_{P^c}(M)=\det(M)\,m_P(M^{-1}).
```

From $`M^*JM=J`$ and $`J^2=I`$ we also obtain $`M^{-1}=JM^*J`$. Because $`J`$ is diagonal, the $`P\times P`$ block of $`JM^*J`$ is $`J_P(M_{P,P})^*J_P`$, where $`J_P=\mathrm{diag}(t|_P)`$ satisfies $`J_P^2=I_P`$. Taking determinants, using $`\det(J_P)^2=\det(J_P^2)=1`$ and $`\det((M_{P,P})^*)=\overline{\det(M_{P,P})}`$ (both holding when $`P`$ is empty since the empty determinant is $`1`$), gives $`m_P(M^{-1})=\det(J_P)^2\overline{m_P(M)}=\overline{m_P(M)}`$. Combining this with Jacobi's identity yields

```math
m_{P^c}(M_w)=\det(M_w)\,\overline{m_P(M_w)}.
```

Conjugate this identity and multiply by $`\det(M_w)`$. Using $`|\det(M_w)|=1`$ (so $`\det(M_w)\overline{\det(M_w)}=1`$) gives

```math
m_P(M_w)=\det(M_w)\,\overline{m_{P^c}(M_w)}.
```

Set $`F=\Delta_f(h)`$, the [finite multiplier](../definitions/grh_fin_multiplier.md), and let $`y=\det h\in\mathbb A_{E,f}^{\times}`$ be the determinant of its underlying invertible matrix. Write $`(1,y)`$ for the idele with finite part $`y`$ and all infinite components equal to $`1`$. The [complex conjugation of the finite multiplier](grh_upsilon_mul_fin_multiplier.md) gives $`\overline F=\upsilon((1,y))F`$. Conjugating the defining product for $`\Delta_{\mathbb A}(g_1)`$ and using both factor identities yields

```math
\begin{aligned}
\overline{\Delta_{\mathbb A}(g_1)}
&=\left(\prod_{w\mid\infty}m_P(M_w)\right)\overline F\\
&=\left(\prod_{w\mid\infty}\det(M_w)\right)\upsilon((1,y))
\left(\prod_{w\mid\infty}\overline{m_{P^c}(M_w)}\right)F\\
&=\left(\prod_{w\mid\infty}\det(M_w)\right)\upsilon((1,y))\,\Delta_{\mathbb A}(g).
\end{aligned}
```

Let $`x`$ be $`\det g_1`$ viewed as an idele. By the [finite component of the adelic unitary determinant](grh_det_snd.md), its finite component is the underlying finite adele of $`y`$, so the local valuations of $`x_f`$ and $`y`$ agree at every finite place. By definition its component at $`w\mid\infty`$ is $`\det(M_w)`$. Apply the [splitting character values for ideles with matching finite valuations](grh_upsilon_eq_prod_mul_of_v_eq.md) and use $`|\det(M_w)|=1`$ to obtain

```math
\upsilon(x)=\left(\prod_{w\mid\infty}\frac{\det(M_w)}{|\det(M_w)|}\right)\upsilon((1,y))
=\left(\prod_{w\mid\infty}\det(M_w)\right)\upsilon((1,y)).
```

By definition $`\upsilon(x)=\upsilon_{U(1)}(\det g_1)`$. Substituting this value into the product identity proves the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSumNegation.lean#L200-L203)

```lean
lemma weilMultiplier_neg {t} {g₁ : G E t} : s = -t → g.mat = g₁.mat → conj (weilMultiplier g₁) =
  upsilonU1.1 g₁.det * weilMultiplier g := by rintro ⟨⟩ h; erw [ext_mat (h.trans g₁.mat_neg.symm),
  upsilon_eq_prod_mul_of_v_eq, G.neg] <;> simp -implicitDefEqProofs
 [MulEquiv.prodCongr, field, -coe_det, ← units_ne_iff_eq_neg, ← upsilon_mul_finMultiplier]
```
