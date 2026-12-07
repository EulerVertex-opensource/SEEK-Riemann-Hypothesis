---
type: lemma
title: "The discrete-series coefficient on the maximal compact subgroup"
status: draft
source:
  kind: note
depends_on: [grh_is_hol_of_weight_weight_minors, grh_has_gap_neg, grh_gap_integral_mul_conj_weight_minors, grh_gap_is_k_dominant_lowest_k_type, grh_is_haar_measure_haar_u, grh_is_hol_of_weight_integral_mul_conj_hol_minors_pi, grh_weight_minors_eq_det_zpow_mul_prod, grh_mem_max_compact_u]
uses_definitions: [grh_weight_minors, grh_haar_k, grh_ds_coeff, grh_is_hol_of_weight, grh_max_compact_u]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "dsCoeff_of_mem_maxCompactU"
  module: "Lib.DiscreteSeries.FlenstedJensen.PsiBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/PsiBasic.lean"
  lines: "54-57"
  statement_hash: "dcbd889606ce"
  proof_hash: "d3d835dd08be"
---

## Statement

Let $`I`$ be a finite index set of cardinality $`N`$, let $`\varepsilon:I\to\{\pm1\}`$, and set $`J=\mathrm{diag}(\varepsilon)`$. Write $`U(J)=\{g\in\mathrm{GL}_I(\mathbb C):g^*Jg=J\}`$ and $`K=U(J)\cap U(I_N)`$, where $`I_N`$ is the identity matrix and $`g^*`$ is the conjugate transpose. Let $`l:I\to\mathbb Z`$ and $`h\in\mathbb R`$. Assume that $`l`$ is injective, that $`l_i+N-1`$ is even for each $`i\in I`$, and that $`|l_i-l_j|\ge 2h`$ whenever $`\varepsilon_i\ne\varepsilon_j`$.

Define $`2\rho_i=\#\{j:l_j<l_i\}-\#\{j:l_i<l_j\}`$, and define $`2\rho_{c,i}`$ by the same count difference with both counts restricted to $`\varepsilon_j=\varepsilon_i`$. Put $`\mu_i=\lfloor(l_i+2\rho_i)/2\rfloor`$ and $`\Lambda_i=\mu_i-2\rho_{c,i}`$. The parity hypothesis and injectivity give $`2\rho_i\equiv N-1\pmod 2`$, so $`\Lambda=l/2+\rho-2\rho_c`$.

For an integral weight $`w:I\to\mathbb Z`$ and an invertible matrix $`x`$, let $`S_t=\{i\in I:w_i\ge t\}`$ and define

```math
m_w(x)=\prod_{t\in\mathbb Z}\frac{\det x[S_t,S_t]}{(\det x)^{\mathbf 1_{t\le 0}}}.
```

The empty principal minor is $`1`$, and only finitely many factors differ from $`1`$. Let $`du`$ be Haar probability measure on $`K`$ and put $`c_\Lambda=\int_K |m_\Lambda(u)|^2\,du`$. For $`k\in K`$, let $`A`$ be the block diagonal part of $`k`$ obtained by retaining the entries with $`\varepsilon_i=\varepsilon_j`$ and setting the other entries to zero. The discrete-series coefficient at $`k`$ is

```math
\psi_l(k)=\frac{1}{c_\Lambda}\int_K
\frac{m_\Lambda(Au)\,\overline{m_\Lambda(u)}}{m_{-\mu}(u^*A^{-1}ku)}\,du.
```

Then every $`k\in U(J)`$ belonging to $`K`$ satisfies

```math
\psi_l(k)=m_\Lambda(k).
```

## Proof

Fix $`k\in K`$. For every $`u\in K`$, the identities $`u^*Ju=J`$ and $`u^*=u^{-1}`$ give $`Ju=uJ`$. Entrywise, $`(\varepsilon_i-\varepsilon_j)u_{ij}=0`$. In particular the block diagonal part of $`k`$ is $`A=k`$, so $`u^*A^{-1}ku=I_N`$. The determinant and every principal minor of $`I_N`$ are $`1`$, so $`m_{-\mu}(I_N)=1`$. The numerator integral in the definition of $`\psi_l(k)`$ therefore reduces to

```math
\int_K m_\Lambda(ku)\,\overline{m_\Lambda(u)}\,du.
```

For $`\sigma\in\{1,-1\}`$, let $`I_\sigma=\{i\in I:\varepsilon_i=\sigma\}`$. Suppose $`j,i\in I_\sigma`$ are consecutive in increasing $`l`$-order, with $`l_j<l_i`$, and let $`b`$ count the opposite-sign indices $`r`$ with $`l_j<l_r<l_i`$. In the unrestricted root counts, the pair $`i,j`$ contributes $`2`$ to the difference, and each intervening index contributes another $`2`$. In the restricted root counts, only the contribution from $`i`$ and $`j`$ remains. Thus $`2\rho_i-2\rho_j=2(1+b)`$ and $`2\rho_{c,i}-2\rho_{c,j}=2`$. The parity hypothesis gives $`l_i-l_j\ge 2`$, so

```math
\begin{aligned}
\Lambda_i-\Lambda_j
&=\frac{l_i-l_j}{2}+(\rho_i-\rho_j)-(2\rho_{c,i}-2\rho_{c,j})\\
&=\frac{l_i-l_j}{2}+b-1\ge 0.
\end{aligned}
```

Chaining consecutive pairs gives $`\Lambda_i\ge\Lambda_j`$ for every same-sign pair with $`l_j<l_i`$. With $`o_\sigma=-l|_{I_\sigma}`$ and $`w_\sigma=\Lambda|_{I_\sigma}`$, this gives $`w_{\sigma,j}\le w_{\sigma,i}`$ whenever $`o_\sigma(i)<o_\sigma(j)`$. Each $`o_\sigma`$ is injective and positive-first for the constant sign function $`\varepsilon_\sigma=\varepsilon|_{I_\sigma}`$. The positive-before-negative condition is vacuous on each block. The weight $`w_\sigma`$ is $`K`$-dominant for both $`\varepsilon_\sigma`$ and the auxiliary constant sign function $`\mathbf 1`$.

Put $`J_\sigma=\mathrm{diag}(\varepsilon_\sigma)`$ and $`G_\sigma=U(J_\sigma)`$. Since $`J_\sigma=\sigma I_{I_\sigma}`$, with $`I_{I_\sigma}`$ the identity on the block, $`G_\sigma`$ is the ordinary unitary group on that block. It is the one-point group if $`I_\sigma`$ is empty. Each $`G_\sigma`$ is compact and metrizable because it is closed and bounded in its finite-dimensional matrix space. The map $`\iota(v_1,v_{-1})=v_1\oplus v_{-1}`$ is a topological group isomorphism onto $`K`$. The block diagonality proved above gives surjectivity, and taking the two diagonal blocks gives the continuous inverse. Consequently $`K`$ is compact and $`k=k_1\oplus k_{-1}`$ with $`k_\sigma\in G_\sigma`$.

For an integral weight $`w`$ on a finite set and an invertible matrix $`x`$, write $`S_t(w)=\{i:w_i\ge t\}`$. The finite-product formula of [Lemma A.66](grh_weight_minors_eq_det_zpow_mul_prod.md) gives

```math
m_w(x)=(\det x)^a\prod_{a<t\le b}\det x[S_t(w),S_t(w)]
\qquad\text{if }a\le w_i\le b\text{ for every }i.
```

One can take $`a=-B`$ and $`b=B`$ with $`B=\sum_i|w_i|`$. The formula gives continuity on invertible matrices. For $`x=x_1\oplus x_{-1}`$ with both blocks invertible, each threshold set for $`\Lambda`$ splits into the two threshold sets for $`w_\sigma`$. The full determinant and every threshold minor factor into the corresponding determinants of the two blocks. Applying the formula with the common bounds $`\pm\sum_{i\in I}|\Lambda_i|`$ gives

```math
m_\Lambda(x_1\oplus x_{-1})=\prod_{\sigma\in\{1,-1\}}m_{w_\sigma}(x_\sigma).
```

For each $`\sigma`$, identify a singleton tuple in $`G_\sigma^{\{*\}}`$ with its entry $`v\in G_\sigma`$. Apply [Holomorphic extension of left-translated products of weight minors](grh_is_hol_of_weight_weight_minors.md) with signs $`\varepsilon_\sigma`$, auxiliary signs $`\mathbf 1`$, order $`o_\sigma`$, singleton weight $`w_\sigma`$, and left multiplier $`k_\sigma`$. Injectivity and dominance were proved above, and $`\det k_\sigma\ne0`$. Thus $`F_\sigma(v)=m_{w_\sigma}(k_\sigma v)`$ is holomorphic of weight $`w_\sigma`$ in the sense used by the reproducing formula.

For the same singleton tuple, the holomorphic minor product is $`m_{w_\sigma+C_\sigma\mathbf 1}(v)/m_{C_\sigma\mathbf 1}(v)`$, where $`C_1=2\sum_{i\in I_1}|\Lambda_i|`$ and $`C_{-1}=0`$. Here $`\mathbf 1`$ in the weight shift denotes the integer vector with all entries $`1`$, so the shift is constant on its block. For an invertible matrix $`v`$, the finite-product formula with both bounds equal to $`C`$ gives $`m_{C\mathbf 1}(v)=(\det v)^C`$. Using the bounds $`a+C,b+C`$ and the identity $`S_{t+C}(w+C\mathbf 1)=S_t(w)`$ in the same formula gives $`m_{w+C\mathbf 1}(v)=(\det v)^C m_w(v)`$. The determinant factor cancels, so the holomorphic minor product on $`G_\sigma`$ equals $`m_{w_\sigma}(v)`$. This computation includes empty blocks.

Write $`\mu_\sigma=\mu_{J_\sigma}`$ for the designated Cayley-chart measure. Since $`J_\sigma`$ is a Hermitian involution, the [Cayley-chart Haar theorem](grh_is_haar_measure_haar_u.md) gives left invariance and $`0<\alpha_\sigma:=\mu_\sigma(G_\sigma)<\infty`$ by nonemptiness and compactness. Put $`d\nu_\sigma=\alpha_\sigma^{-1}d\mu_\sigma`$. Both $`F_\sigma\overline{m_{w_\sigma}}`$ and $`|m_{w_\sigma}|^2`$ are continuous on $`G_\sigma`$, hence integrable for $`\mu_\sigma`$. The singleton product measure in the [Reproducing formula for products of holomorphic minors](grh_is_hol_of_weight_integral_mul_conj_hol_minors_pi.md) is $`\mu_\sigma`$. The positive-first and dominance hypotheses hold as above. Dividing the formula by $`\alpha_\sigma`$ gives

```math
\int_{G_\sigma} m_{w_\sigma}(k_\sigma v)\,\overline{m_{w_\sigma}(v)}\,d\nu_\sigma(v)
=
m_{w_\sigma}(k_\sigma)\int_{G_\sigma}|m_{w_\sigma}(v)|^2\,d\nu_\sigma(v).
```

Let $`\nu=\iota_*(\nu_1\otimes\nu_{-1})`$. This is a left-invariant probability measure on $`K`$ by the block isomorphism and left invariance of the factors. By second countability, the Borel $`\sigma`$-algebras on the products here are the product Borel $`\sigma`$-algebras. For any continuous $`f:K\to\mathbb C`$, apply Fubini to the bounded continuous function $`(x,y)\mapsto f(x^{-1}y)`$ with measures $`du(x)`$ and $`d\nu(y)`$. For fixed $`x`$, left invariance of $`\nu`$ gives the inner integral $`\int_K f\,d\nu`$. For fixed $`y`$, the substitution $`x=yz`$ and left invariance of $`du`$ give the inner integral $`\int_K f(z^{-1})\,du(z)`$. Taking $`\nu=du`$ in the same calculation gives $`\int_K f(z^{-1})\,du(z)=\int_K f\,du`$. Thus $`\int_K f\,d\nu=\int_K f\,du`$.

Apply this equality to $`m_\Lambda(ku)\overline{m_\Lambda(u)}`$ and $`|m_\Lambda(u)|^2`$. Both functions are continuous, and their pullbacks through $`\iota`$ are products of the corresponding continuous block functions. Fubini and the two block identities give

```math
\begin{aligned}
\int_K m_\Lambda(ku)\,\overline{m_\Lambda(u)}\,du
&=\prod_{\sigma\in\{1,-1\}}
\left(m_{w_\sigma}(k_\sigma)\int_{G_\sigma}|m_{w_\sigma}(v)|^2\,d\nu_\sigma(v)\right)\\
&=m_\Lambda(k)c_\Lambda.
\end{aligned}
```

Finally, $`|m_\Lambda(I_N)|^2=1`$, so continuity gives an open neighborhood $`V`$ of $`I_N`$ on which $`|m_\Lambda|^2>1/2`$. Finitely many left translates of $`V`$ cover $`K`$ by compactness. Left invariance and $`du(K)=1`$ imply $`du(V)>0`$, so $`c_\Lambda\ge du(V)/2>0`$. Division yields $`\psi_l(k)=m_\Lambda(k)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/PsiBasic.lean#L54-L57)

```lean
/-- For a parameter λ of gap h and k in K = U(diag ε) ∩ U(n), ψ_λ(k) = m_Λ(k), the product of
principal minors of weight Λ = λ + ρ − 2ρ_c. -/
lemma dsCoeff_of_mem_maxCompactU {k} (hk : k ∈ maxCompactU ε) : l.dsCoeff k =
  weightMinors l.lowestKType k := by simp_all [mem_maxCompactU,
  by simpa using (isHolOfWeight_weightMinors hg.neg.1 k fun () ↦
  hg.isKDominant_lowestKType).integral_mul_conj_weightMinors hg.neg.1 hg.isKDominant_lowestKType]
```
