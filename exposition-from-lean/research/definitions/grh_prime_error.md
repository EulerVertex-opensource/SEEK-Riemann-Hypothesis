---
type: definition
title: "Prime error function"
status: draft
depends_on: [grh_lambda_sum, grh_log_deriv_mean, grh_entire_l]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "primeError"
  module: "New.Endgame.PrimeError"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Endgame/PrimeError.lean"
  lines: "38-39"
  statement_hash: "e4f627c1fa1e"
  proof_hash: "6a0100f45ddf"
uses_definitions: []
---

## Statement

For a prime natural number $`d`$ and a nonzero natural number $`M`$, we write $`R_{d,M}`$ for the prime error function, the real-valued function on all of $`\mathbb R`$ given by
```math
R_{d,M}(x)
=S_{d,M,0}(x)-S_{d,M,1}(x)
-\frac{\log x}{\varphi(M)}-\mathrm{Re} \Delta_{d,M}(1),
\qquad x\in\mathbb R.
```
Here $`\varphi`$ is Euler’s totient function, and the auxiliary functions are the [normalized weighted sums](grh_lambda_sum.md)
```math
S_{d,M,r}(y)=\frac{\displaystyle\sum_{k=1}^{\lfloor y\rfloor_+}\frac{\lambda_{d,M}(k)}{k}\,k^r}{y^r},
\qquad r\in\mathbb N,\quad y\in\mathbb R,
```
```math
\lambda_{d,M}(k)=\Lambda(k)\,\mathbf 1_{k\equiv 1\ (\mathrm{mod}\ M)}\bigl(1-\chi_K(k)\bigr),
```
where $`\Lambda(k)\,\mathbf 1_{k\equiv 1\ (\mathrm{mod}\ M)}`$ is the von Mangoldt function restricted to the residue class of $`1`$ modulo $`M`$ and $`\chi_K`$ is the quadratic character modulo $`d`$, and the [mean difference of logarithmic derivatives](grh_log_deriv_mean.md)
```math
\Delta_{d,M}(s)=\frac{\displaystyle\sum_{\xi\bmod M}
\left(\frac{(L^{\mathrm{ent}})'(\xi\chi_K,s)}{L^{\mathrm{ent}}(\xi\chi_K,s)}
-\frac{(L^{\mathrm{ent}})'(\xi,s)}{L^{\mathrm{ent}}(\xi,s)}\right)-1}{\varphi(M)},
\qquad s\in\mathbb C.
```
The sum ranges over all complex Dirichlet characters $`\xi`$ modulo $`M`$. The twisted character $`\xi\chi_K`$ is the product of $`\xi`$ and the complex-valued version of $`\chi_K`$, after changing both to level $`Md`$. For a character $`\chi`$ of level $`N`$, $`L^{\mathrm{ent}}(\chi,\cdot)`$ is the [pole-removed](grh_entire_l.md) $`L`$-function: it is $`(s-1)L(\mathbf 1_N,s)`$, with its value at $`s=1`$ filled in, when $`\chi`$ is the trivial character $`\mathbf 1_N`$, and the Dirichlet $`L`$-function $`L(\chi,s)`$ otherwise.

The natural-number floor is $`\lfloor y\rfloor_+=\max(\lfloor y\rfloor,0)`$; the finite sum is empty when this is zero. Powers have natural-number exponents, including $`0^0=1`$. Division by zero is defined to be zero. The logarithm is extended to all of $`\mathbb R`$ by $`\log 0=0`$ and $`\log x=\log|x|`$ for $`x\ne0`$. Each logarithmic derivative means $`f'(s)/f(s)`$, with the derivative assigned zero when $`f`$ is not differentiable at $`s`$. Thus no positivity restriction on $`x`$, nor any nonvanishing or differentiability hypothesis on the displayed functions, is imposed.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/PrimeError.lean#L38-L39)

```lean
def primeError [NeZero M]
    x := lambdaSum d M 0 x - lambdaSum d M 1 x - x.log / φ M - (logDerivMean d M 1).re
```
