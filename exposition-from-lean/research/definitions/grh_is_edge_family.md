---
type: definition
title: "Edge families with common archimedean weights and matching tame parts"
status: draft
depends_on: [grh_is_conj_kernel_pair, grh_is_edge_2, grh_real_pair_weil, grh_poly_vector, grh_weil_data, grh_real_weil, grh_real_inner, grh_theta_kernel, grh_integrated, grh_space_is_form, grh_space_lift]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsEdgeFamily"
  module: "Lib.SiegelWeil.RallisInner.SharpData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/RallisInner/SharpData.lean"
  lines: "389-391"
  statement_hash: "d9b08697c539"
  proof_hash: "70e9926f9ceb"
uses_definitions: [grh_is_half_edge, grh_space_2, grh_formalization_conventions]
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n'`$ be finite index sets with sign functions $`s:n\to\{\pm1\}`$ and $`s':n'\to\{\pm1\}`$. Write $`G_s=\prod_{w\mid\infty}U(\mathrm{diag}s)`$ and define $`G_{s'}`$ in the same way, with the unitary groups taken over $`\mathbb C`$. Let $`I`$ be any index set. For each $`i\in I`$ and each finite index set $`J`$, let $`a(i,J)`$ be a continuous circle-valued character of the norm-one adeles of $`E`$, trivial on the diagonally embedded norm-one elements of $`E`$. Take Boolean-indexed functions $`k_d:G_s\to\mathbb C`$ and $`k'_d:G_{s'}\to\mathbb C`$. Fix a Boolean $`d`$ and a complex polynomial $`\Phi`$ in variables indexed by $`(w,r,c)\in V_E^\infty\times(n'\times n)`$.

We say that $`(a,k,k',d,\Phi)`$ is an edge family when all three conditions below hold.

1. $`k`$ is a [conjugate kernel pair](grh_is_conj_kernel_pair.md): for every Boolean $`b`$, $`k_b`$ is a cusp kernel of order zero and $`k_{\neg b}=\overline{k_b}`$ pointwise.
2. $`k'`$ is a conjugate kernel pair: for every Boolean $`b`$, $`k'_b`$ is a cusp kernel of order zero and $`k'_{\neg b}=\overline{k'_b}`$ pointwise.
3. There exist two integer-valued functions $`\gamma,\gamma'`$ on $`V_E^\infty`$, and then a family $`\psi=(\psi_{i,w})_{i\in I,\,w\text{ finite}}`$, where $`\psi_{i,w}`$ is a multiplicative character of the residue field at $`w`$ with values in $`\mathbb C`$, satisfying the following conjunction. For every $`i`$, $`a(i,n)`$ has weight $`\gamma`$ and tame part $`\psi_i`$. For every $`i`$, $`a(i,n')`$ has weight $`\gamma'`$ and the same tame part $`\psi_i`$. Finally, $`v(\Phi)`$ is an [edge](grh_is_edge_2.md) for $`\omega^\infty_{\gamma,\gamma'}`$ from $`k_d`$ to $`k'_d`$.

Here a cusp kernel of order zero is an idempotent kernel $`e`$ such that $`x\mapsto |e(x)|\prod_{w\mid\infty}\|x_w\|_{\mathrm{op}}`$ is integrable, $`|e|`$ is bounded, and some continuous compactly supported function $`\alpha`$ on the same group satisfies $`\int \alpha(x)e(x^{-1}y)\,dx=e(y)`$ for every $`y`$, using the measure fixed on the group. A character $`\mu`$ has weight $`\lambda`$ and tame part $`\psi_i`$ if only finitely many $`\psi_{i,w}`$ are nontrivial and, for every norm-one adele $`u`$ with integral finite part $`u_f`$,

```math
\mu(u)=\left(\prod_{w\mid\infty}u_w^{\lambda(w)}\right)\prod_{w\text{ finite}}\psi_{i,w}(u_f\bmod w),
```

where the finite-place product is the finite-support product.

The Fock space in condition 3 uses the sign $`\epsilon_{w,r,c}=s'(r)s(c)`$ on each coordinate. Its [polynomial vector](grh_poly_vector.md) is

```math
v(\Phi)(z)=\Phi(\zeta(z))\exp\!\left(-\tfrac12\sum_{w,r,c}|z_{w,r,c}|^2\right),\qquad
\zeta(z)_{w,r,c}=\begin{cases}\overline{z_{w,r,c}}&\epsilon_{w,r,c}=1,\\ z_{w,r,c}&\epsilon_{w,r,c}=-1.\end{cases}
```

The [determinant-twisted real Weil representation](grh_real_pair_weil.md) $`\omega^\infty_{\gamma,\gamma'}`$ at $`(x,y)\in G_s\times G_{s'}`$ is the [Fock-model Weil operator](grh_real_weil.md) $`\omega^\infty_\epsilon`$ for the block-diagonal action $`z_w\mapsto y_wz_wx_w^{-1}`$, multiplied by $`\prod_{w\mid\infty}(\det y_w)^{\gamma(w)}(\det x_w)^{-\gamma'(w)}`$.

Being an edge for $`\Omega`$ from $`e`$ to $`e'`$ means being a half-edge for $`\Omega`$ with those kernels and also a half-edge for $`(y,x)\mapsto\Omega(x,y)`$ with kernels $`\overline{e'},\overline e`$, using the same vector. A [half-edge](grh_is_half_edge.md) with vector $`p`$ has three conditions. Its source kernel $`e`$ is a cusp kernel of order zero. Its source coefficient satisfies

```math
\int \bigl\langle p,\Omega(x,1)p\bigr\rangle_{\mathcal F}\,\frac{\overline{e(x)}}{e(1)}\,dx\ne 0,
```

where $`\langle\cdot,\cdot\rangle_{\mathcal F}`$ is the [Fock inner product](grh_real_inner.md) and field division and Bochner integration use items 2 and 16 of the [total-function conventions](grh_formalization_conventions.md). Finally, for every polynomial Fock vector $`\phi`$ there exists a continuous compactly supported function $`\alpha`$ on the target archimedean group with the following property. Take any [Hermitian spaces with chosen adelic points](grh_space_2.md) $`V,S,T`$. In both orientations $`V`$ has data $`(E,n'\times n,(r,c)\mapsto s'(r)s(c))`$. The source $`S`$ and target $`T`$ have data $`(E,n,s)`$ and $`(E,n',s')`$, respectively, in the forward half-edge and $`(E,n',s')`$ and $`(E,n,s)`$, respectively, in the swapped half-edge. Take any complex-valued function $`u`$ on the full source adelic group, any $`f\in\mathcal S(V)`$ in the full adelic Heisenberg vacuum model of $`V`$, and any [theta kernel](grh_theta_kernel.md) $`K\in\mathcal K^{S,T}(\mathcal S(V))`$ with representation $`\omega_K`$. Assume the compatibility identity

```math
\omega_K\bigl((x,1),(y,1)\bigr)\bigl(I_V(q)f_0\bigr)
=I_V\bigl(\Omega(x,y)q\bigr)f_0
```

for all source and target archimedean elements $`x,y`$, all Fock vectors $`q`$, and every $`f_0\in\mathcal S(V)`$, where $`I_V`$ is the [integrated Heisenberg representation](grh_integrated.md). If $`u`$ is a [bounded automorphic form of type](grh_space_is_form.md) $`e`$ on $`S`$, that is $`u\in\mathcal A(S,e)`$, put $`F=\Theta_K(I_V(p)f,u)`$, the [theta lift](grh_space_lift.md). For every open subgroup $`H`$ of the target finite adelic group, if $`F(g(1,h))=F(g)`$ for every $`h\in H`$ and every target adelic element $`g`$, then $`F\in\mathcal A(T,e')`$. Under the compatibility and source-form assumptions alone, the following identity holds on the full target adelic group.

```math
\Theta_K(I_V(\phi)f,u)=R_\infty(\alpha)F,
```

where $`R_\infty(\alpha)`$ is the right convolution by $`\alpha`$ over the archimedean group.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/RallisInner/SharpData.lean#L389-L391)

```lean
/-- k, k′ are conjugate cuspidal pairs; a(i, n), a(i, n′) have weights γ, γ′ free of i and equal
tame parts; (k d, k′ d, v_Φ) is a `IsEdge` for `realPairWeil`. -/
def IsEdgeFamily d Φ := IsConjKernelPair k ∧ IsConjKernelPair k' ∧ ∃ γ γ', ∃ ψ : I → _,
  (∀ i, (a i n).HasWeight γ (ψ i)) ∧
  (∀ i, (a i n').HasWeight γ' (ψ i)) ∧ IsEdge (realPairWeil γ γ') (k d) (k' d) (polyVector _ Φ)
```
