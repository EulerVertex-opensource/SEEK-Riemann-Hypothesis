---
type: lemma
title: "Complex conjugation of an algebraic-form coefficient in the definite case"
status: draft
source:
  kind: note
depends_on: [grh_weyl_gram_pos_def, grh_schur_conj_transpose_weyl_gram_schur]
uses_definitions: [grh_of_alg_form, grh_gram_form, grh_conj_weyl_rep, grh_highest_vector, grh_weyl_index, grh_alg_form, grh_weyl_gram_over, grh_weyl_rep, grh_schur_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.star_ofAlgForm"
  module: "Lib.Adelic.CuspForms.AlgebraicForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/AlgebraicForms.lean"
  lines: "49-51"
  statement_hash: "5c2d78b70c8b"
  proof_hash: "c9bcaabd0e0d"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Write $`\Phi`$ for its set of infinite places and let $`n`$ be a finite index set. Take $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$, $`e\colon\Phi\to\mathbb Z`$, $`l\colon\Phi\to(n\to\mathbb Z)`$, and $`s\colon n\to\mathbb Z^\times`$. Let $`W=\mathbb C^{I_{n,\kappa}}`$ be the coordinate space indexed by the [Weyl index set](../definitions/grh_weyl_index.md) $`I_{n,\kappa}`$ of chosen families of standard fillings. Write $`\langle\cdot,\cdot\rangle_{G_{n,\kappa}}`$ for the [Gram form](../definitions/grh_gram_form.md) on $`W`$, conjugate-linear in its first argument, and $`v_l=v^+_{\kappa,l}`$ for the [highest weight coordinate vector](../definitions/grh_highest_vector.md). Let $`\rho_s=\overline\rho_{\kappa,e}`$ be the [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md) of weight $`(\kappa,e)`$ on $`W`$ for the signs $`s`$.

Let $`\phi\in\mathcal A^{\mathrm{sm}}_{\kappa,e}(n)`$ be an [algebraic form](../definitions/grh_alg_form.md) on the standard Hermitian space $`I_n`$, viewed as a $`W`$-valued function on the finite adelic unitary group $`G_f(E,n)=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=I\}`$. Write $`F_\phi`$ for its [highest-vector coefficient](../definitions/grh_of_alg_form.md), a scalar function, formed with $`l`$ and $`s`$. Assume $`s`$ is the constant function $`1`$. Then for every $`x\in G_\infty(E,s)=\prod_{\tau\in\Phi}U(\mathrm{diag}(s))`$ and every $`g\in G_f(E,n)`$,

```math
\overline{F_\phi(x,g)}=\bigl\langle\phi(g),\rho_s(x)v_l\bigr\rangle_{G_{n,\kappa}}.
```

## Proof

By definition $`F_\phi(x,g)=\langle v_l,\rho_s(x^{-1})\phi(g)\rangle_{G_{n,\kappa}}`$, where $`\langle\xi,\eta\rangle_{G_{n,\kappa}}=\xi^*G_{n,\kappa}\eta`$ and $`G_{n,\kappa}`$ is the [Weyl Gram matrix](../definitions/grh_weyl_gram_over.md) over $`\mathbb C`$ for the constant family of finite row sets $`\tau\mapsto n`$ over the finite set $`\Phi`$ of infinite places of $`E`$. By [positive definiteness of the complex Weyl Gram matrix](grh_weyl_gram_pos_def.md), $`G_{n,\kappa}`$ is Hermitian, so $`\overline{(G_{n,\kappa})_{ij}}=(G_{n,\kappa})_{ji}`$ for all $`i,j\in I_{n,\kappa}`$. Hence for all $`\xi,\eta\in W`$,

```math
\overline{\langle\xi,\eta\rangle_{G_{n,\kappa}}}
=\sum_{i,j\in I_{n,\kappa}}\xi_i\,\overline{(G_{n,\kappa})_{ij}}\,\overline{\eta_j}
=\sum_{i,j\in I_{n,\kappa}}\overline{\eta_j}\,(G_{n,\kappa})_{ji}\,\xi_i
=\langle\eta,\xi\rangle_{G_{n,\kappa}}.
```

Applying this conjugate symmetry gives

```math
\overline{F_\phi(x,g)}=\bigl\langle\rho_s(x^{-1})\phi(g),v_l\bigr\rangle_{G_{n,\kappa}}.
```

Now use the hypothesis $`s=1`$, so $`\mathrm{diag}(s)=I_n`$ and every component $`x_\tau\in U(I_n)`$ satisfies $`x_\tau^*x_\tau=I_n`$. Set $`z_\tau=\overline{x_\tau}\in\mathrm{GL}_n(\mathbb C)`$ (entrywise complex conjugate) for each $`\tau\in\Phi`$, and write $`z=(z_\tau)_{\tau\in\Phi}`$. Applying entrywise complex conjugation to $`x_\tau^*x_\tau=I_n`$ gives $`z_\tau^*z_\tau=\overline{x_\tau^*}\,\overline{x_\tau}=\overline{x_\tau^*x_\tau}=I_n`$. Taking determinants yields $`\overline{\det(z_\tau)}\,\det(z_\tau)=\det(z_\tau^*)\det(z_\tau)=\det(z_\tau^*z_\tau)=1`$, so the scalar $`c=\prod_{\tau\in\Phi}\det(z_\tau)^{e_\tau}\in\mathbb C^\times`$ satisfies

```math
\overline{c}\,c=\prod_{\tau\in\Phi}\bigl(\overline{\det(z_\tau)}\,\det(z_\tau)\bigr)^{e_\tau}=1.
```

By the definitions of the [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md) and the [determinant-twisted Weyl representation](../definitions/grh_weyl_rep.md) $`\rho_{\kappa,e}`$, the operator $`\rho_s(x)`$ acts on $`W`$ as multiplication by the matrix $`c\,S_\kappa(z)`$, where $`S_\kappa(z)`$ is the [Schur matrix](../definitions/grh_schur_2.md) of $`z`$. Apply the [Weyl Gram identity for rectangular Schur matrices](grh_schur_conj_transpose_weyl_gram_schur.md) to the finite set $`\Phi`$, the equal constant row-set families $`n_\tau=n'_\tau=n`$, the multiplicity function $`\kappa`$, and the pair $`w=z`$: since $`|n_\tau|=|n'_\tau|`$ for every $`\tau\in\Phi`$, the inequality $`|n_\tau|\le|n'_\tau|`$ holds, the strict-betweenness vanishing condition is vacuous, and every determinant exponent $`d_\tau`$ is $`0`$. Because $`z_\tau^*z_\tau=I_n`$ for every $`\tau\in\Phi`$, the identity yields

```math
S_\kappa(z)^*\bigl(G_{n,\kappa}S_\kappa(z)\bigr)
=G_{n,\kappa}\,S_\kappa\bigl((I_n)_{\tau\in\Phi}\bigr).
```

Evaluating $`\rho_{\kappa,e}`$ at the identity tuple $`(I_n)_{\tau\in\Phi}`$ gives $`S_\kappa((I_n)_{\tau\in\Phi})=\rho_{\kappa,e}((I_n)_{\tau\in\Phi})=I`$, since $`\rho_{\kappa,e}`$ is a monoid homomorphism and $`\det(I_n)=1`$. Therefore $`S_\kappa(z)^*(G_{n,\kappa}S_\kappa(z))=G_{n,\kappa}`$. For all $`\xi,\eta\in W`$, it follows that

```math
\bigl\langle\rho_s(x)\xi,\rho_s(x)\eta\bigr\rangle_{G_{n,\kappa}}
=\bigl(c\,S_\kappa(z)\xi\bigr)^*G_{n,\kappa}\bigl(c\,S_\kappa(z)\eta\bigr)
=\overline{c}\,c\,\xi^*\bigl(S_\kappa(z)^*\bigl(G_{n,\kappa}S_\kappa(z)\bigr)\bigr)\eta
=\xi^*G_{n,\kappa}\eta
=\langle\xi,\eta\rangle_{G_{n,\kappa}}.
```

Applying this invariance to $`\xi=\rho_s(x^{-1})\phi(g)`$ and $`\eta=v_l`$, and using that $`\rho_s`$ is a monoid homomorphism so $`\rho_s(x)\rho_s(x^{-1})=\rho_s(xx^{-1})=\rho_s(1)=\mathrm{id}_W`$, gives

```math
\overline{F_\phi(x,g)}
=\bigl\langle\rho_s(x^{-1})\phi(g),v_l\bigr\rangle_{G_{n,\kappa}}
=\bigl\langle\rho_s(x)\rho_s(x^{-1})\phi(g),\rho_s(x)v_l\bigr\rangle_{G_{n,\kappa}}
=\bigl\langle\phi(g),\rho_s(x)v_l\bigr\rangle_{G_{n,\kappa}}.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/AlgebraicForms.lean#L49-L51)

```lean
lemma star_ofAlgForm (h : s = 1) x g : star (ofAlgForm l s φ (x, g)) = gramForm (φ.1 g)
    (conjWeylRep κ e x (highestVector κ l)) := by cases h; simp [← gramForm_conjWeylRep (e :=
  e) x⁻¹ (φ.1 _), conj_gramForm]
```
