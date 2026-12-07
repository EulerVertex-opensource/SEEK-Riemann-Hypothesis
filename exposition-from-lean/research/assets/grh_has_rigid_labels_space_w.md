---
type: lemma
title: "Uniqueness of primitive labels on the spaces $W_j$"
status: draft
source:
  kind: note
depends_on: [grh_aux_lift_injective, grh_lifts_aux_lift, grh_occurring_labels_subsingleton, grh_aux_lift_principal_rep, grh_has_parahoric_type_chosen_gl_rep, grh_omega_zpow_mul_pow_eq_one, grh_card_row_index]
uses_definitions: [grh_data_2, grh_lift_index, grh_has_rigid_labels, grh_space_w, grh_aux_pair, grh_data_level_places, grh_is_split_off_level, grh_signs_w, grh_principal_forms, grh_type_kernel, grh_hecke_operator, grh_is_primitive_label, grh_principal_rep, grh_aux_lift, grh_form_v, grh_frob_value, grh_aux_pair_lifts, grh_trivial_hecke, grh_hecke_poly_eval, grh_form_action, grh_lift_tame_part, grh_chosen_gl_rep, grh_tame_char_one]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.hasRigidLabels_spaceW"
  module: "New.Trace.LabelRigidity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/LabelRigidity.lean"
  lines: "34-38"
  statement_hash: "d7738016337b"
  proof_hash: "2c181f2bba89"
---

## Statement

Let $`P`$ be any parameter datum and $`D`$ any admissible datum for $`P`$. Write $`E=E_D`$, $`r=r_D`$, and $`m=m_D`$. Let $`j\in\mathbb N`$ satisfy $`1\le j\le m`$, and let $`W_j=W^{(D)}(j)`$ be the rank-$`r`$ diagonal Hermitian space with the signs $`\varepsilon_{\bullet}(j)`$. For every function $`p\colon\Sigma_f(E)\times\mathbb N\to\mathbb C`$ and every chosen-place index $`x=(i,w)`$, where $`i\in\{0,1\}`$ and $`w`$ divides both $`g_i`$ and $`\overline{\pi_G}`$ in $`\mathcal O_E`$, at most one primitive label of degree $`r`$ occurs at $`x`$ in the $`p`$-part of the principal-level forms on $`W_j`$.

Here the principal-level form space is $`\mathcal F_D(W_j)`$, of archimedean type given by the type kernel $`e_{l_W,\varepsilon_j}`$ for the doubled parameter $`l_W`$ and the signs of $`W_j`$. Its $`p`$-part is the intersection, over every $`(u,a)\in\Sigma_f(E)\times\mathbb N`$, of the eigenspaces of the Hecke operator $`T_{u,a}`$ at $`(u,a)`$ with eigenvalue $`p(u,a)`$. The operator is zero when $`u=\bar u`$ or when either $`u`$ or $`\bar u`$ is chosen. A polynomial $`c\in k_w[X]`$, with $`k_w`$ the residue field, occurs if it is a primitive label of degree $`r`$ and its label idempotent $`e_c`$ acts nontrivially on some vector of the $`p`$-part. The idempotent acts through the complex group-algebra action induced by the residue-group representation $`\rho_{D,W_j}`$, with $`\mathrm{GL}_r(k_w)`$ embedded in the $`x`$-factor of the product over the chosen-place indices.

## Proof

Fix $`p`$ and $`x=(i,w)`$. Let $`I=I_{Y_0}`$ be the row index set, put $`t=t_{\mathrm{aux},D}=5r`$, and take $`O=O_D(\mathbf 1,j)`$ for the [Trivial tame character](../definitions/grh_tame_char_one.md) $`\mathbf 1`$. By [Definition A.443](../definitions/grh_aux_pair.md), the larger index set of $`O`$ is $`N=I\sqcup\{0,\ldots,t-1\}`$ with row inclusion $`u_O\colon I\hookrightarrow N`$. [Lemma A.312](grh_card_row_index.md) gives $`|I|=r`$, so $`|N|=n=r+t`$. Since $`r=3^{f+1}`$ for some $`f\in\mathbb N`$ ([Definition A.373](../definitions/grh_data_2.md)), $`N`$ is nonempty. The chosen adelic point of $`W_j`$ gives the Gram matrix $`\mathrm{diag}(\varepsilon_j)`$ at the infinite places and the identity at the finite places ([Definition A.430](../definitions/grh_space_w.md)).

The complex-linear map

```math
L=\theta_D^*(\mathbf 1,j)\colon \mathcal F_D(W_j)\longrightarrow\mathcal F_V(O)
```

is injective by [Lemma A.467](grh_aux_lift_injective.md), since $`1\le j\le m`$. For the target in the uniqueness lemma, take the level datum of $`O`$, the auxiliary residue subgroup, its auxiliary level character, and weight $`(\kappa_O,e_O)`$ on the standard definite space indexed by $`N`$. These are the data defining $`\mathcal F_V(O)`$ ([Definition A.411](../definitions/grh_form_v.md)). The chosen indices of $`O`$ agree with those of $`D`$ ([Definition A.443](../definitions/grh_aux_pair.md)). The twist index set is empty because the place set of $`\mathbf 1`$ is empty.

For a split off-level place $`u`$, put $`q_u=|k_u|`$ and let $`A_u`$ and $`B_u`$ be the Frobenius values at $`u`$ of $`a_O`$ in rank $`r`$ and of $`b_O`$ in rank $`n`$, respectively. Set

```math
F_u(T)=\left(\prod_{0\le\ell<t}(1-q_u^\ell A_uT)\right)
\sum_{a=0}^{r}(-1)^a q_u^{\binom{a}{2}}p(u,a)
\left(\frac{q_u^t A_u}{B_u}T\right)^a.
```

Use totalized complex division, so a quotient with zero denominator is zero. Define $`F\colon\Sigma_f(E)\to(\mathbb C\to\mathbb C)`$ for every finite place $`u`$ and every $`T\in\mathbb C`$ by

```math
F(u)(T)=
\begin{cases}
F_u(T), & u\ne\bar u\text{ and neither }u\text{ nor }\bar u\text{ is chosen},\\
0, & \text{otherwise}.
\end{cases}
```

Write $`f_y`$ for the underlying smooth function of $`Ly`$ and $`R`$ for right translation on the ambient function space. If $`y`$ belongs to the $`p`$-part and $`u`$ is split off level (Split finite places of $`E`$ away from the chosen places and their conjugates [↗](../definitions/grh_is_split_off_level.md)), then both $`u`$ and $`\bar u`$ lie outside the places of $`O`$. [Lemma A.466](grh_lifts_aux_lift.md) gives $`\mathrm{Lifts}_O(Ly,z)`$ with $`z(u)(a)=p(u,a)`$. At $`u`$, this says that $`f_y`$ is fixed by the part of the standard lattice stabilizer supported on $`\{u,\bar u\}`$ and satisfies

```math
\mathcal H_{\mathrm{split}}(R,h_u,T)f_y=F(u)(T)f_y
\qquad(T\in\mathbb C),
```

where $`h_u`$ is the splitting condition. The normalization of $`\mathcal H_{\mathrm{split}}`$ and the Hecke evaluation give the displayed formula for $`F_u`$ ([Definitions A.419](../definitions/grh_aux_pair_lifts.md) and [A.290](../definitions/grh_hecke_poly_eval.md)). This proves the Hecke hypothesis of the uniqueness lemma, which quantifies over these split off-level places.

At $`w`$, use block $`0`$ on $`u_O(I)`$ and block $`1`$ on its complement in $`N`$. The [Level places attached to admissible data and a tame character](../definitions/grh_data_level_places.md) give $`w\ne\bar w`$. For any $`y\in\mathcal F_D(W_j)`$, apply the lemma [Parahoric type of the chosen general linear action at a split place](grh_has_parahoric_type_chosen_gl_rep.md) to $`f_y`$ in the ambient right-translation representation. Its level hypothesis is the defining right level condition of $`\mathcal F_V(O)`$ ([Definition A.411](../definitions/grh_form_v.md)). Compatibility with translation holds by taking the vector in that representation to be $`f_y`$ itself. Let $`\psi=(\psi^O_w)^{-1}`$ and $`\chi_0=1`$ be the characters on blocks $`0`$ and $`1`$, respectively. For $`g\in\mathrm{GL}_I(k_w)`$, let $`\iota_x(g)`$ insert $`g`$ at $`x`$ and the identity at every other chosen index. By the [Determinant-twisted action of the chosen residue groups on the level space](../definitions/grh_chosen_gl_rep.md), the response vector in the parahoric-type lemma is the underlying function of $`\rho_O(\iota_x(g))Ly`$. The [Equivariance of the auxiliary lift for the finite group of the chosen places](grh_aux_lift_principal_rep.md) gives

```math
\rho_O(\iota_x(g))Ly=L\bigl(\rho_{D,W_j}(\iota_x(g))y\bigr).
```

Thus, for every $`h\in\mathrm{GL}_N(\mathcal O_{E_w})`$ whose reduction is block upper triangular with diagonal blocks $`h_0,h_1`$, and with $`h_0`$ represented by $`g`$ in the row coordinates, the parahoric identity is

```math
R(\iota_w(h))f_y
=\chi_0(\det h_1)\psi(\det g)\,f_{\rho_{D,W_j}(\iota_x(g))y}.
```

Here $`\iota_w`$ is the split-place embedding. This is the required response for every $`y`$ in the full principal-level space.

Set $`M=M_\omega(P,s_D)`$. The one-element family $`(\chi_0)`$ is injective and $`\chi_0^M=1`$. By [Definition A.443](../definitions/grh_aux_pair.md) and the [Lifted tame residue-character family](../definitions/grh_lift_tame_part.md), the lifted tame part of $`O`$ has value $`\psi^O_w=\omega_w^j`$ because the residue part of $`\mathbf 1`$ is trivial. The lemma [The modulus power of an integer twist at a finite place](grh_omega_zpow_mul_pow_eq_one.md), applied with exponent $`j`$ and the trivial residue-character family, gives $`(\omega_w^j)^M=1`$. Inverting in the character group gives $`\psi^M=1`$.

Apply the lemma [Uniqueness of the occurring primitive label at a chosen place](grh_occurring_labels_subsingleton.md) with $`V=W_j`$, index set $`N`$, embedding $`u_O`$, map $`L`$, inputs $`p,F,x`$, and the two-block data above. Its occurrence set uses the same $`p`$-part, label idempotent and residue action as in the statement, with degree $`|I|=r`$ ([Definition A.454](../definitions/grh_has_rigid_labels.md)). It therefore has at most one element. Since $`p`$ and $`x`$ were arbitrary, $`W_j`$ has rigid labels.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/LabelRigidity.lean#L34-L38)

```lean
/-- For 1 ≤ j ≤ m, the space W_j satisfies `Data.HasRigidLabels`: at each chosen place over g, at
most one primitive label of degree r occurs in each p-part of the forms on W_j. -/
lemma Data.hasRigidLabels_spaceW {P} (D : Data P) (j : D.LiftIndex) : D.HasRigidLabels (D.spaceW
  j) := fun p x ↦ D.occurringLabels_subsingleton _ (D.auxLift_injective .one) (fun _ h _ a ↦
  D.lifts_auxLift _ h _ a.1 (by simp_all [auxPair, levelPlaces, IsSplitOffLevel]; tauto)) x 1 _
  (fun _ ↦ by simpa [auxLift_principalRep] using! D.hasParahoricType_chosenGLRep fun _ ↦ rfl)
  (fun _ ↦ by lia) (by simpa using! D.omega_zpow_mul_pow_eq_one _ rfl) (by simp)
```
