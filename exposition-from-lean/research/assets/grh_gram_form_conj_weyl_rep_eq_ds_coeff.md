---
type: lemma
title: "Highest-vector coefficient of the conjugate Weyl representation on a product of unitary groups"
status: draft
source:
  kind: note
depends_on: [grh_gram_form_apply, grh_star_highest_vector, grh_conj_weight_minors, grh_weight_minors_transpose, grh_ds_coeff_of_mem_max_compact_u, grh_has_gap, grh_lowest_k_type_eq, grh_weyl_rep_coeff_eq_prod_weight_minors]
uses_definitions: [grh_gram_form, grh_highest_vector, grh_conj_weyl_rep, grh_ds_coeff, grh_diagram_weight, grh_lowest_k_type, grh_weight_minors, grh_conj_weyl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsHCParam.gramForm_conjWeylRep_eq_dsCoeff"
  module: "Lib.Adelic.CuspForms.WeightParameter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/WeightParameter.lean"
  lines: "61-66"
  statement_hash: "3049b9f8d358"
  proof_hash: "f77fd9a5b76d"
---

## Statement

Let $`\Phi`$ and $`n`$ be finite index sets, put $`N=|n|`$, and let $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$, $`e\colon\Phi\to\mathbb Z`$, and $`l\colon\Phi\to(n\to\mathbb Z)`$. Write $`l_w=l(w)`$ and $`e_w=e(w)`$. Assume that for every $`w\in\Phi`$, the map $`l_w`$ is injective and for every $`i\in n`$ there is a natural number $`p< N`$ with
```math
l_w(i)=2\left(e_w+\sum_{p< a< N}\kappa_w(a)\right)+N-1-2p.
```
Let $`U(n)=\{g\in\mathrm{GL}_n(\mathbb C):g^*g=I\}`$, where matrices are indexed by $`n`$. Let $`\overline\rho_{\kappa,e}`$ be the [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md) of $`\prod_{w\in\Phi}U(n)`$ with all signs positive, which acts by the Weyl representation matrix evaluated at the entrywise conjugates of the input matrices. Let $`v^+_{\kappa,l}`$ be the [highest vector](../definitions/grh_highest_vector.md), the Weyl evaluation vector at the array whose entry in row $`(w,i)`$ and column $`a\in\mathbb N`$ is $`1`$ if $`a=\#\{j\in n:l_w(j)>l_w(i)\}`$ and $`0`$ otherwise. Let $`\langle\xi,\eta\rangle_{G_{n,\kappa}}=\xi^*G_{n,\kappa}\eta`$ be the [Gram form on Weyl coordinates](../definitions/grh_gram_form.md), with $`G_{n,\kappa}`$ the integer Weyl Gram matrix viewed over $`\mathbb C`$. For the all-positive-sign parameter $`l_w`$, write $`\psi_{l_w}`$ for the [normalized Flensted–Jensen coefficient](../definitions/grh_ds_coeff.md), evaluated on the underlying complex matrix. Then for every $`x=(x_w)_{w\in\Phi}\in\prod_{w\in\Phi}U(n)`$,
```math
\langle v^+_{\kappa,l},\overline\rho_{\kappa,e}(x)v^+_{\kappa,l}\rangle_{G_{n,\kappa}}=\prod_{w\in\Phi}\overline{\psi_{l_w}(x_w)}.
```

## Proof

Fix $`x`$ in the indicated product. By injectivity of $`l_w`$ and the decreasing ranks of an injective integer-valued function, for each $`w`$ there is a bijection $`p_w\colon n\to\{0,\ldots,N-1\}`$ with $`p_w(i)=\#\{j\in n:l_w(j)>l_w(i)\}`$. Thus the permutation array determined by the $`p_w`$ is exactly the array defining $`v^+_{\kappa,l}`$, so the evaluation vector in the [Weyl representation coefficient at permutation arrays as a product of weight minors](grh_weyl_rep_coeff_eq_prod_weight_minors.md) for this family of bijections is $`v^+_{\kappa,l}`$. Set
```math
\lambda_w(i)=e_w+\sum_{p_w(i)< a< N}\kappa_w(a).
```
This is the weight in the $`w`$-factor of that lemma, by the formula for the [diagram weight](../definitions/grh_diagram_weight.md) $`\lambda_{N,\kappa}`$. The [lowest](grh_lowest_k_type_eq.md) $`K`$-type of a doubled Harish–Chandra parameter with all signs $`+1`$ gives $`\lambda_w=\Lambda(l_w)`$ pointwise, where $`\Lambda(l_w)`$ is the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type of $`l_w`$.

Write $`m_\lambda(g)`$ for the [weight minor](../definitions/grh_weight_minors.md) at an integral weight $`\lambda`$ and an invertible matrix $`g`$. It is the product over $`t\in\mathbb Z`$ of the principal minor on $`\{i:\lambda(i)\ge t\}`$ divided by $`\det g`$ for $`t\le 0`$ and by $`1`$ for $`t>0`$. Only finitely many factors differ from $`1`$. The [evaluation of the Gram form](grh_gram_form_apply.md) and the fact that [the highest vector is fixed by complex conjugation](grh_star_highest_vector.md) express $`\langle v^+_{\kappa,l},\overline\rho_{\kappa,e}(x)v^+_{\kappa,l}\rangle_{G_{n,\kappa}}`$ as the ordinary dot product of $`v^+_{\kappa,l}`$ with $`G_{n,\kappa}\overline\rho_{\kappa,e}(x)v^+_{\kappa,l}`$. By the definitions of $`\overline\rho_{\kappa,e}`$ and of [its matrix in the Weyl basis](../definitions/grh_conj_weyl_matrix.md), the action in this dot product is by the Weyl matrix at the family $`(\overline{x_w})_w`$, where the bar denotes entrywise conjugation. Each conjugate matrix is invertible. Applying the product formula for Weyl representation coefficients to this family and the bijections $`p_w`$ yields
```math
\langle v^+_{\kappa,l},\overline\rho_{\kappa,e}(x)v^+_{\kappa,l}\rangle_{G_{n,\kappa}}=\prod_{w\in\Phi}m_{\lambda_w}(\overline{x_w}).
```
For each factor, [complex conjugation of the weight minor](grh_conj_weight_minors.md) takes complex conjugation of the value to conjugate transposition of the input. Since $`x_w^*=(\overline{x_w})^{\mathsf T}`$, [invariance of the weight minor under transposition](grh_weight_minors_transpose.md) then gives
```math
\overline{m_{\lambda_w}(x_w)}=m_{\lambda_w}(x_w^*)=m_{\lambda_w}(\overline{x_w}).
```

For the all-positive sign vector $`\varepsilon`$ the sign matrix is $`I`$, so the maximal compact subgroup $`K_\varepsilon`$ is $`U(I)`$ itself and contains $`x_w`$. The hypothesis on $`l`$ gives the gap condition at $`0`$ for $`l_w`$, since [every real gap bound holds for all-positive Harish–Chandra parameters](grh_has_gap.md). Therefore [the discrete-series coefficient on the maximal compact subgroup](grh_ds_coeff_of_mem_max_compact_u.md) identifies $`\psi_{l_w}(x_w)`$ with $`m_{\Lambda(l_w)}(x_w)=m_{\lambda_w}(x_w)`$. Substituting in every factor proves the equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/WeightParameter.lean#L61-L66)

```lean
/-- If l is twice the Harish-Chandra parameter of (κ, e), the matrix coefficient ⟨v⁺, ρ(x)v⁺⟩ of
ρ = `conjWeylRep` on the product of compact groups U(n), at v⁺ = `highestVector`, is ∏_w conj
ψ_{l_w}(x_w), with ψ = `HCParam.dsCoeff`. -/
lemma IsHCParam.gramForm_conjWeylRep_eq_dsCoeff x : gramForm (highestVector κ l)
  (conjWeylRep κ e (s := 1) x (highestVector κ l)) = ∏ w, conj ((l w).dsCoeff (x w)) := by
  choose _ _ using (exists_equiv_decrPosition <| h · |>.1)
  simpa [↓gramForm_apply, ↓star_highestVector, highestVector, *, conjWeylRep,
    conj_weightMinors.trans weightMinors_transpose.symm, mem_maxCompactU, dsCoeff_of_mem_maxCompactU
    (h.hasGap _ 0), funext (h.lowestKType_eq _)] using! weylRep_coeff_eq_prod_weightMinors ..
```
