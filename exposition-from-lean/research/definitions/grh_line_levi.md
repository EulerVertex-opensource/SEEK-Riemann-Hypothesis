---
type: definition
title: "Adelic Levi homomorphism for an isotropic line"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "lineLevi"
  module: "Lib.ClassField.HeckeCharacter.LineParabolic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LineParabolic.lean"
  lines: "184-185"
  statement_hash: "70a4c7b4f07c"
  proof_hash: "a3a752bcc2e9"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Write $`\mathbb A_{E,f}`$ for its ring of finite adeles and $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times \mathbb A_{E,f}`$ for its adele ring. Use the involution given by complex conjugation at infinity and induced by CM conjugation on $`\mathbb A_{E,f}`$. Write $`M^*`$ for conjugate transpose and $`M_{\mathbb A}`$ for the entrywise image of a matrix over $`E`$ under the diagonal embedding into $`\mathbb A_E`$, using the chosen embeddings at infinity.

Let $`n,m`$ be finite index sets and let $`s:n\to\mathbb Z^\times`$ and $`t:m\to\mathbb Z^\times`$ be sign vectors. For a sign vector $`u`$ on an index set $`q`$, write $`\epsilon_u`$ for the adelic diagonal matrix with components $`\mathrm{diag}(u)`$ at every infinite place and $`I_q`$ on the finite adeles. Let $`G(E,u)`$ be the product of one copy of $`U(\mathrm{diag}(u))`$ over $`\mathbb C`$ for each infinite place and $`U(I_q)`$ over $`\mathbb A_{E,f}`$, where $`U(H)`$ consists of the invertible matrices $`b`$ satisfying $`b^*Hb=H`$. Write $`[g]`$ for the adelic matrix of an element of this product.

Let $`V=(J,x)`$ and $`V'=(J',x')`$ be the spaces indexed by $`(n,s)`$ and $`(m,t)`$, respectively. Here $`J`$ and $`J'`$ are square matrices over $`E`$ of the indicated sizes, $`x\in\mathrm{GL}_n(\mathbb A_E)`$ and $`x'\in\mathrm{GL}_m(\mathbb A_E)`$, and $`x^*J_{\mathbb A}x=\epsilon_s`$ and $`(x')^*J'_{\mathbb A}x'=\epsilon_t`$. Fix a splitting $`D`$ of $`V'`$ over $`V`$ with a singleton hyperbolic index set. Its data are columns $`k,l\in E^{m\times 1}`$ and a matrix $`i\in E^{m\times n}`$ satisfying

```math
k^*J'k=l^*J'l=0,\qquad l^*J'k=1,\qquad i^*J'i=J,\qquad i^*J'k=i^*J'l=0,\qquad |m|=|n|+2.
```

In standard adelic coordinates set $`K=(x')^{-1}k_{\mathbb A}`$, $`L=(x')^{-1}l_{\mathbb A}`$, and $`B=(x')^{-1}i_{\mathbb A}x`$. The coordinate maps for the three summands are $`C_K=L^*\epsilon_t`$, $`C_B=\epsilon_s B^*\epsilon_t`$, and $`C_L=K^*\epsilon_t`$.

We write $`\mathsf m_D:\mathbb A_E^\times\times G(E,s)\to G(E,t)`$ for the homomorphism that sends $`(a,g)`$ to the element with adelic matrix

```math
K(a^{-1}I_1)C_K+B[g]C_B+L(a^*I_1)C_L.
```

Equivalently, it applies $`D`$'s Levi homomorphism to $`(a^{-1}I_1,g)`$, viewing the inverse idele as a scalar matrix on the singleton index set. The resulting element acts by $`a^{-1}`$ on the line spanned by $`K`$, by $`g`$ on the summand embedded by $`B`$, and by the conjugate idele $`a^*`$ on the line spanned by $`L`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LineParabolic.lean#L184-L185)

```lean
/-- The homomorphism from ideles × U(V)(𝔸) to the Levi subgroup sending (a,g) to the element
acting by a⁻¹ on the line k and by g on V. -/
def lineLevi :=
  D.levi.comp (((Matrix.GeneralLinearGroup.scalar _).comp invMonoidHom).prodMap (.id _))
```
