---
type: lemma
title: "Gram form invariance after applying a complex ring endomorphism to weight coordinates"
status: draft
source:
  kind: note
depends_on: [grh_weyl_rep_map, grh_schur_conj_transpose_weyl_gram_schur, grh_schur_eq_of_expansion]
uses_definitions: [grh_gram_form, grh_std_space_2, grh_conj_weyl_rep, grh_weyl_index, grh_weight_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "gramForm_map_weightRep"
  module: "Lib.GLn.SchurModule.WeightRepBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/WeightRepBasic.lean"
  lines: "121-124"
  statement_hash: "ef367c29531b"
  proof_hash: "252667dc62b8"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding $`\Phi_\tau:E\to\mathbb C`$ inducing each infinite place $`\tau`$. Let $`P`$ be the set of infinite places of $`E`$ and let $`n`$ be a finite index set. Fix $`\kappa:P\to(\mathbb N\to\mathbb N)`$ and $`e:P\to\mathbb Z`$. Put $`I=I_{n,\kappa}`$, the [Weyl index set](../definitions/grh_weyl_index.md) of families that choose at each $`\tau`$ a filling from the selected standard tableau set with row set $`n`$, heights $`0\le h<|n|`$, and column multiplicities $`\kappa(\tau)(h)`$. On $`\mathbb C^I`$, let $`\langle\xi,\eta\rangle_{G_{n,\kappa}}=\xi^*G_{n,\kappa}\eta`$ be the [Gram form](../definitions/grh_gram_form.md), where $`G_{n,\kappa}`$ is the integer Weyl Gram matrix viewed over $`\mathbb C`$ and $`\xi^*`$ is the conjugate transpose.

Let $`\rho^{I_n}_{\kappa,e}`$ be the [weight representation](../definitions/grh_weight_rep.md) of the [standard definite space](../definitions/grh_std_space_2.md) $`I_n`$, whose form matrix and adelic point are both the identity. It acts on $`\mathbb C^I`$ through the [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md) $`\overline\rho_{\kappa,e}`$ at the infinite places. For every unital ring homomorphism $`\sigma:\mathbb C\to\mathbb C`$, every $`\gamma\in\mathrm{GL}_n(E)`$ satisfying $`\gamma^*\gamma=I_n`$ for the CM involution on $`E`$, and every $`u,v\in\mathbb C^I`$, one has
```math
\bigl\langle\sigma\circ(\rho^{I_n}_{\kappa,e}(\gamma)u),\,\sigma\circ(\rho^{I_n}_{\kappa,e}(\gamma)v)\bigr\rangle_{G_{n,\kappa}}
=\langle\sigma\circ u,\,\sigma\circ v\rangle_{G_{n,\kappa}}.
```

## Proof

For each $`\tau\in P`$, let $`A_\tau=(\Phi_\tau)_*(\gamma)`$ and $`X_\tau=(\sigma\circ\Phi_\tau)_*(\gamma)`$ be the entrywise images of $`\gamma`$ under $`\Phi_\tau`$ and $`\sigma\circ\Phi_\tau`$, respectively, where $`f_*`$ denotes entrywise application of a ring homomorphism $`f`$. Since $`E`$ is a CM field, every unital ring homomorphism $`E\to\mathbb C`$ intertwines the CM involution on $`E`$ with complex conjugation on $`\mathbb C`$. Applying this to $`\sigma\circ\Phi_\tau`$, the relation $`\gamma^*\gamma=I_n`$ yields
```math
X_\tau^*X_\tau=(\sigma\circ\Phi_\tau)_*(\gamma^*\gamma)=(\sigma\circ\Phi_\tau)_*(I_n)=I_n,
```
so $`X_\tau\in U(I_n)(\mathbb C)`$ for every $`\tau\in P`$. Moreover, writing $`\bar\gamma`$ for the entrywise CM conjugate of $`\gamma`$, the same intertwining property for both $`\Phi_\tau`$ and $`\sigma\circ\Phi_\tau`$ gives $`\overline{A_\tau}=(\Phi_\tau)_*(\bar\gamma)`$ and hence
```math
\sigma_*(\overline{A_\tau})=\sigma_*\bigl((\Phi_\tau)_*(\bar\gamma)\bigr)=(\sigma\circ\Phi_\tau)_*(\bar\gamma)=\overline{(\sigma\circ\Phi_\tau)_*(\gamma)}=\overline{X_\tau}.
```

Because the standard definite space $`I_n`$ has identity form matrix and identity adelic point, the infinite component at $`\tau`$ of the rational embedding of $`\gamma`$ is $`A_\tau`$, so $`\rho^{I_n}_{\kappa,e}(\gamma)w=\rho_{\kappa,e}(\overline A)w`$ for every $`w\in\mathbb C^I`$, where $`\overline A=(\overline{A_\tau})_{\tau\in P}`$ and $`\rho_{\kappa,e}`$ is the determinant-twisted Weyl representation. Since $`E`$ is a number field, $`P`$ is finite, and since $`\gamma\in\mathrm{GL}_n(E)`$ and $`\Phi_\tau`$ is a unital ring homomorphism, each $`A_\tau`$ and hence $`\overline{A_\tau}`$ lies in $`\mathrm{GL}_n(\mathbb C)`$. Applying [the Weyl coefficient-change lemma](grh_weyl_rep_map.md) with $`R=S=\mathbb C`$, $`f=\sigma`$, and $`g_\tau=\overline{A_\tau}`$, and using $`\sigma_*(\overline{A_\tau})=\overline{X_\tau}`$, we obtain
```math
\sigma_*\bigl(\rho_{\kappa,e}(\overline A)\bigr)=\rho_{\kappa,e}\bigl((\sigma_*(\overline{A_\tau}))_{\tau\in P}\bigr)=\rho_{\kappa,e}(\overline X),
```
where $`\overline X=(\overline{X_\tau})_{\tau\in P}`$. Since $`\sigma:\mathbb C\to\mathbb C`$ is a ring homomorphism, applying $`\sigma`$ coordinatewise to the finite sums in the matrix-vector product $`\rho_{\kappa,e}(\overline A)w`$ gives
```math
\sigma\circ\bigl(\rho^{I_n}_{\kappa,e}(\gamma)w\bigr)=\sigma_*\bigl(\rho_{\kappa,e}(\overline A)\bigr)(\sigma\circ w)=\rho_{\kappa,e}(\overline X)(\sigma\circ w)=\overline\rho_{\kappa,e}(X)(\sigma\circ w)
```
for every $`w\in\mathbb C^I`$.

It remains to show that $`\overline\rho_{\kappa,e}(X)`$ preserves $`\langle\cdot,\cdot\rangle_{G_{n,\kappa}}`$. Write $`\overline\rho_{\kappa,e}(X)=c\,S_\kappa(\overline X)`$, where $`c=\prod_{\tau\in P}\det(\overline{X_\tau})^{e(\tau)}\in\mathbb C^\times`$ and $`S_\kappa`$ is the Schur matrix. Since $`X_\tau^*X_\tau=I_n`$, conjugating entrywise gives $`(\overline{X_\tau})^*\overline{X_\tau}=I_n`$. Taking determinants yields $`\overline{\det(\overline{X_\tau})}\,\det(\overline{X_\tau})=\det((\overline{X_\tau})^*\overline{X_\tau})=1`$, so $`\overline c\,c=\prod_{\tau\in P}\bigl(\overline{\det(\overline{X_\tau})}\,\det(\overline{X_\tau})\bigr)^{e(\tau)}=1`$.

Now apply the [Weyl Gram identity for rectangular Schur matrices](grh_schur_conj_transpose_weyl_gram_schur.md) to the finite set $`P`$, the equal constant row-index families $`n'_\tau=n_\tau=n`$ (for which $`|n|\le|n|`$ holds and $`|n|< h<|n|`$ is vacuous), and both matrix families $`w=z=\overline X`$. Because the row families are equal, the Schur determinant exponents vanish at every $`\tau\in P`$, so the determinant product factor is $`1`$. Together with $`(\overline{X_\tau})^*\overline{X_\tau}=I_n`$, this gives
```math
S_\kappa(\overline X)^*G_{n,\kappa}S_\kappa(\overline X)=G_{n,\kappa}S_\kappa\bigl((I_n)_{\tau\in P}\bigr).
```
For the identity family $`z_0=(I_n)_{\tau\in P}`$, row substitution by $`z_0`$ fixes every polynomial variable and hence fixes each basis minor product $`b_i`$. The determinant factor is $`1`$ since the Schur determinant exponents are zero, so $`b_i(z_0y)=\sum_{j\in I}\delta_{ij}b_j\Delta_n^0`$ for every $`i\in I`$. By [identification of the Schur matrix from row expansions](grh_schur_eq_of_expansion.md), $`S_\kappa(z_0)=(\delta_{ij})_{i,j\in I}`$. Consequently, $`S_\kappa(\overline X)^*G_{n,\kappa}S_\kappa(\overline X)=G_{n,\kappa}`$. Setting $`\xi=\sigma\circ u`$ and $`\eta=\sigma\circ v`$, conjugate-linearity in the first slot and linearity in the second yield
```math
\begin{aligned}
\bigl\langle\sigma\circ(\rho^{I_n}_{\kappa,e}(\gamma)u),\,\sigma\circ(\rho^{I_n}_{\kappa,e}(\gamma)v)\bigr\rangle_{G_{n,\kappa}}
&=\bigl\langle c\,S_\kappa(\overline X)\xi,\,c\,S_\kappa(\overline X)\eta\bigr\rangle_{G_{n,\kappa}} \\
&=\overline c\,c\,\xi^*\bigl(S_\kappa(\overline X)^*G_{n,\kappa}S_\kappa(\overline X)\bigr)\eta \\
&=\xi^*G_{n,\kappa}\eta \\
&=\langle\sigma\circ u,\,\sigma\circ v\rangle_{G_{n,\kappa}}.
\end{aligned}
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/WeightRepBasic.lean#L121-L124)

```lean
lemma gramForm_map_weightRep : gramForm (σ ∘ (stdSpace E n).weightRep κ e γ u)
  (σ ∘ (stdSpace ..).weightRep κ e γ v) = gramForm (σ ∘ u)
  (σ ∘ v) := by convert gramForm_conjWeylRep (e := e) (fun τ ↦ U.map (σ.comp (Φ τ)) _ _ γ) ..
  <;> simp [map_weightRep, conjWeylRep] <;> congr with <;> apply map_star_complex (σ.comp _)
```
