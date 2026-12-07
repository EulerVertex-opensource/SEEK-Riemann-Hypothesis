---
type: lemma
title: "Theta invariance under a rational unitary element preserving an isotropic frame up to change of basis"
status: draft
source:
  kind: note
depends_on: [grh_rat_map_mul_to_adele, grh_space_omega_u3f1, grh_upsilon_to_adele, grh_gap_zero_term_congr, grh_gap_zero_term_omega, grh_gap_has_sum_theta_mixed_term]
uses_definitions: [grh_weil_data, grh_splitting, grh_std_space_2, grh_space_theta, grh_space_omega, grh_rat_embed, grh_splitting_of_gram, grh_to_adele_2, grh_chi_adelic, grh_space_2, grh_g_mat, grh_hyp_sum, grh_splitting_zero_term]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.theta_omega_ratEmbed_of_mul_k"
  module: "Lib.Weil.DualPair.PairSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSplitting.lean"
  lines: "34-42"
  statement_hash: "3af140011576"
  proof_hash: "dffc707e171d"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a fixed [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,p`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) over $`E`$ with index set $`n`$ and signs $`s`$. Write $`J`$ and $`x_V`$ for its Gram matrix and adelic frame. Thus $`x_V^*J_{\mathbb A}x_V`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite places, where the subscript $`\mathbb A`$ denotes entrywise application of the [diagonal embedding](../definitions/grh_to_adele_2.md) $`\iota\colon E\to\mathbb A_E`$, so $`J_{\mathbb A}=\iota(J)`$.

Let $`\gamma\in U(J)(E)=\{u\in\mathrm{GL}_n(E):u^*Ju=J\}`$. Let $`D\in\mathrm{Spl}_p(V,V_0)`$ be a [splitting](../definitions/grh_splitting.md) of $`V`$ over the zero-dimensional [standard space](../definitions/grh_std_space_2.md) $`V_0=I_\varnothing`$, indexed by $`p`$. Its two frame matrices $`k`$ and $`l`$ lie in $`\mathrm{Mat}_{n\times p}(E)`$ and satisfy $`k^*Jk=l^*Jl=0`$ and $`l^*Jk=I_p`$. Its residual matrix $`i`$ has no columns, and $`|n|=2|p|`$. Let $`a\in\mathrm{GL}_p(E)`$ and suppose $`\gamma k=ka`$. Then for every $`f`$ in the adelic Weil Banach model $`\mathcal S(V)`$,

```math
\theta_V\bigl(\omega_V(x_V^{-1}\gamma x_V)f\bigr)=\theta_V(f).
```

Here $`\theta_V:\mathcal S(V)\to\mathbb C`$ is the [theta functional](../definitions/grh_space_theta.md), $`\omega_V`$ is the [Weil representation](../definitions/grh_space_omega.md) of the adelic unitary group in standard coordinates, and $`x_V^{-1}\gamma x_V`$ is the [image](../definitions/grh_rat_embed.md) of $`\gamma`$ in the adelic unitary group, with adelic matrix $`x_V^{-1}\gamma_{\mathbb A}x_V`$.

## Proof

Fix $`f\in\mathcal S(V)`$ and put $`g=x_V^{-1}\gamma x_V`$; its [adelic matrix](../definitions/grh_g_mat.md), also written $`g`$, is $`x_V^{-1}\gamma_{\mathbb A}x_V`$. Form the block matrix $`M=\begin{pmatrix}l & k & i\end{pmatrix}`$ with columns indexed by $`(p\sqcup p)\sqcup\varnothing`$. By the defining conditions of the splitting, $`M^*JM`$ is the Gram matrix of the [hyperbolic sum](../definitions/grh_hyp_sum.md) $`\mathbb H_p\oplus V_0`$. Since $`\gamma^*J\gamma=J`$, the matrix $`\gamma M`$ has the same Gram matrix by invariance of the Gram matrix under the unitary action. The column count still agrees with $`|n|`$, so the [splitting read off from a hyperbolic Gram matrix](../definitions/grh_splitting_of_gram.md) gives a splitting $`D'=D_{\gamma M}`$ with frames $`l'=\gamma l`$, $`k'=\gamma k`$ and residual matrix $`i'=\gamma i`$.

Write $`Z_D`$ and $`Z_{D'}`$ for the two [zero-term operators](../definitions/grh_splitting_zero_term.md). The equality $`k'=ka`$ gives

```math
k^*Jk'=(k^*Jk)a=0.
```

Also $`i'=i`$ because both matrices have empty column set. These are exactly the hypotheses of [the criterion for two splittings to have the same zero term](grh_gap_zero_term_congr.md), which gives $`Z_{D'}=Z_D`$.

Let $`\tilde\ell=x_V^{-1}l_{\mathbb A}`$, $`\tilde\ell'=x_V^{-1}l'_{\mathbb A}`$, and $`\tilde k=x_V^{-1}k_{\mathbb A}`$. The diagonal embedding preserves matrix multiplication because it preserves the finite sums and products defining matrix entries. Cancelling $`x_V`$ with $`x_V^{-1}`$ and using $`\gamma k=ka`$ gives

```math
g\tilde\ell=\tilde\ell',\qquad g\tilde k=\tilde k a_{\mathbb A}.
```

These are the adelic coordinate identities used in [compatibility of the adelic matrix in chosen frames with right multiplication](grh_rat_map_mul_to_adele.md). The second says that $`g`$ acts on the frame $`\tilde k`$ of $`D`$ through $`a_{\mathbb A}`$. In [the Weil equivariance of the zero term along](grh_gap_zero_term_omega.md) $`D`$, take the residual group element to be $`g_0=1`$. The required equality $`\tilde\iota^\vee(g\tilde\iota)=g_0`$, where $`\tilde\iota`$ is the residual frame of $`D`$ in standard coordinates and $`\tilde\iota^\vee`$ its coordinate map, holds because both sides are matrices indexed by $`\varnothing\times\varnothing`$.

Take $`d`$ to be the principal idele of the determinant unit $`\det a\in E^\times`$. The underlying adele of $`d`$ equals $`\det(a_{\mathbb A})`$ because the determinant commutes with the ring homomorphism $`\iota`$. By [triviality of a splitting character on principal ideles](grh_upsilon_to_adele.md) and the product formula for principal ideles, the splitting character and the idele norm both equal $`1`$ at $`d`$. Thus $`\chi_{\mathbb A}(d)=1`$ by the definition of the [normalized adelic splitting character](../definitions/grh_chi_adelic.md) $`\chi_{\mathbb A}`$. Applying the Weil equivariance of the zero term and using $`\omega_{V_0}(1)=\mathrm{id}`$ gives, for every $`F\in\mathcal S(V)`$,

```math
Z_D\bigl(\omega_V(g)F\bigr)=Z_D(F).
```

For $`u\in E^p`$, let $`u_{\mathbb A}`$ denote its coordinatewise adelic image, and let $`Z_D(x)f=Z_D(\varrho_V(\tilde\ell x)f)`$ denote the mixed-model term of $`D`$ at $`x\in\mathbb A_E^p`$. By this definition, the equality of the zero-term maps, and $`\tilde\ell'u_{\mathbb A}=g(\tilde\ell u_{\mathbb A})`$, we have

```math
\begin{aligned}
Z_{D'}(u_{\mathbb A})\bigl(\omega_V(g)f\bigr)
&=Z_D\bigl(\varrho_V(g(\tilde\ell u_{\mathbb A}))\,\omega_V(g)f\bigr)\\
&=Z_D\bigl(\omega_V(g)\,\varrho_V(\tilde\ell u_{\mathbb A})f\bigr)\\
&=Z_D\bigl(\varrho_V(\tilde\ell u_{\mathbb A})f\bigr)\\
&=Z_D(u_{\mathbb A})f.
\end{aligned}
```

The second equality is [Heisenberg covariance of the Weil representation](grh_space_omega_u3f1.md) and the third is the zero-term identity just proved. After applying $`\theta_{V_0}`$, the two mixed-term families are therefore equal at every index $`u\in E^p`$. By [the expansion of the theta functional as a sum of mixed terms](grh_gap_has_sum_theta_mixed_term.md), this family has sum $`\theta_V(\omega_V(g)f)`$ using $`D'`$ and sum $`\theta_V(f)`$ using $`D`$. Uniqueness of a sum in $`\mathbb C`$ gives the claimed equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSplitting.lean#L34-L42)

```lean
lemma Space.theta_omega_ratEmbed_of_mul_k [WeilData E] (γ : U V.J) (D :
  V.Splitting (stdSpace E Empty) p) (a : GL p E)
  (h : γ.1.1 * D.k = D.k * a.1) f : V.θ (V.ω (V.ratEmbed γ) f) = V.θ f := ((splittingOfGram _
  (D.gram_eq_hypSum ▸ U.gram_invariant γ ..) D.card_eq).hasSum_theta_mixedTerm _).unique (by
  convert D.hasSum_theta_mixedTerm f using 3; simp [mixedTerm]
  erw [D.zeroTerm_congr, lAdelic, ← ratMap_mul_toAdele, ← mulVec_mulVec, ← V.ω_ϱ (V.ratEmbed γ),
    D.zeroTerm_omega 1 _ (.trans (ratMap_mul_toAdele ..) _)
    _ congr($(a.map_det toAdele))] <;> simp_all [chiAdelic, upsilon_toAdele, lAdelic, kAdelic,
    ideleAbs_toAdele, ← Matrix.mul_assoc, splittingOfGram] <;> ext _ ⟨⟩)
```
