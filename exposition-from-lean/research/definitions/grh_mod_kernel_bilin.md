---
type: definition
title: "Complex bilinear form of the theta kernel modulo a modulus"
status: draft
depends_on: [grh_mod_kernel, grh_weil_data, grh_space_2, grh_aut_char, grh_pair_weil, grh_mod_datum, grh_name, grh_vec_to_mat]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "modKernelBilin"
  module: "Lib.Weil.DualPair.TwoLineTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoLineTerms.lean"
  lines: "54-55"
  statement_hash: "750236b237e5"
  proof_hash: "30307e16349f"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place and with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n'`$ be finite index sets and let $`s\colon n\to\mathbb Z^\times`$ and $`s'\colon n'\to\mathbb Z^\times`$ be sign functions. Take [Hermitian spaces with a chosen adelic point](grh_space_2.md) $`S`$ for $`(E,n,s)`$ and $`T`$ for $`(E,n',s')`$. Such a space for $`(E,n,s)`$ consists of a matrix $`J`$ over $`E`$ indexed by $`n\times n`$ and an invertible adelic matrix $`x`$ with $`x^*J_{\mathbb A_E}x`$ equal to $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite places. The same convention applies to $`T`$ with $`n',s'`$.

Take $`a,b\in\widehat{[U(1)]}`$, the [continuous circle-valued characters of the norm-one adeles](grh_aut_char.md) that are trivial on the rational norm-one elements. Let $`\mathfrak m`$ be a nonzero ideal of $`\mathcal O_E`$ such that if a finite prime divides $`\mathfrak m`$, its conjugate does not. Fix $`g\in G(E,s)`$ and $`h\in G(E,s')`$. Here $`G(E,s)`$ is the product of the complex unitary groups of $`\mathrm{diag}(s)`$ at the infinite places and the group of invertible matrices $`u`$ over the finite adeles satisfying $`u^*u=1`$. The group $`G(E,s')`$ is defined using $`n',s'`$.

Write $`V_E^\infty`$ for the set of infinite places of $`E`$. Let $`A`$ be the complex vector space of all functions on the $`n'\times n`$ matrices over $`\mathcal O_E/\mathfrak m`$, with pointwise operations. Let $`\mathcal P=\mathbb C[X_{w,i,j}\mid (w,(i,j))\in V_E^\infty\times(n'\times n)]`$. We write $`B^{S,T}_{a,b,\mathfrak m;g,h}`$ for the complex bilinear form of the theta kernel modulo $`\mathfrak m`$, the complex-linear map
```math
B^{S,T}_{a,b,\mathfrak m;g,h}\colon A\longrightarrow\mathrm{Hom}_{\mathbb C}(\mathcal P,\mathbb C),
\qquad
B^{S,T}_{a,b,\mathfrak m;g,h}(\Psi)(P)=\theta^{S,T}_{a,b}[\Psi,P](g,h)
=\theta_{\mathrm{Hom}(S,T)}\!\left(\omega_{a,b}(g,h) f_{\Psi,P}\right).
```
Here $`\theta^{S,T}_{a,b}[\Psi,P]`$ is the [theta kernel for a residue-matrix function and a polynomial](grh_mod_kernel.md), $`\omega_{a,b}`$ is the [determinant-twisted Weil representation](grh_pair_weil.md), $`\theta_{\mathrm{Hom}(S,T)}`$ is the theta functional, and $`f_{\Psi,P}=v_P\otimes\Psi\otimes\varphi^\circ`$ is the [modulus datum](grh_mod_datum.md). Let $`D`$ be the set of finite places of $`E`$ dividing $`\mathfrak m`$, with conjugation closure $`D\cup\overline D`$. This datum is formed by letting the operator assigned by the [naming map](grh_name.md) for $`D`$ to the lift of $`\Psi\circ\mathrm{vec}^{-1}`$ at $`D`$—where $`\mathrm{vec}^{-1}`$ turns a function on index pairs into a [matrix](grh_vec_to_mat.md)—act on the full adelic vacuum, and then integrating the archimedean Heisenberg action against the Fock vector $`v_P`$. The finite Heisenberg translations and averaging of this naming operator are confined to $`D\cup\overline D`$, leaving the vacuum unchanged at all finite places outside $`D\cup\overline D`$. The Fock vector is
```math
v_P(x)=P(\zeta(x))\exp\!\left(-\tfrac12\sum_{(w,(i,j))\in V_E^\infty\times(n'\times n)}|x_{w,i,j}|^2\right),
```
where $`\zeta(x)_{w,i,j}=\overline{x_{w,i,j}}`$ when $`s'(i)s(j)=1`$ and $`\zeta(x)_{w,i,j}=x_{w,i,j}`$ when $`s'(i)s(j)=-1`$. The inner linear map preserves addition and complex scalar multiplication in $`P`$ for each $`\Psi`$. The outer linear map preserves addition and complex scalar multiplication in $`\Psi`$, with these operations on the inner maps taken pointwise.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoLineTerms.lean#L54-L55)

```lean
/-- The value θ^{S,T}_{a,b}[Ψ, P](g, h) of the theta kernel as a complex bilinear form in the
function Ψ modulo 𝔪 and the polynomial P. -/
def modKernelBilin g
  h := by apply LinearMap.mk₂ ℂ (modKernel S T a b 𝔪 · · g h) <;> simp [Pi.add_comp]
```
