---
type: definition
title: "The adelic Levi homomorphism associated with a splitting"
status: draft
depends_on: [grh_a, grh_g_of_mat]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.Splitting.levi"
  module: "Lib.Weil.MixedModel.ZeroTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTerm.lean"
  lines: "173-176"
  statement_hash: "8c6e29557e01"
  proof_hash: "505a7de8b789"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Write $`A=\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$ for the [ring of adeles with complex infinite components](grh_a.md), and write $`B_A`$ for the entrywise image of a matrix $`B`$ under the diagonal embedding $`E\to A`$ determined by these choices. The superscript $`H`$ denotes conjugate transpose, using CM conjugation over $`E`$, complex conjugation at the infinite places, and the involution induced by CM conjugation on the finite adeles.

Let $`n,n_0,p`$ be finite index sets and let $`s\colon n\to\mathbb Z^\times`$ and $`s_0\colon n_0\to\mathbb Z^\times`$ be sign functions. Write $`J_{s,\mathbb A}`$ and $`J_{s_0,\mathbb A}`$ for the adelic standard forms, with diagonal entries given by the respective signs at each infinite place and with identity matrix at the finite adeles. Write $`G(E,s)`$ and $`G(E,s_0)`$ for the corresponding adelic unitary groups. In adelic matrix coordinates, $`G(E,s)`$ consists of the invertible matrices $`u`$ satisfying $`u^HJ_{s,\mathbb A} u=J_{s,\mathbb A}`$, and likewise for $`s_0`$.

Take spaces $`V=(J,x)`$ and $`V_0=(J_0,x_0)`$, with $`J\in\mathrm{Mat}_{n\times n}(E)`$, $`J_0\in\mathrm{Mat}_{n_0\times n_0}(E)`$, $`x\in\mathrm{GL}_n(A)`$, and $`x_0\in\mathrm{GL}_{n_0}(A)`$. Their defining identities are $`x^H J_A x=J_{s,\mathbb A}`$ and $`x_0^H(J_0)_A x_0=J_{s_0,\mathbb A}`$. Fix a splitting $`D`$ of $`V`$ over $`V_0`$ indexed by $`p`$. Its matrices $`k,l\in\mathrm{Mat}_{n\times p}(E)`$ and $`i\in\mathrm{Mat}_{n\times n_0}(E)`$ satisfy
```math
k^HJk=l^HJl=0,\qquad l^HJk=I_p,\qquad i^HJi=J_0,\qquad i^HJk=i^HJl=0,\qquad |n|=|n_0|+2|p|.
```
Set
```math
\tilde k=x^{-1}k_A,\qquad \tilde\iota=x^{-1}i_Ax_0,\qquad \tilde\ell=x^{-1}l_A,
```
and define the coordinate matrices by
```math
C_k=\tilde\ell^HJ_{s,\mathbb A},\qquad C_i=J_{s_0,\mathbb A}\tilde\iota^HJ_{s,\mathbb A},\qquad C_l=\tilde k^HJ_{s,\mathbb A}.
```
We write $`m_D`$ for the Levi homomorphism of $`D`$, the unital multiplicative map
```math
m_D\colon \mathrm{GL}_p(A)\times G(E,s_0)\longrightarrow G(E,s)
```
whose value at $`(a,g_0)`$ is the element with adelic matrix
```math
M=\tilde k a C_k+\tilde\iota\,\mathrm{mat}(g_0)\,C_i+\tilde\ell(a^{-1})^H C_l.
```
Here $`a`$ denotes its underlying matrix, $`a^{-1}`$ is its inverse in $`\mathrm{GL}_p(A)`$, and $`\mathrm{mat}(g_0)`$ is the adelic matrix of $`g_0`$. The value is the [element](grh_g_of_mat.md) of $`G(E,s)`$ with matrix $`M`$, which requires $`M^HJ_{s,\mathbb A} M=J_{s,\mathbb A}`$. The homomorphism satisfies the identity law $`m_D(I_p,1)=1`$ and the multiplication law $`m_D(aa',g_0g_0')=m_D(a,g_0)\,m_D(a',g_0')`$ for all pairs in the domain.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/ZeroTerm.lean#L173-L176)

```lean
/-- The homomorphism GL_p(𝔸) × G(V₀) → G(V) sending (m, g₀) to the element with k ↦ km, ι ↦ ιg₀,
l ↦ l m*⁻¹. -/
@[local simp] def levi : GL p (𝔸 E) × G E s₀ →* G E s := .mk' (fun x ↦
  ofMat (D.kAdelic * x.1.1 * D.kCoord + D.iAdelic * x.2.mat * D.iCoord + D.lAdelic * x.1⁻¹.1ᴴ *
  D.lCoord) (by simp [← Matrix.mul_assoc]; simp [↓mat_preserves_stdForm,
  eq_sub_of_add_eq' D.sum_frame_mul_coord_eq_one])) fun _ _ ↦ ext_mat (by simp)
```
