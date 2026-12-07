---
type: definition
title: "Gaussian-weighted product of determinant powers"
status: draft
depends_on: [grh_pos_coord_matrix, grh_principal_minor, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "detVectorFn"
  module: "New.Exchange.DeterminantVectors"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/DeterminantVectors.lean"
  lines: "32-33"
  statement_hash: "88800f3d2a97"
  proof_hash: "9088bdd320bc"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w\in V_E^\infty`$, and equip $`E`$ with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Write $`j\in E`$ for the element of the Weil data with $`\mathrm{Im}\Phi_w(j)>0`$ for every $`w`$. Let $`n`$ and $`r`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$ and $`t:r\to\mathbb Z^\times`$ be sign functions, and fix $`k\in\mathbb N`$, $`m:V_E^\infty\to\mathbb N`$, $`c\in\mathbb C`$, and $`F\in\mathrm{Mat}_{n\times r}(\mathbb A_E)`$, where $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ and $`\mathbb A_{E,f}`$ is the ring of finite adeles. Let $`F_w`$ be the complex matrix obtained by taking the $`w`$-component of each entry of $`F`$.

For $`u:V_E^\infty\times(r\times n)\to\mathbb C`$, write $`u_{w,i,a}=u(w,(i,a))`$. Form the $`r\times n`$ complex matrix $`Z_w(u)`$ by retaining the coordinates with equal signs and scaling them at $`w`$.

```math
Z_w(u)_{i,a}=\begin{cases}
(2\pi\mathrm{Im}\Phi_w(j))^{-1/2}u_{w,i,a},&t(i)=s(a),\\
0,&t(i)\ne s(a).
\end{cases}
```

Set $`\mathsf M_w(u)=Z_w(u)F_w`$, the $`r\times r`$ [equal-sign coordinate matrix](grh_pos_coord_matrix.md) at $`w`$. Let $`r_+=\{i\in r:t(i)=1\}`$ and $`r_-=\{i\in r:t(i)=-1\}`$. We write $`f^{\det}_{k,m,c,F}`$ for the function assigning to $`u`$ the complex number

```math
f^{\det}_{k,m,c,F}(u)=c\,\exp\!\left(-\frac12\sum_{w\in V_E^\infty}\sum_{i\in r}\sum_{a\in n}|u_{w,i,a}|^2\right)
\overline{\prod_{w\in V_E^\infty}
  \det\!\bigl(\mathsf M_w(u)|_{r_+\times r_+}\bigr)^{m(w)}
  \det\!\bigl(\mathsf M_w(u)|_{r_-\times r_-}\bigr)^{m(w)+2k}}.
```

The bar denotes complex conjugation, and the two determinants are [principal minors](grh_principal_minor.md) of $`\mathsf M_w(u)`$. An empty principal block has determinant $`1`$, empty products are $`1`$, empty sums are $`0`$, and a zeroth power is $`1`$ even when its base is zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/DeterminantVectors.lean#L32-L33)

```lean
/-- c times the Gaussian at u times the conjugate of ∏_w det₊(M_w)^{m_w}·det₋(M_w)^{m_w+2k},
where M = `posCoordMatrix` s t F u and det± are the principal minors on t = ±1. -/
def detVectorFn u := c * realVac u * star (∏ w, let M := posCoordMatrix s t F u w
             principalMinor M (t · = 1) ^ m w * principalMinor M (t · = -1) ^ (m w + 2 * k))
```
