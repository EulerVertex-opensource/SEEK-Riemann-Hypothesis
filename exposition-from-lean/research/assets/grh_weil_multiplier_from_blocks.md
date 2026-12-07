---
type: lemma
title: "Block multiplicativity of the Weil multiplier"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_weil_multiplier, grh_real_multiplier, grh_weil_data, grh_gl_multiplier, grh_chi_fin, grh_saturating_elem, grh_sat]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weilMultiplier_fromBlocks"
  module: "Lib.Weil.Construction.DataProduct"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/DataProduct.lean"
  lines: "109-113"
  statement_hash: "9cddffdc83eb"
  proof_hash: "a23317ef5473"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`n,n_2,n_1`$ be finite index sets with sign functions $`s\colon n\to\mathbb Z^\times`$, $`s_2\colon n_2\to\mathbb Z^\times`$, and $`s_1\colon n_1\to\mathbb Z^\times`$. Suppose $`e\colon n_1\sqcup n_2\xrightarrow{\sim} n`$ is a bijection satisfying $`s\circ e=s_1\sqcup s_2`$, where $`s_1\sqcup s_2`$ restricts to $`s_i`$ on the $`i`$th summand.

Fix a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ for this CM type. For a finite index set $`I`$ and a sign function $`t`$ on $`I`$, let $`G(E,t)`$ be the product of a copy of $`U(\mathrm{diag}t)`$ over $`\mathbb C`$ at each infinite place and the unitary group of the identity form over the finite adeles of $`E`$. Write $`\mathrm{mat}(g)`$ for the adelic matrix of $`g`$ and $`\Delta_{\mathbb A}(g)`$ for its complex [adelic Weil multiplier](../definitions/grh_weil_multiplier.md). Let $`g\in G(E,s)`$, $`g_1\in G(E,s_1)`$, and $`g_2\in G(E,s_2)`$. If simultaneous reindexing along $`e`$ gives

```math
\bigl(\mathrm{mat}(g)_{e(a),e(b)}\bigr)_{a,b\in n_1\sqcup n_2}
=\begin{pmatrix}\mathrm{mat}(g_1)&0\\0&\mathrm{mat}(g_2)\end{pmatrix},
```

then

```math
\Delta_{\mathbb A}(g)=\Delta_{\mathbb A}(g_1)\Delta_{\mathbb A}(g_2).
```

## Proof

By definition, for any element $`h`$ of one of these adelic unitary groups, $`\Delta_{\mathbb A}(h)`$ is the product over all infinite places $`w`$ of $`\overline{\det D_w(h)}`$—where $`D_w(h)`$ is the principal submatrix of the component $`h_w`$ on the indices of sign $`-1`$—times the [finite adelic multiplier](../definitions/grh_gl_multiplier.md) $`\Delta_{\mathrm{GL}}(h_f)`$ of the underlying invertible matrix of the finite component $`h_f`$. Reading the block-diagonal hypothesis on $`\mathrm{mat}(g)`$ at each infinite place $`w`$ shows that simultaneously reindexing $`g_w`$ along $`e`$ yields the block-diagonal matrix with blocks $`(g_1)_w`$ and $`(g_2)_w`$. Since $`s\circ e=s_1\sqcup s_2`$, reindexing along $`e`$ restricts to a bijection between the negative-sign indices of $`s_1\sqcup s_2`$ and those of $`s`$, and turns $`D_w(g)`$ into the block-diagonal matrix with blocks $`D_w(g_1)`$ and $`D_w(g_2)`$. Because simultaneous reindexing preserves determinants, $`\det D_w(g)=\det D_w(g_1)\det D_w(g_2)`$ (an empty determinant being $`1`$); taking complex conjugates and multiplying over all infinite places $`w`$ gives

```math
\prod_{w\mid\infty}\overline{\det D_w(g)}=\left(\prod_{w\mid\infty}\overline{\det D_w(g_1)}\right)\left(\prod_{w\mid\infty}\overline{\det D_w(g_2)}\right).
```

For the finite factor, write $`A\in\mathrm{GL}_n(\mathbb A_{E,f})`$, $`A_1\in\mathrm{GL}_{n_1}(\mathbb A_{E,f})`$, and $`A_2\in\mathrm{GL}_{n_2}(\mathbb A_{E,f})`$ for the underlying matrices of $`g_f`$, $`(g_1)_f`$, and $`(g_2)_f`$. Writing $`X\oplus Y`$ for the $`(n_1\sqcup n_2)\times(n_1\sqcup n_2)`$ block-diagonal matrix with diagonal blocks $`X`$ and $`Y`$, the block-diagonal hypothesis on $`\mathrm{mat}(g)`$ says at the finite places that simultaneously reindexing $`A`$ along $`e`$ yields $`A_1\oplus A_2`$. By definition, $`\Delta_{\mathrm{GL}}(C)=\chi_f(\det u_C)`$ for any finite index set $`I`$ and $`C\in\mathrm{GL}_I(\mathbb A_{E,f})`$, where $`\chi_f`$ is the [norm-normalized character of the finite ideles](../definitions/grh_chi_fin.md) and $`u_C`$ is the [chosen saturating matrix](../definitions/grh_saturating_elem.md) of $`C`$ relative to $`S_I=M_I(\widehat{\mathcal O}_E)`$.

We first show that $`\Delta_{\mathrm{GL}}(A)=\chi_f(\det u)`$ for any $`u\in\mathrm{GL}_n(\mathbb A_{E,f})`$ that [saturates](../definitions/grh_sat.md) $`A`$ relative to $`S_n`$. Since both $`u_A`$ and $`u`$ saturate $`A`$ relative to $`S_n`$, all four matrices $`u_A,Au_A,u,Au`$ lie in $`S_n`$, and there exist $`\ell_A,m_A,\ell,m\in S_n`$ with $`u_A^{-1}=\ell_A+m_A A`$ and $`u^{-1}=\ell+mA`$. Setting $`k=u_A^{-1}u\in\mathrm{GL}_n(\mathbb A_{E,f})`$, we obtain

```math
k=\ell_A u+m_A(Au)\in S_n
\qquad\text{and}\qquad
k^{-1}=u^{-1}u_A=\ell u_A+m(Au_A)\in S_n.
```

Because the determinant is a polynomial in the matrix entries with integer coefficients and is multiplicative, both $`\det k`$ and $`(\det k)^{-1}=\det(k^{-1})`$ belong to $`\widehat{\mathcal O}_E`$, so $`\det k\in\widehat{\mathcal O}_E^\times`$. Extending $`\det k`$ by $`1`$ at every infinite place yields the idele $`\widetilde{\det k}=(1,\det k)`$ whose finite part lies in $`\widehat{\mathcal O}_E^\times`$. By the defining property of the splitting character $`\upsilon`$ in the Weil datum, $`\upsilon(\widetilde{\det k})=\prod_{w\mid\infty}1/|1|=1`$; moreover, $`(\det k)_w\in\mathcal O_{E_w}^\times`$ has local norm $`1`$ at every finite place $`w`$, so $`|\widetilde{\det k}|_{\mathbb A_E}=1`$ and hence $`\chi_f(\det k)=1`$. By multiplicativity of $`\det`$ and $`\chi_f`$,

```math
\chi_f(\det u)=\chi_f\bigl(\det(u_A k)\bigr)=\chi_f(\det u_A)\,\chi_f(\det k)=\chi_f(\det u_A)=\Delta_{\mathrm{GL}}(A).
```

Now let $`u_1\in\mathrm{GL}_{n_1}(\mathbb A_{E,f})`$ and $`u_2\in\mathrm{GL}_{n_2}(\mathbb A_{E,f})`$ be the chosen saturating matrices of $`A_1`$ and $`A_2`$, with $`\ell_i,m_i\in S_{n_i}`$ such that $`u_i^{-1}=\ell_i+m_i A_i`$ for $`i=1,2`$. Set $`B=u_1\oplus u_2\in\mathrm{GL}_{n_1\sqcup n_2}(\mathbb A_{E,f})`$ (with inverse $`B^{-1}=u_1^{-1}\oplus u_2^{-1}`$), and define $`u\in\mathrm{GL}_n(\mathbb A_{E,f})`$ by transporting $`B`$ along $`e`$, namely $`u_{i,j}=B_{e^{-1}(i),e^{-1}(j)}`$ for $`i,j\in n`$. Simultaneous reindexing of rows and columns by $`e^{-1}`$ is a ring isomorphism $`M_{n_1\sqcup n_2}(\mathbb A_{E,f})\xrightarrow{\sim} M_n(\mathbb A_{E,f})`$ that maps $`S_{n_1\sqcup n_2}`$ onto $`S_n`$, sends $`A_1\oplus A_2`$ to $`A`$, and preserves determinants. Since $`B=u_1\oplus u_2`$ and $`(A_1\oplus A_2)B=(A_1 u_1)\oplus(A_2 u_2)`$ lie in $`S_{n_1\sqcup n_2}`$, transporting along $`e`$ gives $`u,Au\in S_n`$. Likewise, letting $`L,M\in S_n`$ be the transports along $`e`$ of $`\ell_1\oplus\ell_2`$ and $`m_1\oplus m_2`$, transporting the blockwise identity

```math
B^{-1}=u_1^{-1}\oplus u_2^{-1}
=(\ell_1\oplus\ell_2)+(m_1\oplus m_2)(A_1\oplus A_2)
```

yields $`u^{-1}=L+MA`$. Hence $`u`$ saturates $`A`$ relative to $`S_n`$. Moreover, $`\det u=\det B=\det u_1\det u_2`$, so applying the invariance property proved above and the multiplicativity of $`\chi_f`$ gives

```math
\Delta_{\mathrm{GL}}(A)=\chi_f(\det u)=\chi_f(\det u_1\det u_2)=\chi_f(\det u_1)\chi_f(\det u_2)=\Delta_{\mathrm{GL}}(A_1)\Delta_{\mathrm{GL}}(A_2).
```

Multiplying the archimedean and finite identities yields $`\Delta_{\mathbb A}(g)=\Delta_{\mathbb A}(g_1)\Delta_{\mathbb A}(g_2)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/DataProduct.lean#L109-L113)

```lean
/-- The multiplier Δ is multiplicative on blocks: if the coordinates split compatibly with the
signs and g is block diagonal with blocks g₁, g₂ in the adelic unitary groups of the parts,
then Δ(g) = Δ(g₁)Δ(g₂). -/
lemma weilMultiplier_fromBlocks : weilMultiplier g = weilMultiplier g₁ * weilMultiplier g₂ := by
  erw [mul_mul_mul_comm, ← Finset.prod_mul_distrib, ← glMultiplier_fromBlocks _ _ e.symm]
  simp [weilMultiplier, realMultiplier, ← principalMinor_submatrix e,
    ← map_mul]; congr!; convert principalMinor_fromBlocks <;> try infer_instance
  repeat simp_all [← ext_iff, Prod.ext_iff, _root_.funext_iff, reindex_equiv e]
```
