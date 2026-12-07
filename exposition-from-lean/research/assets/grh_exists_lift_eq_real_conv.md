---
type: lemma
title: "Uniform archimedean convolution for polynomial theta lifts in an edge family"
status: draft
source:
  kind: note
depends_on: [grh_is_arrow_mod_datum, grh_pair_weil_integrated, grh_coe_form_lift]
uses_definitions: [grh_pair_theta_ker, grh_mod_datum, grh_poly_vector, grh_mod_lift, grh_weil_data, grh_aut_char, grh_is_edge_family, grh_has_weight, grh_is_edge_2, grh_real_pair_weil, grh_space_form, grh_space_lift, grh_is_half_edge, grh_space_hom, grh_integrated, grh_modulus_lift_fn, grh_vec_to_mat, grh_pair_weil, grh_space_is_form, grh_is_arrow, grh_form_lift]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsEdgeFamily.exists_lift_eq_realConv"
  module: "Lib.SiegelWeil.RallisInner.SharpData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/RallisInner/SharpData.lean"
  lines: "423-428"
  statement_hash: "12eb8360de6f"
  proof_hash: "afe44ad55a64"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n'`$ be finite index sets with sign functions $`s:n\to\{\pm1\}`$ and $`s':n'\to\{\pm1\}`$. Write $`G_\infty(E,s)`$ for the product over the infinite places of the complex unitary group of $`\mathrm{diag}(s)`$, and define $`G_\infty(E,s')`$ likewise. Put $`\Lambda=\mathrm{Inf}(E)\times(n'\times n)`$, where $`\mathrm{Inf}(E)`$ is the set of infinite places of $`E`$.

Fix $`P\in\mathbb C[X_\lambda\mid\lambda\in\Lambda]`$, an arbitrary index set $`I`$, and a family $`a`$ assigning to each $`i\in I`$ and each finite index set $`N`$ a character $`a(i,N)\in\widehat{[U(1)]}`$. These are [continuous circle-valued characters of the norm-one adeles](../definitions/grh_aut_char.md), trivial on rational points. Fix two Boolean-indexed pairs of complex-valued functions $`k_d`$ on $`G_\infty(E,s)`$ and $`k'_d`$ on $`G_\infty(E,s')`$, and fix $`d\in\{\mathrm{false},\mathrm{true}\}`$.

Assume that $`(a,k,k',d,P)`$ is an [edge family](../definitions/grh_is_edge_family.md). Thus both pairs consist of conjugate cusp kernels of order zero. There are weights $`\gamma,\gamma':\mathrm{Inf}(E)\to\mathbb Z`$ and, for each $`i\in I`$, a family $`\psi_i`$ of complex multiplicative characters of the residue fields at the finite places such that $`a(i,n)`$ [has weight](../definitions/grh_has_weight.md) $`\gamma`$ with tame part $`\psi_i`$, and $`a(i,n')`$ has weight $`\gamma'`$ with the same tame part. For these weights, $`v_P`$ is an [edge](../definitions/grh_is_edge_2.md) for $`\omega^\infty_{\gamma,\gamma'}`$ from $`k_d`$ to $`k'_d`$, where $`\omega^\infty_{\gamma,\gamma'}`$ is the [determinant-twisted real Weil representation](../definitions/grh_real_pair_weil.md). Here $`v_H`$ is the [polynomial Fock vector](../definitions/grh_poly_vector.md) of $`H`$ for the sign $`s'(r)s(c)`$ at the coordinate $`(w,(r,c))\in\Lambda`$. Its value at $`z\in\mathbb C^\Lambda`$ is $`H(\zeta(z))\exp(-\sum_{\lambda\in\Lambda}|z_\lambda|^2/2)`$, where $`\zeta`$ conjugates the positive coordinates and leaves the negative coordinates unchanged.

For every $`Q\in\mathbb C[X_\lambda\mid\lambda\in\Lambda]`$, there exists $`\alpha\in C_c(G_\infty(E,s'),\mathbb C)`$ such that the following holds for every $`i\in I`$, every framed Hermitian space $`S`$ with index set $`n`$ and signs $`s`$, every framed Hermitian space $`T`$ with index set $`n'`$ and signs $`s'`$, every modulus $`\mathfrak m`$, every function $`x:\mathrm{Mat}_{n'\times n}(\mathcal O_E/\mathfrak m)\to\mathbb C`$, and every $`y\in\mathcal A(S,k_d)`$. A framed space here has a Gram matrix over $`E`$ and an adelic frame in which the Gram matrix is the prescribed sign diagonal at each infinite place and the identity at the finite adeles. A modulus is a nonzero ideal of $`\mathcal O_E`$ such that no finite prime and its conjugate both divide it. The space $`\mathcal A(S,k_d)`$ consists of the [bounded automorphic forms of type](../definitions/grh_space_form.md) $`k_d`$ on $`S`$: bounded continuous functions on $`G(E,s)`$ that are left invariant by the rational subgroup of $`S`$, are right invariant by some open subgroup of the finite adelic factor, and are fixed by right convolution with $`k_d`$ if $`k_d`$ is integrable.

Write $`K_i=\mathcal K^{S,T}_{a(i,n),a(i,n')}`$ for the [theta kernel](../definitions/grh_pair_theta_ker.md) and let $`\underline y`$ denote the underlying function of $`y`$. Then, as functions on $`G(E,s')`$,

```math
\Theta_{K_i}\bigl(v_Q\otimes x\otimes\varphi^\circ,\underline y\bigr)
= R_\infty(\alpha)\,\underline{\Theta^{S\to T}_{P,x}(y)}.
```

Here $`\Theta_{K}`$ is the [theta lift](../definitions/grh_space_lift.md), the theta integral against the source quotient measure; $`v\otimes x\otimes\varphi^\circ`$ is the [modulus datum](../definitions/grh_mod_datum.md) for $`S,T,\mathfrak m`$; $`\Theta^{S\to T}_{P,x}`$ is the [theta lift with polynomial and residue-ring data](../definitions/grh_mod_lift.md) for the characters $`a(i,\cdot)`$, the modulus $`\mathfrak m`$ and the kernels $`k_d,k'_d`$; the underline on the right takes the underlying function of the target form; and $`R_\infty(\alpha)F(g)=\int_{G_\infty(E,s')}\alpha(u)F(g(u,1))\,du`$ is the right convolution with respect to the specified archimedean Haar measure.

## Proof

Take the weights $`\gamma,\gamma'`$ and tame parts $`\psi_i`$ from the edge-family hypothesis, and set $`\Omega=\omega^\infty_{\gamma,\gamma'}`$. By the definition of an edge, $`v_P`$ is a [half edge](../definitions/grh_is_half_edge.md) for $`\Omega`$ from $`k_d`$ to $`k'_d`$. Fix $`Q`$. The vector $`v_Q`$ lies in the range of the polynomial vector map $`H\mapsto v_H`$, with preimage $`Q`$. The convolution condition in the definition of a half edge, applied to $`v_Q`$, gives a compactly supported continuous $`\alpha`$ on $`G_\infty(E,s')`$. In that condition $`\alpha`$ is chosen before the spaces, the theta kernel, the source function, and the auxiliary vector in the adelic model.

Now fix arbitrary $`i,S,T,\mathfrak m,x,y`$ in the stated domains. Put $`V=\mathrm{Hom}(S,T)`$, the [Hermitian Hom space](../definitions/grh_space_hom.md), and write $`I_V(v)f`$ for the [integrated Heisenberg action](../definitions/grh_integrated.md) of $`v`$ on $`f`$. Let $`f\in\mathcal S(V)`$ be the result of applying the naming operator to the vacuum of $`V`$, using the places dividing $`\mathfrak m`$ and the finite-adelic function $`\mathrm{infl}_{\mathfrak m}(x\circ\mathrm{vec}^{-1})`$. Here $`\mathrm{infl}_{\mathfrak m}`$ is the [inflation of residue functions](../definitions/grh_modulus_lift_fn.md) and $`\mathrm{vec}^{-1}`$ [reshapes a function on index pairs into a matrix](../definitions/grh_vec_to_mat.md). The definition of the modulus datum gives, for every Fock vector $`v`$,

```math
v\otimes x\otimes\varphi^\circ=I_V(v)f.
```

The representation $`\omega_{K_i}`$ of $`K_i`$ is the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) $`\omega_{a(i,n),a(i,n')}`$. The weight hypotheses on these characters allow us to apply the [archimedean action of the adelic Weil representation on integrated vectors](grh_pair_weil_integrated.md). It gives the required intertwining identity for every $`u\in G_\infty(E,s)`$, $`u'\in G_\infty(E,s')`$, every Fock vector $`v`$, and every $`f'\in\mathcal S(V)`$,

```math
\omega_{K_i}\bigl((u,1),(u',1)\bigr)I_V(v)f'
=I_V\bigl(\Omega(u,u')v\bigr)f'.
```

The form $`y`$ supplies the hypothesis that $`\underline y`$ is a [bounded automorphic form of type](../definitions/grh_space_is_form.md) $`k_d`$ on $`S`$. Apply the universal conclusion of the half-edge condition to $`V,S,T,K_i,\underline y,f`$ with this form hypothesis and the intertwining identity. Its second conjunct gives

```math
\Theta_{K_i}(I_V(v_Q)f,\underline y)
= R_\infty(\alpha)\,\Theta_{K_i}(I_V(v_P)f,\underline y).
```

The first conjunct is the conditional assertion about the form type of the lift at $`v_P`$. The convolution equality is the second conjunct and follows directly from the application above.

By the forward part of the [forward and reverse theta lifts for a modulus datum along an edge](grh_is_arrow_mod_datum.md), the datum $`\phi_P=v_P\otimes x\otimes\varphi^\circ`$ is an [arrow](../definitions/grh_is_arrow.md) from $`k_d`$ to $`k'_d`$ for $`K_i`$. Hence [the form lift agrees with the theta lift on arrow data](grh_coe_form_lift.md): the underlying function of $`\Theta^{\mathrm{form}}_{K_i}(\phi_P,y)`$ is $`\Theta_{K_i}(\phi_P,\underline y)`$, where $`\Theta^{\mathrm{form}}_{K}`$ is the [chosen bilinear theta lift on spaces of forms](../definitions/grh_form_lift.md). By definition, $`\Theta^{\mathrm{form}}_{K_i}(\phi_P,y)`$ is $`\Theta^{S\to T}_{P,x}(y)`$. Substituting the two modulus-datum identities and this underlying-function identity gives the claimed equality. The same $`\alpha`$ works for every choice of $`i,S,T,\mathfrak m,x,y`$ because the half-edge condition supplied it before those choices.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/RallisInner/SharpData.lean#L423-L428)

```lean
lemma IsEdgeFamily.exists_lift_eq_realConv Q : ∃ α : C_c(_, ℂ), ∀ i S T 𝔪 x y,
  lift (pairThetaKer S T (a i n) (a i n')) (modDatum S T 𝔪 x (polyVector _ Q)) y.1 =
  realConv α (modLift S T (a i) P x (k d) (k' d) y) := have ⟨_, _, _, _, _, v⟩ := h.2.2
  (v.lift_isForm_and_eq_realConv _ ⟨Q,
    rfl⟩).imp (by introv m; simpa [h.isArrow_modDatum.1.coe_formLift] using!
    (m _ (pairWeil_integrated _ _ _ _) y.2).2)
```
