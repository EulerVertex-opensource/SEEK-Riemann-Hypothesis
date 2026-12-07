---
type: definition
title: "Linear isometric equivalence of forms on a Hermitian space and its opposite"
status: draft
depends_on: [grh_space_form, grh_type_kernel, grh_space_neg, grh_g_neg, grh_weil_data, grh_std_form_2, grh_norm_neg_one_idele, grh_ds_kernel, grh_space_quot_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "formNegEquiv"
  module: "New.Exchange.TriangleArrows"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/TriangleArrows.lean"
  lines: "27-30"
  statement_hash: "5cc446dd8529"
  proof_hash: "c8228244b426"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`N`$ be a finite index set, let $`s:N\to\mathbb Z^\times`$ be a sign vector, and let $`S=(J,x)`$ be a pointed Hermitian space of signs $`s`$. Thus $`J`$ is an $`N\times N`$ matrix over $`E`$, and $`x`$ is an invertible adelic matrix satisfying $`x^*Jx=J_{s,\mathbb A}`$, the [standard adelic sign form](grh_std_form_2.md), after embedding $`J`$ in the adeles. The standard Gram matrix is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. For any $`l:V_E^\infty\to(N\to\mathbb Z)`$, let $`S^-=(-J,\varepsilon_{\mathbb A}x)`$ be the [negation](grh_space_neg.md) of $`S`$, where $`\varepsilon_{\mathbb A}=(1,\varepsilon)`$ is the [chosen idele of norm](grh_norm_neg_one_idele.md) $`-1`$, a scalar idele equal to $`1`$ at the infinite places and with finite part $`\varepsilon`$ satisfying $`\bar\varepsilon\varepsilon=-1`$.

For $`t=s`$ or $`t=-s`$, write $`G_t=\bigl(\prod_w U(\mathrm{diag}(t))\bigr)\times G_f`$, where $`w`$ runs over the infinite places and $`G_f`$ is the unitary group of the identity matrix over the finite adeles. Let $`e_{l,t}`$ be the [type kernel](grh_type_kernel.md), so $`e_{l,t}(u)=\prod_w e_{\lambda_w}(u_w)`$ with $`l(w)=2\lambda_w`$, using the [discrete-series kernel](grh_ds_kernel.md) $`e_{\lambda_w}`$ on the group with signs $`t`$. For a pointed space $`V`$ of signs $`t`$, the space $`\mathcal A(V,e_{l,t})`$ of [automorphic forms of type](grh_space_form.md) $`e_{l,t}`$ consists of the continuous bounded functions $`F:G_t\to\mathbb C`$ that are left invariant under $`\Gamma_V`$ and right invariant under some open subgroup of $`G_f`$. If $`e_{l,t}`$ is integrable for the archimedean Haar measure used in the right convolution $`R_\infty`$, these functions must also satisfy

```math
\int e_{l,t}(u)F\bigl(g(u,1)\bigr)\,du=F(g)\qquad(g\in G_t).
```

The vector space operations are pointwise. The inner product is the Petersson pairing, obtained by integrating the pointwise complex inner product against the [quotient measure](grh_space_quot_measure.md) $`d\mu_V`$ on $`G_t`$.

Let $`\iota:G_s\to G_{-s}`$, $`g\mapsto g^-`$, be the [identification under reversal of all signs](grh_g_neg.md). It keeps the same matrices at all places because $`U(\mathrm{diag}(s))=U(\mathrm{diag}(-s))`$, and the finite factor is unchanged. We write $`F\mapsto F^-`$ for the complex-linear isometric equivalence

```math
\mathcal A(S,e_{l,s})\longrightarrow \mathcal A(S^-,e_{l,-s}),
\qquad F\longmapsto F^-=\bigl[h\longmapsto F(\iota^{-1}(h))\bigr].
```

Its inverse sends a form $`H`$ on $`S^-`$ to $`g\mapsto H(\iota(g))`$. Indeed, replacing $`J`$ by $`-J`$ leaves its rational unitary group unchanged, and replacing $`x`$ by $`\varepsilon_{\mathbb A}x`$ leaves conjugation by $`x`$ unchanged because $`\varepsilon_{\mathbb A}`$ is scalar. Thus $`\iota`$ identifies $`\Gamma_S`$ with $`\Gamma_{S^-}`$. The form-membership equivalence in [automorphic forms and quotient integrals under reversal of signs](../assets/grh_is_form_neg_iff_and_integral_neg.md) then restricts pullback along $`\iota`$ to a bijection of the form spaces. This pullback is complex-linear by pointwise operations. Applying the integral identity in the same result to the pointwise inner product of two target forms gives preservation of the Petersson pairing under pullback. A linear equivalence preserving inner products is a linear isometry, and the definition takes the inverse of this pullback.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/TriangleArrows.lean#L27-L30)

```lean
/-- The linear isometry from forms of parameter l on S to forms of parameter l on the opposite
space, by the identification of the two unitary groups. -/
def formNegEquiv l : S.Form (typeKernel l s) ≃ₗᵢ[ℂ] S.neg.Form (typeKernel l _) := .symm
  (LinearEquiv.isometryOfInner
  (.ofEq _ _ (.symm (SetLike.ext ((isForm_neg_iff_and_integral_neg S _).1 _))) ≪≫ₗ .ofSubmodule'
  (.funCongrLeft ℂ ℂ G.neg.1) _) fun _ _ ↦ .symm ((isForm_neg_iff_and_integral_neg S _).2 _))
```
