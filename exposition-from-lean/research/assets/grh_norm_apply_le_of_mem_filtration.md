---
type: lemma
title: "Linear growth of the Lie algebra action along the filtration of a K-highest vector"
status: draft
source:
  kind: note
depends_on: [grh_e_mem_filtration_succ, grh_e_mem_filtration, grh_gap_finite_filtration, grh_gap_casimir_k_bound_of_highest, grh_inner_casimir]
uses_definitions: [grh_hc_param_2, grh_hc_param_has_gap, grh_is_unitary_casimir_ge, grh_filtration, grh_is_k_invariant_form, grh_word_weight_2, grh_casimir_k_value, grh_casimir_value]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "HCParam.IsKHighest.norm_apply_le_of_mem_filtration"
  module: "Lib.DiscreteSeries.Rigidity.CasimirGrowth"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Rigidity/CasimirGrowth.lean"
  lines: "64-83"
---

## Statement

Let $`n`$ be a finite index set, $`H`$ a complex inner product space (inner product conjugate-linear in the first argument), and $`\rho`$ a $`\mathfrak{gl}_n(\mathbb C)`$-module structure on $`H`$, that is, a complex-linear map $`\rho\colon M_n(\mathbb C)\to\mathrm{End}_{\mathbb C}(H)`$ with $`\rho(XY-YX)=\rho(X)\rho(Y)-\rho(Y)\rho(X)`$; write $`E_{ab}=\rho(e_{ab})`$ for the matrix units $`e_{ab}`$. Let $`\varepsilon\colon n\to\mathbb Z^\times`$, let $`l\colon n\to\mathbb Z`$ be a [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$ that [has gap](../definitions/grh_hc_param_has_gap.md) $`h`$ for some $`h\in\mathbb R`$, and let $`\nu\colon n\to\mathbb Z`$. Let $`x\in H`$ be $`K`$-highest of weight $`\nu`$ for $`l`$: $`E_{aa}x=\nu_a x`$ for every $`a`$, and $`E_{ab}x=0`$ whenever $`\varepsilon_a=\varepsilon_b`$ and $`l_b< l_a`$. Assume that $`\rho`$ is [infinitesimally unitary with Casimir bounded below](../definitions/grh_is_unitary_casimir_ge.md) by $`\mathrm{cas}(l)`$ for $`\varepsilon`$, and let $`L\in\mathbb N`$ with $`|\nu_a|\le L`$ for every $`a\in n`$. Let $`(M_s)_{s\in\mathbb N}`$ be the [filtration](../definitions/grh_filtration.md) of $`(\rho,\varepsilon,x)`$, let $`s\in\mathbb N`$ and $`y\in M_s`$, and let $`X\in M_n(\mathbb C)`$. Then $`\rho(X)y\in M_{s+1}`$ and

```math
\lVert\rho(X)y\rVert\le(|n|+1)^4\,(L+1+s)\,\lVert X\rVert\,\lVert y\rVert,
```

where $`\lVert X\rVert`$ is the operator norm of $`X`$ for the Euclidean norm on $`\mathbb C^n`$.

## Proof

Write $`N=|n|`$ and $`T=L+s`$, so that $`L+1+s=T+1`$. Put

```math
\Omega=\sum_{a,b\in n}E_{ab}E_{ba},\qquad \Omega_{\mathfrak k}=\sum_{a\in n}\sum_{\substack{b\in n\\ \varepsilon_a=\varepsilon_b}}E_{ab}E_{ba},
```

the Casimir endomorphisms of the full relation and of the relation of equal signs. $`\Omega`$ is the operator in the definition of [infinitesimal unitarity](../definitions/grh_is_unitary_casimir_ge.md), and $`\Omega_{\mathfrak k}=\rho(\mathrm{Cas}_{\mathfrak k})`$ is the compact Casimir endomorphism. For $`a\in n`$ write $`d_a=\#\{b:l_b< l_a\}-\#\{b:l_a< l_b\}`$ and $`d^{\mathfrak k}_a=\#\{b:\varepsilon_b=\varepsilon_a,\ l_b< l_a\}-\#\{b:\varepsilon_b=\varepsilon_a,\ l_a< l_b\}`$. Each is a difference of the cardinalities of two subsets of $`n`$, both lying in $`[0,N]`$, so

```math
|d_a|\le N,\qquad |d^{\mathfrak k}_a|\le N .
```

**Step 1 (membership).** Since $`X=\sum_{a,b}X_{ab}e_{ab}`$ and $`\rho`$ is complex-linear, $`\rho(X)y=\sum_{a,b}X_{ab}E_{ab}y`$. Each $`E_{ab}y`$ lies in $`M_{s+1}`$ by [the fact that matrix units raise the filtration index by one](grh_e_mem_filtration_succ.md), applied to $`y\in M_s`$. Since $`M_{s+1}`$ is a subspace, $`\rho(X)y\in M_{s+1}`$. This is the first claim.

**Step 2 (reduction to a sum of squares).** Let $`(u_c)_{c\in n}`$ be the standard basis of $`\mathbb C^n`$. Then $`X_{ab}=\langle u_a,Xu_b\rangle`$, so $`|X_{ab}|\le\lVert Xu_b\rVert\le\lVert X\rVert`$ by the Cauchy-Schwarz inequality and the definition of the operator norm. By the triangle inequality,

```math
\lVert\rho(X)y\rVert\le\sum_{a,b}|X_{ab}|\,\lVert E_{ab}y\rVert\le\lVert X\rVert\sum_{a,b}\lVert E_{ab}y\rVert .
```

The Cauchy-Schwarz inequality $`(\sum_{k=1}^m t_k)^2\le m\sum_{k=1}^m t_k^2`$ over the $`m=N^2`$ pairs $`(a,b)`$ then gives

```math
\lVert\rho(X)y\rVert^2\le N^2\lVert X\rVert^2\,S,\qquad S=\sum_{a,b\in n}\lVert E_{ab}y\rVert^2 .
\qquad\text{(1)}
```

**Step 3 (the sum of squares through the two Casimirs).** Split $`S=S_=+S_{\ne}`$, where $`S_=`$ runs over the pairs with $`\varepsilon_a=\varepsilon_b`$ and $`S_{\ne}`$ over those with $`\varepsilon_a\ne\varepsilon_b`$. Both conditions are symmetric in $`(a,b)`$, so we may write $`\lVert E_{ba}y\rVert^2`$ in place of $`\lVert E_{ab}y\rVert^2`$ in either sum. Since $`\varepsilon_a,\varepsilon_b\in\{1,-1\}`$, the integer $`\varepsilon_a\varepsilon_b`$ is $`1`$ if $`\varepsilon_a=\varepsilon_b`$ and $`-1`$ otherwise. Apply [the quadratic form of the Casimir operator of a relation](grh_inner_casimir.md) to the vector $`y`$, first for the relation of equal signs and then for the relation that holds for all pairs:

```math
\langle y,\Omega_{\mathfrak k}y\rangle=\sum_{\varepsilon_a=\varepsilon_b}\lVert E_{ba}y\rVert^2=S_=,\qquad
\langle y,\Omega y\rangle=\sum_{a,b}\varepsilon_a\varepsilon_b\lVert E_{ba}y\rVert^2=S_=-S_{\ne}.
```

Both values are real. Hence

```math
S=2S_=-(S_=-S_{\ne})=2\mathrm{Re}\langle y,\Omega_{\mathfrak k}y\rangle-\mathrm{Re}\langle y,\Omega y\rangle .
\qquad\text{(2)}
```

**Step 4 (the full Casimir term).** By the second condition of [infinitesimal unitarity](../definitions/grh_is_unitary_casimir_ge.md), $`\mathrm{Re}\langle y,\Omega y\rangle\ge\mathrm{cas}(l)\lVert y\rVert^2`$. By the definition of the [Casimir value](../definitions/grh_casimir_value.md) and $`|d_i|\le N`$,

```math
\mathrm{cas}(l)=\frac14\sum_{i\in n}\bigl(l_i^2-d_i^2\bigr)\ge-\frac14\sum_{i\in n}d_i^2\ge-\frac{N^3}{4}.
```

Hence $`-\mathrm{Re}\langle y,\Omega y\rangle\le\frac{N^3}{4}\lVert y\rVert^2`$.

**Step 5 (the compact Casimir term).** Put $`C=NT(T+N)\ge0`$. We claim

```math
\mathrm{Re}\langle y,\Omega_{\mathfrak k}y\rangle\le C\lVert y\rVert^2 .
\qquad\text{(3)}
```

We apply [the lower bound for the compact Casimir from the highest weights occurring](grh_gap_casimir_k_bound_of_highest.md) with the following data: the given $`\rho`$, $`\varepsilon`$, $`l`$ (which has gap $`h`$), $`x`$ ($`K`$-highest of weight $`\nu`$) and the unitarity hypothesis; $`\alpha=-1`$ and $`\beta=-C`$; the given $`s`$ and $`U=M_s`$; a one-element index set $`I=\{\ast\}`$ with $`J_\ast=\mathrm{id}_H`$. The hypotheses of that lemma hold:

- $`U=M_s\subseteq M_s`$. It is finite-dimensional by [finite-dimensionality of the filtration](grh_gap_finite_filtration.md), which applies because $`l`$ has a gap, $`\rho`$ is infinitesimally unitary with Casimir bounded below, and $`x`$ is $`K`$-highest of weight $`\nu`$. It is invariant under every $`E_{ab}`$ with $`\varepsilon_a=\varepsilon_b`$ by [invariance of the filtration under same-sign matrix units](grh_e_mem_filtration.md).
- The form $`\sum_{i\in I}\langle J_iu,J_iv\rangle=\langle u,v\rangle`$ is $`K`$-invariant [↗](../definitions/grh_is_k_invariant_form.md), with $`D=\mathrm{id}_H`$, which commutes with every endomorphism.
- Let $`w=[(a_1,b_1),\dots,(a_m,b_m)]`$ be a word of length $`m\le s`$ and $`\mu=\nu+\mathrm{wt}(w)`$ its [word weight](../definitions/grh_word_weight_2.md). We show $`\beta\le\alpha\mathrm{cas}_{\mathfrak k,l}(\mu)`$, that is, $`\mathrm{cas}_{\mathfrak k,l}(\mu)\le C`$. The extra hypothesis of the lemma about some $`z\in U`$ is not needed for this. By the definition of the word weight, for each $`a\in n`$,

  $`\displaystyle |\mu_a-\nu_a|=\Bigl|\sum_{j=1}^m\bigl(\mathbf 1_{a=a_j}-\mathbf 1_{a=b_j}\bigr)\Bigr|\le\sum_{j=1}^m\bigl|\mathbf 1_{a=a_j}-\mathbf 1_{a=b_j}\bigr|\le m\le s,`$

  so $`|\mu_a|\le|\nu_a|+s\le L+s=T`$ and $`|\mu_a+d^{\mathfrak k}_a|\le T+N`$. Hence $`\mu_a(\mu_a+d^{\mathfrak k}_a)\le|\mu_a|\,|\mu_a+d^{\mathfrak k}_a|\le T(T+N)`$. Summing over $`a`$ in the definition of the [compact Casimir value](../definitions/grh_casimir_k_value.md) gives $`\mathrm{cas}_{\mathfrak k,l}(\mu)=\sum_a\mu_a(\mu_a+d^{\mathfrak k}_a)\le NT(T+N)=C`$.

Since $`y\in U`$, the lemma gives

```math
-C\lVert y\rVert^2=\beta\sum_{i\in I}\lVert J_iy\rVert^2\le\alpha\mathrm{Re}\sum_{i\in I}\langle J_iy,J_i\Omega_{\mathfrak k}y\rangle=-\mathrm{Re}\langle y,\Omega_{\mathfrak k}y\rangle,
```

which is (3).

**Step 6 (conclusion).** Combining (2), (3) and Step 4,

```math
S\le\Bigl(2NT(T+N)+\frac{N^3}{4}\Bigr)\lVert y\rVert^2,
```

and by (1),

```math
\lVert\rho(X)y\rVert^2\le\Bigl(2N^3T^2+2N^4T+\frac{N^5}{4}\Bigr)\lVert X\rVert^2\lVert y\rVert^2 .
```

Let $`P=(N+1)^8`$. Then $`N^4\le P`$ and $`N^5/4\le P`$. Also $`2N^3\le P`$: this is trivial for $`N=0`$, and for $`N\ge1`$ we have $`P=(N+1)^3(N+1)^5\ge 32N^3`$. Since $`T\ge0`$,

```math
2N^3T^2+2N^4T+\frac{N^5}{4}\le PT^2+2PT+P=P(T+1)^2=\bigl((N+1)^4(T+1)\bigr)^2 .
```

Therefore $`\lVert\rho(X)y\rVert^2\le\bigl((N+1)^4(T+1)\lVert X\rVert\lVert y\rVert\bigr)^2`$. Both bases are nonnegative, so taking square roots gives

```math
\lVert\rho(X)y\rVert\le(|n|+1)^4(L+1+s)\lVert X\rVert\lVert y\rVert .
```

Together with Step 1, this proves the statement.

## Formalization

```lean
open Matrix.Norms.L2Operator in
/-- Let l have some gap, `IsUnitaryCasimirGe` hold, x be K-highest of weight ν, |ν_a| ≤ L. For y in
M_s (`GlModule.filtration`) and any matrix X: Xy ∈ M_{s+1} and ‖Xy‖ ≤ (n+1)⁴(L+1+s)‖X‖‖y‖, with ‖X‖
the operator norm. -/
lemma HCParam.IsKHighest.norm_apply_le_of_mem_filtration {L : ℕ} (hx : l.IsKHighest ρ ν x) (h :
  IsUnitaryCasimirGe l ρ) [hg : l.HasGap A] (hR : ∀ a, |ν a| ≤ L) (hy : y ∈ ρ.filtration ε x s) X :
  ρ X y ∈ ρ.filtration ε x (s + 1) ∧ ‖ρ X y‖ ≤ (card n + 1) ^ 4 * (L + 1 + s) * ‖X‖ * ‖y‖ := by
```
