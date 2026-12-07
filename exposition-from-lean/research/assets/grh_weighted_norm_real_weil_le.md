---
type: lemma
title: "Weighted norm bound for the real Weil representation"
status: draft
source:
  kind: note
depends_on: [grh_lintegral_weighted_norm_smul_le, grh_weighted_norm_real_heis_op_le, grh_weighted_norm_integral_le, grh_weighted_norm_smul, grh_is_vacuum_continuous]
uses_definitions: [grh_weighted_norm, grh_real_weil, grh_real_multiplier, grh_fock_space, grh_weil_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weightedNorm_realWeil_le"
  module: "Lib.Weil.Fock.MixedFockModel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/MixedFockModel.lean"
  lines: "120-124"
  statement_hash: "c8836e9c2c58"
  proof_hash: "b847bc37810d"
---

## Statement

Let $`\iota`$ be a finite index set and let $`\varepsilon\colon\iota\to\mathbb Z^\times=\{-1,1\}`$. Set $`V=\mathbb C^\iota`$, $`J=\mathrm{diag}(\varepsilon)`$, and $`d\mu=\pi^{-|\iota|}\,d\lambda`$, where $`\lambda`$ is Lebesgue measure on $`V`$. Define the Gaussian vacuum $`\varphi^\circ_\infty(x)=\exp(-\tfrac12\sum_{i\in\iota}|x_i|^2)`$ and the bicharacter $`\beta(x,y)=\exp((y^*Jx-x^*Jy)/2)`$. The [Fock space](../definitions/grh_fock_space.md) $`\mathcal F_\varepsilon`$ consists of the $`\mu`$-integrable functions $`f\colon V\to\mathbb C`$ satisfying

```math
f(x)=\int_V f(y)\beta(y,x)\varphi^\circ_\infty(x-y)\,d\mu(y)\qquad\text{for every }x\in V.
```

It carries the $`L^1(\mu)`$ norm. For $`N\in\mathbb N`$, the extended nonnegative [weighted norm](../definitions/grh_weighted_norm.md) is

```math
\|f\|_{(N)}=\int_V (1+\|y\|_\infty)^N|f(y)|\,d\mu(y),
```

where the integral is the nonnegative Lebesgue integral. For every $`N\in\mathbb N`$, every $`v\in\mathcal F_\varepsilon`$, and every $`u\in U(J)=\{A\in\mathrm{GL}_\iota(\mathbb C)\mid A^*JA=J\}`$, let $`A`$ be the underlying matrix of $`u`$. Write $`\|A\|_{\mathrm{op}}`$ for the operator norm of $`A`$ with respect to the supremum norm on $`\mathbb C^\iota`$, and let $`\Delta_\infty(u)=\overline{\det A_{--}}`$ be the [real multiplier](../definitions/grh_real_multiplier.md), where $`A_{--}`$ is the principal block on the negative-sign indices and the empty block has determinant $`1`$. If $`\omega^\infty_\varepsilon`$ denotes the [real Weil representation](../definitions/grh_real_weil.md), then

```math
\bigl\|\omega^\infty_\varepsilon(u)v\bigr\|_{(N)}
\le |\Delta_\infty(u)|\Bigl((1+\|A\|_{\mathrm{op}})^N \|\varphi^\circ_\infty\|_{(N)}\,\|v\|_{(N)}\Bigr).
```

Here $`\varphi^\circ_\infty`$ is regarded as the vacuum vector in $`\mathcal F_\varepsilon`$. The inequality is in $`[0,\infty]`$, with $`0\cdot\infty=0`$.

## Proof

Fix $`N`$, $`v`$, and $`u`$ as in the statement. Let $`\varrho_\varepsilon(a)`$ be the Heisenberg operator given by $`(\varrho_\varepsilon(a)f)(z)=\beta(a,z)f(z-a)`$. Put $`F(y)=\varrho_\varepsilon(Ay)\varphi^\circ_\infty`$ and $`C=(1+\|A\|_{\mathrm{op}})^N \|\varphi^\circ_\infty\|_{(N)}`$. In the construction of $`\omega^\infty_\varepsilon`$, the Heisenberg representation is moved along $`A`$, which replaces $`\varrho_\varepsilon(y)`$ by $`\varrho_\varepsilon(Ay)`$, and the integrated representation acts on the vacuum vector $`\varphi^\circ_\infty`$. Thus the [Weil representation construction](../definitions/grh_weil_rep.md) for the Gaussian multiplier action $`\mathcal A^\infty_\varepsilon`$ gives the Fock-space integral formula

```math
\omega^\infty_\varepsilon(u)v=\Delta_\infty(u)\cdot\int_V v(y)\cdot F(y)\,d\mu(y),
```

where the vector integral is the Bochner integral used in the construction.

For each $`y\in V`$, apply [the weighted norm bound for Heisenberg translations](grh_weighted_norm_real_heis_op_le.md) at $`Ay`$ to the vacuum vector. Then use the shifted supremum-norm bound for matrix–vector multiplication, which bounds $`1+\|Ay\|_\infty`$ by $`(1+\|A\|_{\mathrm{op}})(1+\|y\|_\infty)`$. Taking the $`N`$th power preserves the inequality, and distributing that power over the product and collecting factors gives

```math
\begin{aligned}
\|F(y)\|_{(N)}
&\le (1+\|Ay\|_\infty)^N \|\varphi^\circ_\infty\|_{(N)}\\
&\le C(1+\|y\|_\infty)^N.
\end{aligned}
```

The normalized Lebesgue measure $`\mu`$ is sigma-finite, since bounded boxes of finite measure cover $`V`$. In particular it is s-finite, as required by [the weighted norm bound for a Fock-space Bochner integral](grh_weighted_norm_integral_le.md). By that bound and [absolute homogeneity of the weighted norm](grh_weighted_norm_smul.md),

```math
\begin{aligned}
\bigl\|\omega^\infty_\varepsilon(u)v\bigr\|_{(N)}
&=|\Delta_\infty(u)|\,\left\|\int_V v(y)\cdot F(y)\,d\mu(y)\right\|_{(N)}\\
&\le |\Delta_\infty(u)|\int_V \bigl\|v(y)\cdot F(y)\bigr\|_{(N)}\,d\mu(y).
\end{aligned}
```

The integral in the last line is nonnegative. Because $`\iota`$ is finite, $`V=\mathbb C^\iota`$ is a second-countable topological abelian group equipped with its Borel $`\sigma`$-algebra, and by the definition of the [Fock space](../definitions/grh_fock_space.md), $`\beta`$ defines a Heisenberg structure on $`V`$ for which $`\varphi^\circ_\infty`$ is a vacuum with respect to $`\mu`$. Since $`v\in\mathcal F_\varepsilon`$ is $`\mu`$-integrable and satisfies the pointwise reproducing identity, [continuity of functions in the vacuum model](grh_is_vacuum_continuous.md) shows that $`v\colon V\to\mathbb C`$ is continuous. Apply [the weighted-norm bound for a Fock-space-valued function scaled by a Fock vector](grh_lintegral_weighted_norm_smul_le.md) with input and output weight exponent $`N`$, using the continuity of $`v`$ and the pointwise bound on $`\|F(y)\|_{(N)}`$. This bounds the integral by $`C\,\|v\|_{(N)}`$. Multiplication by $`|\Delta_\infty(u)|`$ preserves the bound in $`[0,\infty]`$, and substitution of $`C`$ gives the claimed inequality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/MixedFockModel.lean#L120-L124)

```lean
lemma weightedNorm_realWeil_le u : weightedNorm N (realWeil u v) ≤ ‖realMultiplier u‖ₑ *
  ((1 + ‖u.1.1‖ₑ) ^ N * weightedNorm N (vacVector : fockSpace ε) *
  weightedNorm N v) := by grw [← lintegral_weightedNorm_smul_le fun _ ↦ by grw [mul_right_comm,
  ← mul_pow, ← one_add_enorm_mulVec_le, ← weightedNorm_realHeisOp_le], ← weightedNorm_integral_le,
  ← weightedNorm_smul, realWeil, weilRep]; rfl
```
