---
type: lemma
title: "Mellin transform of a Dirichlet character theta series"
status: draft
source:
  kind: note
depends_on: [lib_dirichlet_theta_mellin_transform]
uses_definitions: [grh_gaussian_theta]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "mellin_gaussianTheta_char"
  module: "Lib.Analytic.DirichletTheta.MellinTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Analytic/DirichletTheta/MellinTheta.lean"
  lines: "158-164"
  statement_hash: "eb0cfe9774fb"
  proof_hash: "831a53e392bb"
---

## Statement

Let $`j\in\{0,1\}`$, let $`q`$ be a nonzero natural number, and let $`s\in\mathbb C`$. Let $`\chi\colon\mathbb Z/q\mathbb Z\to\mathbb C`$ be a Dirichlet character. Assume, in order, that $`\chi`$ is nonprincipal, that $`\chi(-1)=(-1)^j`$, and that $`\Re s>0`$. Let $`g_j(x)=x^j e^{-\pi x^2}`$ for $`x\in\mathbb R`$ be the Gaussian monomial and define the [Gaussian theta series](../definitions/grh_gaussian_theta.md) with coefficients $`c(n)=\chi(\bar n)`$

```math
\theta_{j,\chi}(t)=\sum_{n=1}^{\infty}\chi(\bar n)g_j(nt),\qquad t\in\mathbb R,
```

where $`\bar n`$ is the residue class of $`n`$ modulo $`q`$ and the sum is assigned the value zero if the family is nonsummable. For a real-variable function $`f`$ with complex values, write $`\mathcal M f(s)=\int_0^\infty t^{s-1}f(t)\,dt`$, using the positive real logarithm in the power and the totalized Lebesgue integral, which is zero for a nonintegrable integrand. In particular $`\mathcal M g_j`$ is the Mellin transform of $`g_j`$, viewed as complex-valued in the integral. Then

```math
\mathcal M\theta_{j,\chi}(s)=\mathcal M g_j(s)L(\chi,s),
```

where $`L(\chi,s)`$ is the Dirichlet $`L`$-function of $`\chi`$.

## Proof

For $`\mathrm{Re}s>1`$ this follows from the classical [Mellin transform of the theta series of a Dirichlet character](../library/davenport_multiplicative_number_theory/assets/lib_dirichlet_theta_mellin_transform.md), which applies to every Dirichlet character $`\chi`$ modulo $`q`$ (with $`a=j\in\{0,1\}`$). For $`t>0`$, the two normalizations are related by $`\theta_{j,\chi}(t)=t^j\psi_j(qt^2,\chi)`$, where $`\psi_j(x,\chi)=\sum_{n=1}^{\infty}n^j\chi(\bar n)e^{-\pi n^2x/q}`$. Substituting $`x=qt^2`$ (so $`dt/t=dx/(2x)`$ and $`t^{s+j}=(x/q)^{(s+j)/2}`$), absolute convergence of the cited integral on $`\mathrm{Re}s>1`$ ensures that the totalized Lebesgue integral coincides with it and yields

```math
\mathcal M\theta_{j,\chi}(s)=\int_0^\infty t^{s+j-1}\psi_j(qt^2,\chi)\,dt=\frac{1}{2}q^{-(s+j)/2}\int_0^\infty\psi_j(x,\chi)\,x^{(s+j)/2-1}\,dx=\frac{1}{2}\pi^{-(s+j)/2}\Gamma\!\left(\frac{s+j}{2}\right)L(\chi,s),
```

since $`L(\chi,s)=\sum_{n=1}^{\infty}\chi(\bar n)n^{-s}`$ for $`\mathrm{Re}s>1`$. On the other hand, substituting $`u=\pi t^2`$ in $`\mathcal Mg_j(s)=\int_0^\infty t^{s+j-1}e^{-\pi t^2}\,dt`$ gives $`\mathcal Mg_j(s)=\frac{1}{2}\pi^{-(s+j)/2}\Gamma\!\bigl(\frac{s+j}{2}\bigr)`$ for $`\mathrm{Re}s>0`$. Thus both sides agree on $`\mathrm{Re}s>1`$, and we extend the identity to $`\mathrm{Re}s>0`$ by analytic continuation.

The left side is holomorphic on $`\mathrm{Re}s>0`$. We first prove the uniform bound $`|\theta_{j,\chi}(t)|\le 3qe\cdot e^{-t}`$ for all $`t>0`$. For $`j\in\{0,1\}`$ and $`x\ge 0`$, we have $`0\le x^j\le x+1\le e^x`$; since $`\pi>3`$, $`e<3`$, and $`(1-2x)-(x-3x^2)=3(x-\tfrac12)^2+\tfrac14>0`$, it follows that

```math
0\le g_j(x)=x^j e^{-\pi x^2}\le e^{x-3x^2}\le e^{1-2x}\le 3e^{-2x}.
```

Hence for any coefficient sequence $`c\colon\mathbb N\to\mathbb C`$ with $`|c(n)|\le 1`$ for all $`n`$ and any $`u>0`$, each term satisfies $`|c(n)g_j(nu)|\le 3(e^{-2u})^n`$, so the series $`\sum_{n=1}^{\infty}c(n)g_j(nu)`$ converges absolutely and

```math
|\theta_{j,c}(u)|\le \sum_{n=1}^{\infty}3e^{-2nu}=\frac{3e^{-2u}}{1-e^{-2u}}=\frac{3e^{-u}}{e^u-e^{-u}}\le \frac{3e^{-u}}{u},
```

using $`e^u\ge 1+u`$ and $`e^{-u}<1`$ (so $`e^u-e^{-u}>u>0`$). For $`t\ge 1`$, applying this with $`c(n)=\chi(\bar n)`$ (which has $`|c(n)|\le 1`$) and using $`q\ge 1`$ and $`e>1`$ gives $`|\theta_{j,\chi}(t)|\le 3e^{-t}/t\le 3e^{-t}\le 3qe\cdot e^{-t}`$.

For $`0< t\le 1`$, we use Poisson summation. For any real $`a`$ and $`u>0`$, the Schwartz function $`y\mapsto g_j((y+a)u)`$ has Fourier transform $`\xi\mapsto (-i)^j u^{-1}e^{2\pi ia\xi}g_j(\xi/u)`$, so Poisson summation yields the convergent identity

```math
i^j u\sum_{m\in\mathbb Z}g_j\bigl((m+a)u\bigr)=\sum_{n\in\mathbb Z}e^{2\pi ian}g_j(n/u).
```

Taking $`u=qt`$ and $`a=r/q`$ for $`r\in\{0,1,\dots,q-1\}`$, multiplying by $`\chi(\bar r)`$, summing over $`r`$, and dividing by $`q`$ gives

```math
i^j t\sum_{n\in\mathbb Z}\chi(\bar n)g_j(nt)=\sum_{n\in\mathbb Z}\varphi(\bar n)g_j\bigl(n(qt)^{-1}\bigr),
```

where $`\varphi(x)=q^{-1}\sum_{a\in\mathbb Z/q\mathbb Z}\chi(a)e^{2\pi iax/q}`$ is the inverse discrete Fourier transform of $`\chi`$ on $`\mathbb Z/q\mathbb Z`$, and the left-hand reindexing uses the bijection $`(r,m)\mapsto r+qm`$ onto $`\mathbb Z`$. Since $`\chi`$ is nonprincipal, we have $`q>1`$ and hence $`\chi(0)=0`$, while orthogonality of characters gives $`\varphi(0)=q^{-1}\sum_{a\in\mathbb Z/q\mathbb Z}\chi(a)=0`$. Moreover $`\chi(-x)=(-1)^j\chi(x)`$ and (by substituting $`a\mapsto -a`$) $`\varphi(-x)=(-1)^j\varphi(x)`$; combined with $`g_j(-y)=(-1)^j g_j(y)`$, both summands on $`\mathbb Z`$ are even and vanish at $`n=0`$. Thus the two $`\mathbb Z`$-sums equal $`2\theta_{j,\chi}(t)`$ and $`2\theta_{j,\varphi}((qt)^{-1})`$, so dividing by $`2`$ and taking moduli gives $`t|\theta_{j,\chi}(t)|=|\theta_{j,\varphi}((qt)^{-1})|`$. Since $`|\varphi(x)|\le q^{-1}\sum_{a\in\mathbb Z/q\mathbb Z}|\chi(a)|\le 1`$ for every $`x\in\mathbb Z/q\mathbb Z`$, the trivial theta estimate at $`u=(qt)^{-1}`$ yields

```math
t|\theta_{j,\chi}(t)|=\bigl|\theta_{j,\varphi}\bigl((qt)^{-1}\bigr)\bigr|\le \frac{3e^{-(qt)^{-1}}}{(qt)^{-1}}=3qt\,e^{-(qt)^{-1}}\le 3qt,
```

because $`e^{-(qt)^{-1}}\le 1`$. Dividing by $`t>0`$ gives $`|\theta_{j,\chi}(t)|\le 3q`$, and since $`t\le 1`$ implies $`1\le e^{1-t}=e\cdot e^{-t}`$, we obtain $`|\theta_{j,\chi}(t)|\le 3qe\cdot e^{-t}`$ for all $`t>0`$. Moreover $`\theta_{j,\chi}`$ is measurable, being a pointwise limit of continuous partial sums wherever the series converges (in particular for every $`t>0`$) and $`0`$ elsewhere. On any compact subset of $`\{s\in\mathbb C:\mathrm{Re}s>0\}`$ with $`0< a\le\mathrm{Re}s\le A`$, the holomorphic integrand $`s\mapsto t^{s-1}\theta_{j,\chi}(t)`$ is uniformly dominated by the integrable majorant $`3qe\,t^{a-1}`$ on $`(0,1]`$ and $`3qe\,t^{A-1}e^{-t}`$ on $`[1,\infty)`$, so $`\mathcal M\theta_{j,\chi}`$ is holomorphic on $`\mathrm{Re}s>0`$.

The right side is holomorphic on $`\mathrm{Re}s>0`$ as well. Since $`g_j`$ is continuous and satisfies $`|g_j(t)|\le 3e^{-2t}\le 3e^{-t}`$ for $`t>0`$, the same majorant argument shows that $`\mathcal Mg_j`$ is holomorphic on $`\mathrm{Re}s>0`$, and $`L(\chi,s)`$ is entire because $`\chi`$ is nonprincipal.

The half-plane $`\mathrm{Re}s>0`$ is connected, and the two holomorphic functions agree on the nonempty open subset $`\mathrm{Re}s>1`$. By the identity theorem they agree on all of $`\mathrm{Re}s>0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Analytic/DirichletTheta/MellinTheta.lean#L158-L164)

```lean
/-- For j ≤ 1 and non-principal χ with χ(−1) = (−1)^j, the Mellin transform of t ↦ ∑_{n ≥ 1}
χ(n) g(nt), g = `gaussianMonomial` j, equals Γ_j(s) L(s, χ) for Re s > 0. -/
lemma mellin_gaussianTheta_char (hs : 0 < s.re) : mellin (gaussianTheta j (χ ·)) s =
  gaussianMellin j s * χ.LFunction s := have o := isOpen_re_gt
  ((mellin_differentiableOn_and_bounded (norm_gaussianTheta_char_le h1 hp)).1.analyticOnNhd
    (o 0)).eqOn_of_preconnected_of_eventuallyEq
  ((gaussianMellin_differentiableOn_and_bdd.1.mul (by fun_prop)).analyticOnNhd (o 0))
    (convex_halfSpace_re_gt 0).isPreconnected (by simp : 0 < re 2) (.mono ((o 1).mem_nhds (by simp))
  (by simp_all [mellin_gaussianTheta, χ.LFunction_eq_LSeries])) hs
```
