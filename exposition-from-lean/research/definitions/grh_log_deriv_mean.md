---
type: definition
title: "Mean difference of logarithmic derivatives under quadratic twisting"
status: draft
depends_on: [grh_entire_l]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "logDerivMean"
  module: "New.Endgame.PrimeError"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Endgame/PrimeError.lean"
  lines: "33-34"
  statement_hash: "9d75afb29da7"
  proof_hash: "317570a1796a"
uses_definitions: []
---

## Statement

For a prime natural number $`d`$, a nonzero natural number $`M`$, and $`s\in\mathbb C`$, we write $`\Delta_{d,M}(s)`$ for the normalized sum of the differences of logarithmic derivatives over all complex Dirichlet characters modulo $`M`$:
```math
\Delta_{d,M}(s)
=\frac{1}{\varphi(M)}\left(\sum_{\xi\in\widehat{(\mathbb Z/M\mathbb Z)^\times}}\left[\frac{(L^{\mathrm{ent}})'(\xi\chi_K,s)}{L^{\mathrm{ent}}(\xi\chi_K,s)}-\frac{(L^{\mathrm{ent}})'(\xi,s)}{L^{\mathrm{ent}}(\xi,s)}\right]-1\right).
```
Here $`\varphi(M)`$ is Euler's totient, regarded as a complex number, and the sum runs over the complex Dirichlet characters $`\xi`$ modulo $`M`$. Write $`\chi_K`$ for the integer-valued quadratic character $`\left(\frac{\cdot}{d}\right)`$ on $`\mathbb Z/d\mathbb Z`$. The twist $`\xi\chi_K`$ is the character modulo $`Md`$ obtained by changing the levels of $`\xi`$ and $`\chi_K`$ to $`Md`$, embedding the values of $`\chi_K`$ into $`\mathbb C`$, and multiplying. Explicitly, for $`a\in\mathbb Z`$,
```math
(\xi\chi_K)(a)=
\begin{cases}
\xi(a\bmod M)\,\chi_K(a\bmod d),&\gcd(a,Md)=1,\\
0,&\gcd(a,Md)\ne1.
\end{cases}
```
For a nonzero modulus $`N`$ and a complex Dirichlet character $`\chi`$ modulo $`N`$, the [pole-removed](grh_entire_l.md) $`L`$-function $`L^{\mathrm{ent}}(\chi,\cdot)`$ is
```math
L^{\mathrm{ent}}(\chi,s)=
\begin{cases}
L(\chi,s),&\chi\ne\mathbf1_N,\\
(s-1)L(\mathbf 1_N,s),&\chi=\mathbf1_N\text{ and }s\ne1,\\
\displaystyle\prod_{p\mid N\,,\ p\text{ prime}}(1-p^{-1}),&\chi=\mathbf1_N\text{ and }s=1.
\end{cases}
```
Here $`L(\chi,s)`$ denotes the Dirichlet $`L`$-function of $`\chi`$, and $`L(\mathbf 1_N,s)`$ that of the principal character $`\mathbf1_N`$ modulo $`N`$. The product is over distinct prime divisors, with empty product $`1`$. Derivatives are complex derivatives, taken to be zero where differentiability fails, and every quotient with zero denominator is assigned zero. Thus the definition includes all $`s\in\mathbb C`$, including zeros of either function, and imposes no coprimality condition on $`d`$ and $`M`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/PrimeError.lean#L33-L34)

```lean
def logDerivMean [NeZero M] s :=
  (∑ ξ, (logDeriv (entireL (quadTwist ξ d)) s - logDeriv (@entireL M _ ξ) s) - 1) / φ M
```
