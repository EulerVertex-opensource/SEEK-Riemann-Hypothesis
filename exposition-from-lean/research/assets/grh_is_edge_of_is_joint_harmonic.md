---
type: lemma
title: "Local joint harmonics give an edge for the archimedean Weil representation"
status: draft
source:
  kind: note
depends_on: [grh_pi_tensor_poly_vector, grh_is_half_edge_of_oscillator_pair, grh_oscillator_pair_det_twist, grh_conj_ds_kernel_neg, grh_real_weil_pi_tensor]
uses_definitions: [grh_is_joint_harmonic, grh_is_edge_2, grh_real_pair_weil, grh_type_kernel, grh_weil_data, grh_fock_dual_pair_std, grh_is_match_2, grh_poly_vector, grh_ds_kernel, grh_is_half_edge, grh_real_inner, grh_integrated, grh_space_lift, grh_real_weil, grh_pi_tensor_2, grh_det_twist, grh_oscillator_pair, grh_fock_dual_pair_swap]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isEdge_of_isJointHarmonic"
  module: "Lib.Weil.Lift.Edge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Edge.lean"
  lines: "118-124"
  statement_hash: "bae6144e310c"
  proof_hash: "cb96bfc4e876"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with fixed [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`W`$ for its set of infinite places. Let $`n,n'`$ be finite nonempty index sets, and let $`s\colon n\to\{\pm1\}`$ and $`t\colon n'\to\{\pm1\}`$. Set $`U_s=U(\mathrm{diag}s)`$, $`U_t=U(\mathrm{diag}t)`$, $`G_s=\prod_{w\in W}U_s`$, and $`G_t=\prod_{w\in W}U_t`$. Let $`I=n'\times n`$ and equip it with the signs $`\epsilon(i,j)=t(i)s(j)`$, repeated on each block of $`W\times I`$.

For each $`w\in W`$, choose integers $`\gamma_w,\gamma'_w`$, integer vectors $`l_w\in\mathbb Z^n`$, $`l'_w\in\mathbb Z^{n'}`$, and a complex polynomial $`\Phi_w`$ in the variables indexed by $`I`$. Assume that for every $`w`$, $`\Phi_w`$ is [jointly harmonic](../definitions/grh_is_joint_harmonic.md) for $`(D_w,l'_w,-l_w)`$, where $`D_w=T^{\mathrm{std}}_{\gamma_w,-\gamma'_w}`$ is the [standard Fock dual pair](../definitions/grh_fock_dual_pair_std.md) for the signs $`(t,s)`$, with row parameter $`l'_w`$ and column parameter $`-l_w`$. The standard pair has sign $`+1`$, integer entries $`\gamma_w`$ and $`-\gamma'_w+|n'|`$, and the identity variable indexing on $`I`$. The joint harmonic hypothesis includes that the two parameters are [matched](../definitions/grh_is_match_2.md) for $`D_w`$, nonvanishing, harmonicity for both actions, and the two highest-weight conditions at the respective lowest $`K`$-types.

Form the polynomial $`P`$ on $`W\times I`$ by sending each variable $`X_{i,j}`$ in $`\Phi_w`$ to $`X_{w,(i,j)}`$ and multiplying the resulting polynomials over $`w`$. Let $`v_P`$ be the [polynomial Fock vector](../definitions/grh_poly_vector.md) of $`P`$. Thus $`v_P(z)=P(\zeta(z))\exp(-\|z\|^2/2)`$, where $`\zeta`$ conjugates the positive coordinates and leaves the negative coordinates as they are. Let $`\Omega=\omega^\infty_{\gamma,\gamma'}`$ be the [archimedean pair Weil representation](../definitions/grh_real_pair_weil.md) on $`G_s\times G_t`$. At $`(x,y)`$ it is the Fock operator for the block action $`z_w\mapsto y_w z_w x_w^{-1}`$ multiplied by $`\prod_{w\in W}(\det y_w)^{\gamma_w}(\det x_w)^{-\gamma'_w}`$. Let the [type kernels](../definitions/grh_type_kernel.md) be the products of [discrete-series kernels](../definitions/grh_ds_kernel.md)
```math
e_{l,s}(x)=\prod_{w\in W}e_{l_w/2}(x_w),\qquad e_{l',t}(y)=\prod_{w\in W}e_{l'_w/2}(y_w).
```
Then $`v_P`$ is an [edge](../definitions/grh_is_edge_2.md) for $`\Omega`$ from $`e_{l,s}`$ to $`e_{l',t}`$. Equivalently, $`v_P`$ is a [half edge](../definitions/grh_is_half_edge.md) for $`\Omega`$ from $`e_{l,s}`$ to $`e_{l',t}`$ and a half edge for $`\Omega^{\mathrm{sw}}`$ from $`\overline{e_{l',t}}`$ to $`\overline{e_{l,s}}`$, where $`\Omega^{\mathrm{sw}}(y,x)=\Omega(x,y)`$ and conjugation of kernels is pointwise.

Here a half edge for an action $`A`$ from a source kernel $`a`$ to a target kernel $`b`$ has the following three properties. The source kernel $`a`$ is a cusp kernel of order zero. The integral of $`\langle v_P,A(x,1)v_P\rangle_{\mathcal F}\,\overline{a(x)}/a(1)`$ over the source archimedean group, with the [Fock inner product](../definitions/grh_real_inner.md), is nonzero. For each polynomial Fock vector $`u`$ there is a continuous compactly supported complex function $`\alpha`$ on the target archimedean group with the following property for all auxiliary spaces $`V`$, source and target spaces $`S,T`$, input functions $`h`$, test vectors $`f`$, and theta kernels $`K\in\mathcal K^{S,T}(\mathcal S(V))`$, as in the definition of a half edge. Assume that $`K`$ intertwines $`A`$ on the integrated data, meaning that $`\omega_K((x,1),(y,1))I_V(q)f_0=I_V(A(x,y)q)f_0`$ for all archimedean $`x,y`$, Fock vectors $`q`$, and test vectors $`f_0`$, where $`I_V`$ is the [integrated Heisenberg action](../definitions/grh_integrated.md). If $`h`$ is a form of type $`a`$ on $`S`$, put $`F=\Theta_K(I_V(v_P)f,h)`$, the [theta lift](../definitions/grh_space_lift.md). For every open subgroup $`K_f`$ of the target finite adelic group, if $`F`$ is right $`K_f`$-invariant, then $`F`$ is a form of type $`b`$ on $`T`$. The lift $`\Theta_K(I_V(u)f,h)`$ equals the right archimedean convolution of $`F`$ by $`\alpha`$, independently of the invariance condition. The integral and quotient use the conventions of zero for a nonintegrable Bochner integral and zero for division by zero.

## Proof

Write $`\omega^\infty_\epsilon`$ for the untwisted [Weil representation](../definitions/grh_real_weil.md) on the relevant signed Fock space. For a family $`q=(q_w)_{w\in W}`$ of local Fock vectors, write $`\bigotimes_w q_w`$ for the [tensor product of Fock vectors](../definitions/grh_pi_tensor_2.md), the global Fock vector whose value at $`z`$ is $`\prod_{w\in W}q_w(z_w)`$. Since [the tensor product of polynomial vectors is the polynomial vector of the product of renamed polynomials](grh_pi_tensor_poly_vector.md), $`v_P=\bigotimes_w v_{\Phi_w}`$, with exactly the variable renaming used in $`P`$.

On the local matrix coordinates define $`L_y(z)=yz`$ for $`y\in U_t`$ and $`R_x(z)=zx^{-1}`$ for $`x\in U_s`$. For each $`w`$, define the determinant-twisted local actions by
```math
B_w(y)=(\det y)^{\gamma_w}\omega^\infty_\epsilon(L_y),\qquad A_w(x)=(\det x)^{-\gamma'_w}\omega^\infty_\epsilon(R_x).
```
The Kronecker pair homomorphism $`\rho^{\mathbb C}_{\mathrm{Hom}}`$ for row signs $`t`$ and column signs $`s`$ sends $`(x,y)`$ to $`z\mapsto yzx^{-1}`$. Its restriction to the row group uses $`(1,y)`$ and its restriction to the column group uses $`(x,1)`$. Thus $`B_w`$ and $`A_w`$ are [determinant twists](../definitions/grh_det_twist.md) $`(\det)^\gamma\,\omega^\infty\circ f`$ of the pulled-back Weil representation, and since [determinant twists of the row and column Weil actions form an oscillator pair](grh_oscillator_pair_det_twist.md), $`(B_w,A_w)`$ is an [oscillator pair](../definitions/grh_oscillator_pair.md) for $`D_w`$.

We verify the factorization required by [the half-edge criterion for tensor products of joint harmonics](grh_is_half_edge_of_oscillator_pair.md) for every family $`q`$ of local Fock vectors. At $`(x,1)`$ the block matrices of the archimedean pair homomorphism $`\rho_{\mathrm{Hom},\infty}`$ are $`R_{x_w}`$, and the scalar in $`\omega^\infty_{\gamma,\gamma'}`$ is $`\prod_w(\det x_w)^{-\gamma'_w}`$. Since [the block diagonal Fock operator acts factorwise on tensor products](grh_real_weil_pi_tensor.md), it sends $`\bigotimes_w q_w`$ to $`\bigotimes_w\omega^\infty_\epsilon(R_{x_w})q_w`$. Multilinearity of the tensor product moves each determinant factor into its own argument. At $`(1,y)`$ the same identity applies to the blocks $`L_{y_w}`$ and the scalar $`\prod_w(\det y_w)^{\gamma_w}`$. Hence
```math
\Omega(x,1)\textstyle\bigotimes_w q_w=\bigotimes_w A_w(x_w)q_w,\qquad
\Omega(1,y)\bigotimes_w q_w=\bigotimes_w B_w(y_w)q_w.
```
These also give the required factorizations for $`\Omega^{\mathrm{sw}}`$, with the two groups and the two local actions exchanged.

The half-edge criterion takes compatible local oscillator pairs and joint harmonics with ordered parameters $`(a_w,b_w)`$. It concludes that the tensor of their Fock vectors is a half edge with the type kernels for $`(-a,b)`$, in the same group order. Apply it first to $`\Omega`$ in the order $`(G_s,G_t)`$, passing to the [swapped pair](../definitions/grh_fock_dual_pair_swap.md) $`D_w^{\mathrm{swap}}`$, whose double swap $`(D_w^{\mathrm{swap}})^{\mathrm{swap}}`$ equals $`D_w`$. Because $`(B_w,A_w)`$ is an oscillator pair for $`D_w`$, the two oscillator representations exchange roles between $`D_w^{\mathrm{swap}}`$ and $`(D_w^{\mathrm{swap}})^{\mathrm{swap}}=D_w`$ on the same signed Fock space and still commute, so $`(A_w,B_w)`$ is an oscillator pair for $`D_w^{\mathrm{swap}}`$. To see that $`\Phi_w`$ is jointly harmonic for $`(D_w^{\mathrm{swap}},-l_w,l'_w)`$, write $`\xi_r`$ (for $`r\in n'`$) and $`\xi'_c`$ (for $`c\in n`$) for the centred parameters of $`D_w`$ and $`D_w^{\mathrm{swap}}`$, and $`\eta_{r,c}=t(r)s(c)`$ for the variable sign of $`(r,c)`$ in $`D_w`$ (which has sign $`+1`$). For any pair $`(r,c)`$ matched for $`(D_w,l'_w,-l_w)`$, we have $`\xi_r=-\xi'_c`$ and $`\bigl||n'|-|n|\bigr|<\eta_{r,c}\xi_r`$. Under $`D_w^{\mathrm{swap}}`$ the sign $`+1`$ becomes $`-1`$, so the swapped pair $`(c,r)`$ has centred parameters $`\xi'_c,\xi_r`$ and variable sign $`-\eta_{r,c}`$; hence $`\xi'_c=-\xi_r`$, $`(-\eta_{r,c})\xi'_c=\eta_{r,c}\xi_r`$, and $`\bigl||n|-|n'|\bigr|=\bigl||n'|-|n|\bigr|`$, preserving the strict matching inequality. Since $`(D_w^{\mathrm{swap}})^{\mathrm{swap}}=D_w`$, the row and column gap clauses (both with threshold $`500(|n'|+|n|)^3`$) and unmatched-index bounds ($`|\xi_r|<|n'|-|n|`$ and $`|\xi'_c|<|n|-|n'|`$) exchange, establishing matching for $`(D_w^{\mathrm{swap}},-l_w,l'_w)`$. Likewise, $`\Phi_w\ne 0`$ is unchanged, and since $`(D_w^{\mathrm{swap}})^{\mathrm{swap}}=D_w`$ retains the same variable set $`I`$, the two lowest-$`K`$-type highest-weight conditions and the two harmonicity conditions exchange. The factorization just proved gives the remaining hypothesis. The resulting half edge for $`v_P`$ has kernels $`(e_{-(-l),s},e_{l',t})=(e_{l,s},e_{l',t})`$.

Apply the criterion next to $`\Omega^{\mathrm{sw}}`$ in the order $`(G_t,G_s)`$ with the original local pairs $`(B_w,A_w)`$ and parameters $`(l'_w,-l_w)`$. This gives a half edge for $`v_P`$ with kernels $`(e_{-l',t},e_{-l,s})`$. The matching part of the joint harmonic hypothesis supplies gap conditions for $`l'_w`$ and $`-l_w`$. The [conjugation of the discrete-series kernel at the negated parameter](grh_conj_ds_kernel_neg.md), applied to $`l'_w`$, gives $`\overline{e_{-l'_w/2}}=e_{l'_w/2}`$. Applied to $`-l_w`$, it gives $`\overline{e_{l_w/2}}=e_{-l_w/2}`$. Taking conjugates in the first identity and multiplying the placewise identities in each family gives $`e_{-l',t}=\overline{e_{l',t}}`$ and $`e_{-l,s}=\overline{e_{l,s}}`$. We thus have the two half edges required by the definition of an edge for the same vector $`v_P`$, which proves the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Edge.lean#L118-L124)

```lean
/-- In positive ranks, if each Φ_w is a joint harmonic (`IsJointHarmonic`) with parameters l'_w,
−l_w for `FockDualPair.std` t s γ_w (−γ'_w), the Fock vector of ∏_w Φ_w (separate variables per
place) is a `IsEdge` for `realPairWeil` γ γ' with kernels `typeKernel` of l, l'.

Known result: Joint harmonics and global theta lifts between discrete series types. -/
lemma isEdge_of_isJointHarmonic (hΦ : ∀ w, IsJointHarmonic (.std t s (γ w) (-γ' w)) (l' w) (-l w) (Φ
  w)) : IsEdge (realPairWeil γ γ') (typeKernel l s) (typeKernel l' t) ↑(∏ w, rename (w, ·) (Φ w)) :=
  piTensor_polyVector Φ ▸ ⟨neg_neg l ▸ isHalfEdge_of_oscillatorPair (fun _ ↦ .swap
  oscillatorPair_detTwist) (hΦ · |>.swap)
  (by simp), by simpa +unfoldPartialApp [typeKernel, ← conj_dsKernel_neg (hΦ _).gap',
  ← (conj_dsKernel_neg (hΦ _).gap), Pi.star_def] using
  isHalfEdge_of_oscillatorPair (fun x ↦ oscillatorPair_detTwist) hΦ (by simp)⟩
```
