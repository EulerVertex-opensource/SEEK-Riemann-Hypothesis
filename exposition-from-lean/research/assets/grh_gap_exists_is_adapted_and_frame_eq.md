---
type: lemma
title: "Some adapted element realizes the frame of a splitting up to reordering"
status: draft
source:
  kind: note
depends_on: [grh_gram_at_point_eq_map, grh_std_form_sum, grh_sylvester_law_of_inertia, grh_is_ortho_integral_hyp_space]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_g, grh_frame_at, grh_is_ortho_integral, grh_hyp_signs, grh_hyp_space, grh_g_mat, grh_std_form_2, grh_g_of_mat, grh_u_of]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.Splitting.exists_isAdapted_and_frame_eq"
  module: "Lib.Weil.MixedModel.ZeroTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTerm.lean"
  lines: "272-288"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md) and a [Weil datum](../definitions/grh_weil_data.md). Let $`n,n_0,p`$ be finite index sets, $`V`$ and $`V_0`$ [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) of signs $`s`$ on $`n`$ and $`s_0`$ on $`n_0`$, $`D\in\mathrm{Spl}_p(V,V_0)`$ a [splitting](../definitions/grh_splitting.md), and $`t\in\mathrm{GL}_p(\mathbb A_E)`$. Write $`\mathrm{fr}_D(g,t)`$ for the [adelic frame of the splitting](../definitions/grh_frame_at.md) at $`g`$ in the [adelic unitary group](../definitions/grh_g.md) $`G(E,s)`$, and say that $`g`$ is adapted to $`t`$ for $`D`$ if $`\mathrm{fr}_D(g,t)`$ is [orthonormal at infinity and integral](../definitions/grh_is_ortho_integral.md). Let $`\mathbb H_p`$ be the [hyperbolic space](../definitions/grh_hyp_space.md) with signs $`s_p^\pm`$ (the [signs of the hyperbolic space](../definitions/grh_hyp_signs.md)) and adelic point $`x_{\mathbb H_p}`$.

Then there is $`g\in G(E,s)`$ adapted to $`t`$ for $`D`$, together with a bijection $`e\colon(p\sqcup p)\sqcup n_0\to n`$ such that $`s\circ e=s_p^\pm\sqcup s_0`$ and

```math
\mathrm{fr}_D(1,t)\begin{pmatrix}x_{\mathbb H_p}&0\\0&1\end{pmatrix}=\bigl(g_{i,e(k)}\bigr)_{i\in n,\ k\in(p\sqcup p)\sqcup n_0},
```

where $`g_{i,j}`$ are the entries of the [adelic matrix](../definitions/grh_g_mat.md) of $`g`$, so the right side is that matrix with its columns reordered by $`e`$.

## Proof

Write $`J_{s,\mathbb A}`$ for the [standard form](../definitions/grh_std_form_2.md) of signs $`s`$, and put

```math
m=\mathrm{fr}_D(1,t)\begin{pmatrix}x_{\mathbb H_p}&0\\0&1\end{pmatrix}\in\mathrm{Mat}_{n\times((p\sqcup p)\sqcup n_0)}(\mathbb A_E).
```

By the definition of the [frame](../definitions/grh_frame_at.md), $`\mathrm{fr}_D(1,t)=[\tilde\ell(t^{-1})^H\mid\tilde kt\mid\tilde\iota]`$. By [the Gram identity in adelic coordinates](grh_gram_at_point_eq_map.md), the Gram matrix of these columns for $`J_{s,\mathbb A}`$ is the image of the corresponding Gram matrix over $`E`$, conjugated by the adelic frames. Write $`\ell`$ for the splitting matrix denoted $`l`$ in the frame definition. The splitting relations $`k^HJk=\ell^HJ\ell=0`$, $`\ell^HJk=I_p`$, $`i^HJi=J_0`$, $`i^HJk=i^HJ\ell=0`$ and the identity $`x_0^H(J_0)_{\mathbb A}x_0=J_{s_0,\mathbb A}`$ then show that $`\mathrm{fr}_D(1,t)^HJ_{s,\mathbb A}\mathrm{fr}_D(1,t)`$ is block diagonal, with the Gram matrix $`\left(\begin{smallmatrix}0&I_p\\I_p&0\end{smallmatrix}\right)`$ of $`\mathbb H_p`$ on $`p\sqcup p`$ (the factors $`t`$ and $`t^{-1}`$ cancel) and $`J_{s_0,\mathbb A}`$ on $`n_0`$. Since $`x_{\mathbb H_p}`$ carries the Gram matrix of $`\mathbb H_p`$ to $`J_{s_p^\pm,\mathbb A}`$, [concatenating standard forms](grh_std_form_sum.md) gives

```math
m^HJ_{s,\mathbb A}\,m=J_{s_p^\pm\sqcup s_0,\mathbb A}.
```

As $`|n|=|n_0|+2|p|`$, choose any bijection $`e_0\colon(p\sqcup p)\sqcup n_0\to n`$. At one infinite place, the complex square matrix $`M`$ obtained from $`m`$ by reindexing its columns along $`e_0`$ satisfies $`M^*J_sM=J_{(s_p^\pm\sqcup s_0)\circ e_0^{-1}}`$. By [Sylvester's law of inertia](grh_sylvester_law_of_inertia.md) there is a permutation $`\tau`$ of $`n`$ with $`s(\tau(j))=(s_p^\pm\sqcup s_0)(e_0^{-1}(j))`$ for all $`j`$. Put $`e=\tau\circ e_0`$, so that $`s\circ e=s_p^\pm\sqcup s_0`$.

Let $`g_0\in\mathrm{Mat}_{n\times n}(\mathbb A_E)`$ be the adelic matrix with $`(g_0)_{i,e(k)}=m_{i,k}`$. Reindexing the Gram identity for $`m`$ along $`e`$ and using $`s\circ e=s_p^\pm\sqcup s_0`$ gives $`g_0^HJ_{s,\mathbb A}g_0=J_{s,\mathbb A}`$. Since $`J_{s,\mathbb A}`$ is diagonal with entries $`\pm 1`$ at every infinite place and $`1`$ at the finite part, we have $`J_{s,\mathbb A}^2=I_n`$, so $`J_{s,\mathbb A}`$ is a unit in $`\mathrm{Mat}_{n\times n}(\mathbb A_E)`$. By the [unitary-group element construction](../definitions/grh_u_of.md) (writing $`J_{s,\mathbb A}=(g_0^HJ_{s,\mathbb A})g_0`$ forces the right factor $`g_0`$ to be invertible over $`\mathbb A_E`$, hence in $`U(J_{s,\mathbb A})`$) and the [constructor for elements](../definitions/grh_g_of_mat.md) of $`G(E,s)`$ from form-preserving matrices, the matrix $`g_0`$ defines an element $`g\in G(E,s)`$ whose underlying adelic matrix is $`g_0`$ (in particular $`g`$ is invertible over $`\mathbb A_E`$ with $`g^{-1}g=I_n`$), and the displayed identity of the statement holds by construction. Finally, $`m=gP_e`$, where $`P_e`$ is the permutation matrix with entries $`(P_e)_{j,k}=1`$ if $`j=e(k)`$ and $`0`$ otherwise. Hence

```math
\mathrm{fr}_D(g,t)=g^{-1}\mathrm{fr}_D(1,t)=g^{-1}m\begin{pmatrix}x_{\mathbb H_p}^{-1}&0\\0&1\end{pmatrix}=P_e\begin{pmatrix}x_{\mathbb H_p}^{-1}&0\\0&1\end{pmatrix}.
```

The matrix $`x_{\mathbb H_p}^{-1}`$ is [orthonormal at infinity and integral](grh_is_ortho_integral_hyp_space.md), and both properties are preserved by forming a block diagonal matrix with an identity block and by permuting rows. So $`\mathrm{fr}_D(g,t)`$ is orthonormal at infinity and integral, that is, $`g`$ is adapted to $`t`$ for $`D`$.

## Formalization

```lean
lemma exists_isAdapted_and_frame_eq : ∃ g, D.IsAdapted g t ∧ ∃ e : _ ≃ n, s ∘ e = hypSigns p ⊕ᵥ s₀ ∧
  D.frameAt 1 t * fromBlocks (o := n₀) (hypSpace E p).x.1 0 0 1 = g.mat.submatrix id e :=
```
