---
type: definition
title: "Contribution of a rational vector to the constant term along an isotropic line"
status: draft
depends_on: [grh_line_radical, grh_weil_data, grh_theta_term, grh_subgroup_qms]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "constTermAt"
  module: "Lib.SiegelWeil.Tower.ConstantTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/Tower/ConstantTerm.lean"
  lines: "24-25"
  statement_hash: "402574315c8d"
  proof_hash: "44cf2132fec7"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with the specified [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n',r`$ be finite index sets with sign functions $`s,s',t`$ taking values in $`\mathbb Z^\times=\{1,-1\}`$. Let $`W,W',V`$ be spaces over $`E`$ with these respective indices and signs. Each space $`S`$ has a rational Gram matrix $`J_S`$ and an invertible adelic frame $`F_S`$ such that $`F_S^*\iota_E(J_S)F_S`$ is the diagonal matrix of its signs at each infinite place and the identity at the finite places. Here $`\iota_E`$ is the diagonal embedding into the adeles, applied entrywise to matrices, and $`*`$ denotes conjugate transpose.

Let $`A`$ be a splitting of $`W'`$ with residual space $`W`$ and a singleton splitting index. Its data are two rational columns $`k,l`$ indexed by $`n'`$ and a rational matrix $`i`$ with row index $`n'`$ and column index $`n`$, satisfying

```math
k^*J_{W'}k=l^*J_{W'}l=0,\qquad l^*J_{W'}k=1,\qquad i^*J_{W'}i=J_W,\qquad i^*J_{W'}k=i^*J_{W'}l=0,\qquad |n'|=|n|+2.
```

For a rational column $`x\in\mathrm{Mat}_{r\times\{\ast\}}(E)`$ and $`f\in\mathcal S(\mathrm{Hom}(W',V))`$, we write $`\mathrm{CT}_A(x,f)`$ for the contribution of $`x`$ to the constant term along the isotropic line, the complex number

```math
\mathrm{CT}_A(x,f)=
\begin{cases}
\displaystyle\frac{\int_M \theta^A\bigl(x;\mathsf n_A(y,0),1\bigr)\,d\nu_R(y)}{\nu_R(M)_{\mathbb R}}, & x^*J_Vx=0,\\[6pt]
0, & x^*J_Vx\ne 0.
\end{cases}
```

Here $`\mathcal S`$ is the $`L^1`$ Banach model for the indicated Hermitian Hom space. The integrand is the [theta kernel term](grh_theta_term.md) $`\theta^A`$ for the splitting $`A`$, the target $`V`$ and the vector $`f`$, with both automorphic characters trivial; its first group argument is the [radical element](grh_line_radical.md) $`\mathsf n_A(y,0)`$, and its last argument $`1`$ is the identity in the adelic unitary group of $`V`$. The radical element $`\mathsf n_A(y,0)`$ is the unipotent radical element of the stabilizer of the isotropic frame taken at the standard coordinates $`(F_W^{-1}y,0)`$, with zero in the second, singleton-by-singleton matrix coordinate. The theta term applies the pair Weil operator at these characters and group elements to $`f`$, takes the mixed-model term $`(\cdot)[F_V^{-1}\iota_E(x)]_{A,V}`$ along $`A`$ for the target $`V`$, and applies the theta functional of $`\mathrm{Hom}(W,V)`$.

The averaging space is $`M=\mathrm{Mat}_{n\times\{\ast\}}(\mathbb A_E)`$, and $`R=\iota_E(\mathrm{Mat}_{n\times\{\ast\}}(E))`$ is its additive subgroup of rational columns. The measure $`\nu_R=\beta_R\mu_M`$ is the [cutoff-weighted measure](grh_subgroup_qms.md) for $`R`$. It is the default matrix volume $`\mu_M`$ weighted by the cutoff selected for the translation action of $`R`$ with counting measure. The cutoff condition on the measurable weight $`\beta_R\colon M\to[0,\infty]`$ and the resulting measure are

```math
\int_R \beta_R(y+u)\,d\#_R(u)=1\quad\text{for every }y\in M,\qquad d\nu_R=\beta_R\,d\mu_M.
```

The volume $`\mu_M`$ is the product of the default adelic volumes on the matrix entries. Each adelic volume is the product of the archimedean volume, using the default complex volume at each infinite place, and the finite adelic Haar measure for which the ring of integral finite adeles has volume $`2^{r_2(E)}/\sqrt{|\mathrm{disc}(E)|}`$, where $`r_2(E)`$ is the number of complex places.

In the displayed average, $`\nu_R(M)_{\mathbb R}`$ is the real value of the total mass, with infinite mass mapped to $`0`$. Division by zero and the Bochner integral of a nonintegrable function both give $`0`$. The branch $`x^*J_Vx=0`$ includes $`x=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/Tower/ConstantTerm.lean#L24-L25)

```lean
/-- The contribution of a rational vector x of V to the constant term along the line of A: the
mean of its term over the radical if x is isotropic, else 0. -/
def constTermAt x f := if xᴴ * V.J * x = 0 then ⨍ y,
  A.thetaTerm V 1 1 f (lineRadical A (y, 0)) x 1 ∂(ratMatrices ..).qms else 0
```
