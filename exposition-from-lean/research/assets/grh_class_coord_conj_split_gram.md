---
type: lemma
title: "The class coordinate matrix pulls back the lattice Gram matrix to the rational Gram matrix"
status: draft
source:
  kind: note
depends_on: [grh_gram_bessel_lattice_basis]
uses_definitions: [grh_class_coord, grh_lat_middle, grh_rat_middle, grh_to_bessel_h, grh_filling_2, grh_filling_classes, grh_lat_basis, grh_bessel_lattice_basis, grh_filling_class_basis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.classCoord_conj_splitGram"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "255-257"
  statement_hash: "c601dbc730af"
  proof_hash: "3147868af648"
---

## Statement

Let $`\mathfrak{s}=(\rho,\kappa,k_0)`$ be a shape, with $`\rho\in\mathbb N`$, $`\kappa`$ a finite index set and $`k_0\in\kappa`$. Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Fix a [filling datum](../definitions/grh_filling_2.md) $`S`$ for $`E`$ and $`\mathfrak{s}`$, and a class $`c\in \mathcal C_S`$. Write $`A=\mathbb A_{E,f}`$ for the finite adele ring with its involution induced by CM conjugation, and let $`N`$ be the image in $`A`$ of the prime $`N`$ of $`S`$. Write $`M^*`$ for conjugate transpose.

The [class set](../definitions/grh_filling_classes.md) is $`\mathcal C_S=\Gamma_f\backslash G_f/K_c`$, where $`G_f=\{g\in\mathrm{GL}_\kappa(A):g^*g=I_\kappa\}`$, $`\Gamma_f`$ is the finite adelic image of the unitary group of the identity form over $`E`$, and $`K_c`$ is the column level of $`S`$. Let $`\tilde c`$ be the chosen representative of $`c`$ in $`G_f`$. On the ordered index blocks $`\{0,\ldots,\rho-1\},\kappa,\{z\},\{0,\ldots,\rho-1\}`$, put $`H=\mathrm{diag}(I_\rho,\tilde c,1,I_\rho)`$ and let $`B=B^{\mathrm{lat}}=B^{\mathrm{lat}}(\bar\pi)`$ be the [lattice basis matrix](../definitions/grh_lat_basis.md) of $`S`$, the [Bessel lattice basis matrix](../definitions/grh_bessel_lattice_basis.md) for the conjugate generator $`\bar\pi`$ of $`S`$. The [class coordinate matrix](../definitions/grh_class_coord.md) is $`C=B_c^{-1}=(HB)^{-1}`$.

For a matrix $`T`$ on $`\kappa\sqcup\{z\}`$, write
```math
J_T=\begin{pmatrix}0&0&I_\rho\\0&T&0\\I_\rho&0&0\end{pmatrix}.
```
Let $`D`$ be the diagonal matrix on $`\kappa`$ with entry $`0`$ at $`k_0`$ and entry $`1`$ elsewhere, and let $`e_{k_0}`$ be the corresponding standard coordinate column. Set
```math
J_{\mathrm{rat}}=J_{\mathrm{diag}(I_\kappa,-N)},\qquad
J_{\mathrm{lat}}=J_{T_{\mathrm{lat}}},\quad T_{\mathrm{lat}}=\begin{pmatrix}D&-e_{k_0}\\-e_{k_0}^{\mathsf T}&-N\end{pmatrix}.
```
Then, as matrices over $`A`$,
```math
C^*J_{\mathrm{lat}}C=J_{\mathrm{rat}}.
```

## Proof

The representative $`\tilde c`$ satisfies $`\tilde c^*\tilde c=I_\kappa`$ by its membership in $`G_f`$. The matrix $`H`$ is the image $`\iota_{\mathfrak s,N}(\tilde c)`$ of $`\tilde c`$ under the [block-diagonal embedding](../definitions/grh_to_bessel_h.md) with parameter $`N`$. Its action on the $`\kappa`$ block preserves the identity form there. It fixes the $`z`$ block and both hyperbolic blocks, and the rational Gram matrix has zero entries between the $`\kappa`$ block and all other blocks. Thus $`H^*J_{\mathrm{rat}}H=J_{\mathrm{rat}}`$.

Let $`p`$ be the underlying adele of the unit $`\bar\pi`$. The filling data require $`p\,p^*=N`$. Apply [the Gram matrix identity in the Bessel lattice basis](grh_gram_bessel_lattice_basis.md) over $`A`$ to this unit and to $`N`$. Its basis matrix is $`B`$, and the split extensions of its source and target middle forms are $`J_{\mathrm{rat}}`$ and $`J_{\mathrm{lat}}`$, respectively. Hence $`B^*J_{\mathrm{rat}}B=J_{\mathrm{lat}}`$.

By the definition of the [class basis matrix](../definitions/grh_filling_class_basis.md), it is $`M=B_c=HB`$. Conjugate transpose reverses multiplication, so associativity gives the identity of the Gram matrix identity for a product:
```math
M^*J_{\mathrm{rat}}M=B^*(H^*J_{\mathrm{rat}}H)B=B^*J_{\mathrm{rat}}B=J_{\mathrm{lat}}.
```
The factors $`H`$ and $`B`$ are invertible, and by definition $`C=M^{-1}`$. Substituting the preceding identity and using $`MC=I`$ gives the inverse change of basis of the preservation of Gram relations under inversion:
```math
C^*J_{\mathrm{lat}}C=C^*M^*J_{\mathrm{rat}}MC=(MC)^*J_{\mathrm{rat}}(MC)=J_{\mathrm{rat}}.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L255-L257)

```lean
lemma classCoord_conj_splitGram c : (S.classCoord c)ᴴ * (S.latMiddle _).splitGram * S.classCoord c =
  (S.ratMiddle _).splitGram := gram_inv_of_gram_eq
  (gram_mul_of_gram_eq (toBesselH _ _ _).2 (gram_besselLatticeBasis _ _ S.piBar_mul_star))
```
