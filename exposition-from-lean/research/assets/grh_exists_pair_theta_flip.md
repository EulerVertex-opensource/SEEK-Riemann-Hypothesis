---
type: lemma
title: "Flipping the two spaces in the adelic theta kernel"
status: draft
source:
  kind: note
depends_on: [grh_mem_rat_vectors_hom, grh_map_j_inv, grh_map_j, grh_flip_coords_apply, grh_on_hom_mul_vec, grh_flip_coords_map_omega, grh_gap_exists_theta_omega_map]
uses_definitions: [grh_g_mat, grh_flip_idele, grh_pair_theta, grh_upsilon_u1, grh_flip_coords, grh_space_hom, grh_weil_data, grh_aut_char, grh_std_form_2, grh_space_2, grh_std_map, grh_space_theta, grh_space_omega, grh_g_neg, grh_pair_char, grh_pair_weil]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_pairTheta_flip"
  module: "Lib.Weil.DualPair.Flip"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/Flip.lean"
  lines: "68-79"
  statement_hash: "7be5a91216b0"
  proof_hash: "14daaa30ed96"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_E`$ for its adeles, $`\mathbb A_{E,f}`$ for its finite adeles, and $`\widehat{\mathcal O}_E\subseteq\mathbb A_{E,f}`$ for the subring of elements integral at every finite place. Let $`\alpha\in\mathbb A_{E,f}^{\times}`$ be the finite idele in the Weil datum, and let $`\upsilon_{U(1)}`$ be the [restriction of its splitting character](../definitions/grh_upsilon_u1.md) to the norm-one ideles $`U(1)(\mathbb A_E)`$. Write $`\widehat{[U(1)]}`$ for the [group of continuous circle-valued characters](../definitions/grh_aut_char.md) of $`U(1)(\mathbb A_E)`$ trivial on its rational points.

Let $`n,a`$ be finite index sets, and let $`s:n\to\{\pm1\}`$ and $`t,t':a\to\{\pm1\}`$ satisfy $`t'=-t`$ pointwise. For a sign vector $`u`$, let $`J_{u,\mathbb A}`$ be the [standard adelic form](../definitions/grh_std_form_2.md), with diagonal $`u`$ at every infinite place and the identity at the finite places. Write $`G(E,u)`$ for its adelic unitary group, and identify a group element $`g`$ with its [adelic matrix](../definitions/grh_g_mat.md), again written $`g`$. Take $`c\in\widehat{\mathcal O}_E^{\times}`$ with $`\bar c c=-1`$ in $`\mathbb A_{E,f}`$, and put $`d=\mathfrak f_{c,1}=(1,c\alpha/\bar\alpha)\in\mathbb A_E^{\times}`$, the [flip idele](../definitions/grh_flip_idele.md), with component $`1`$ at each infinite place.

Let $`V,W,V'`$ be framed Hermitian spaces of signs $`t,s,t'`$ on the index sets $`a,n,a`$, respectively. A [framed space](../definitions/grh_space_2.md) $`S`$ of signs $`u`$ carries a Gram matrix $`J_S`$ over $`E`$ and an invertible adelic frame $`x_S`$ with $`x_S^*\iota(J_S)x_S=J_{u,\mathbb A}`$, where $`\iota(J_S)`$ is the diagonal adelic image of $`J_S`$ and $`*`$ denotes conjugate transpose. Suppose $`l\in G(E,t')`$ satisfies

```math
x_{V'}l=\bar d\,x_V.
```

For every $`b\in\widehat{[U(1)]}`$ there exists $`z\in\mathbb C`$ with $`|z|=1`$ such that for every $`a'\in\widehat{[U(1)]}`$, $`f\in\mathcal S(\mathrm{Hom}(V,W))`$, $`g\in G(E,t)`$, $`h\in G(E,s)`$, and $`g'\in G(E,t')`$ with $`g'=lg`$ as adelic matrices, one has

```math
\theta^{W,V'}_{b^{-1}\upsilon_{U(1)}^{|n|},\,(a')^{-1}\upsilon_{U(1)}^{|a|}}(\phi^*f)(h,g')
=z\,\theta^{V,W}_{a',b}(f)(g,h).
```

Here $`\mathcal S`$ is the adelic Weil model of the indicated framed [Hom space](../definitions/grh_space_hom.md), $`\theta^{S,T}_{\chi_1,\chi_2}`$ is the [pair theta kernel](../definitions/grh_pair_theta.md) for framed spaces $`S,T`$ and characters $`\chi_1,\chi_2\in\widehat{[U(1)]}`$, and $`\phi^*f`$ is the image of $`f`$ under the complex-linear [transport](../definitions/grh_std_map.md) $`\phi^*`$ for the [adelic coordinate flip](../definitions/grh_flip_coords.md) $`\mathfrak F_{c,s,t}`$, whose adelic map is $`\phi`$. On coefficient functions this map pulls back along the coordinate map $`\phi(Y)=dJ_{s,\mathbb A}Y^*J_{t,\mathbb A}`$ from the $`W\to V'`$ adelic matrix coordinates to the $`V\to W`$ coordinates.

## Proof

Put $`P=\mathrm{Hom}(V,W)`$ and $`Q=\mathrm{Hom}(W,V')`$, and write $`F`$ for the complex-linear map $`f\mapsto \phi^*f`$ from $`\mathcal S(P)`$ to $`\mathcal S(Q)`$. Let $`K=\rho_{\mathrm{Hom}}(1,l)`$ in the standard adelic unitary group of $`Q`$, where $`\rho_{\mathrm{Hom}}`$ is the action on the Hom space. The [matrix form of this action](grh_on_hom_mul_vec.md) gives $`K\cdot Y=lY`$ for every $`a\times n`$ adelic matrix $`Y`$ in the coordinates of $`Q`$.

We first verify the rational-vector implication needed by the [transport of theta functionals under a coordinate change](grh_gap_exists_theta_omega_map.md). Suppose $`\phi(Y)`$ is a rational vector of $`P`$. By the [description of rational vectors in the Hom space](grh_mem_rat_vectors_hom.md), the matrix $`R=x_W\phi(Y)x_V^{-1}`$ lies in the entrywise diagonal image of the $`n\times a`$ matrices over $`E`$. In the following calculation write $`J_W`$ and $`J_V^{-1}`$ for their entrywise adelic images. By the [adelic formula for the Gram matrix](grh_map_j.md) and the [adelic formula for the inverse Gram matrix](grh_map_j_inv.md),

```math
J_W=(x_W^{-1})^*J_{s,\mathbb A}x_W^{-1},\qquad J_V^{-1}=x_VJ_{t,\mathbb A}x_V^*.
```

The [matrix formula for the coordinate flip](grh_flip_coords_apply.md) and the self-adjointness of $`J_{s,\mathbb A},J_{t,\mathbb A}`$ give $`R^*=\bar d\,(x_V^{-1})^*J_{t,\mathbb A}YJ_{s,\mathbb A}x_W^*`$. Both standard forms square to the identity. Cancelling the frame matrices therefore gives

```math
J_V^{-1}R^*J_W
=\bar d\,x_VJ_{t,\mathbb A}^2YJ_{s,\mathbb A}^2x_W^{-1}
=\bar d\,x_VYx_W^{-1}
=x_{V'}lYx_W^{-1}.
```

The left side lies in the diagonal image of the $`a\times n`$ matrices over $`E`$. Indeed, if $`R`$ is the image of $`R_0`$ over $`E`$, then compatibility of the diagonal embedding with conjugate transpose and multiplicativity of the diagonal embedding identify the left side with the image of $`J_{V,E}^{-1}R_0^*J_{W,E}`$, where $`J_{V,E}`$ and $`J_{W,E}`$ are the Gram matrices of $`V`$ and $`W`$ over $`E`$. A second application of the description of rational vectors in the Hom space, now for $`Q`$, shows that $`K\cdot Y`$ is rational in $`Q`$.

Apply the transport of theta functionals under a coordinate change to $`\mathfrak F_{c,s,t}`$, $`P`$, $`Q`$, and $`K`$, with the identity scalar twist. It gives a complex number $`\zeta`$ with $`|\zeta|=1`$ such that, for every $`v\in\mathcal S(P)`$,

```math
\theta_P(v)=\zeta\,\theta_Q\bigl(\omega_Q(K)Fv\bigr),
```

where $`\theta_P`$ denotes the [theta functional](../definitions/grh_space_theta.md) and $`\omega_P`$ the [adelic Weil representation](../definitions/grh_space_omega.md) of $`P`$, and likewise for $`Q`$. In particular, $`\zeta\ne0`$.

Fix $`b`$, and set $`B=b^{-1}\upsilon_{U(1)}^{|n|}`$ and $`z=B(\det l)/\zeta`$. The character value $`B(\det l)`$ has modulus one, so $`|z|=1`$. Now take $`a',f,g,h,g'`$ as in the statement, and set $`A=(a')^{-1}\upsilon_{U(1)}^{|a|}`$. Under $`t'=-t`$, let $`g^-\in G(E,t')`$ be the image of $`g`$ under the [sign-reversal isomorphism](../definitions/grh_g_neg.md), the element with the same adelic matrix as $`g`$. Since reversing all signs preserves the adelic matrix, the matrix map is multiplicative, and an element is determined by its matrix, the prescribed matrix of $`g'`$ implies $`g'=lg^-`$. Also $`\det g^-=\det g`$.

Write $`U=\rho_{\mathrm{Hom}}(g,h)`$ and $`U'=\rho_{\mathrm{Hom}}(h,g^-)`$. The [intertwining identity for the coordinate flip](grh_flip_coords_map_omega.md), with the [determinant character](../definitions/grh_pair_char.md) expanded, gives

```math
F\bigl(\omega_P(U)f\bigr)=C\,\omega_Q(U')Ff,\qquad
C=\upsilon_{U(1)}^{|n|}(\det g)\,\upsilon_{U(1)}^{|a|}(\det h)^{-1}.
```

Since $`\rho_{\mathrm{Hom}}`$ is a homomorphism, $`KU'=\rho_{\mathrm{Hom}}(h,g')`$. Substituting $`v=\omega_P(U)f`$ into the theta-functional identity, using linearity and the composition law of the representation, yields

```math
\theta_P\bigl(\omega_P(U)f\bigr)
=\zeta C\,\theta_Q\bigl(\omega_Q(\rho_{\mathrm{Hom}}(h,g'))Ff\bigr).
```

By the definitions of $`\theta^{S,T}_{a,b}`$, of the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) $`\omega_{a,b}`$ and of $`\chi_{a,b}`$, the original kernel multiplies the untwisted theta value by $`a'(\det h)b(\det g)^{-1}`$. The flipped kernel multiplies its untwisted theta value by $`B(\det g')A(\det h)^{-1}`$. Multiplicativity of the determinant and of the characters, together with $`g'=lg^-`$, gives

```math
B(\det g')A(\det h)^{-1}
=B(\det l)\,C\,a'(\det h)b(\det g)^{-1}.
```

Multiplying the untwisted identity by $`B(\det l)a'(\det h)b(\det g)^{-1}/\zeta`$ now gives the stated equality. The choice of $`z`$ preceded the choice of $`a',f,g,h,g'`$, so the equality holds with the same $`z`$ for all of them.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/Flip.lean#L68-L79)

```lean
/-- Let V' have signs opposite to V and x_{V'} l = (1, conj(cα/ᾱ))·x_V. For each b some z of
modulus one has θ^{W,V'}_{b⁻¹υ^{rk W}, a'⁻¹υ^{rk V}}(f^φ)(h, lg) = z θ^{V,W}_{a',b}(f)(g,h)
for all a', f, g, h, φ being `flipCoords`. -/
lemma exists_pairTheta_flip V' (l : G E t') (hl : V'.x.1 * l.mat = star (flipIdele c 1).1 • V.x) b :
  ∃ z, ‖z‖ = 1 ∧ ∀ a' f g h g', g'.mat = l.mat * g.mat → pairTheta W V' (b⁻¹ * upsilonU1 ^ card n)
  (a'⁻¹ * upsilonU1 ^ card a) ((flipCoords hc ht).map f) (h, g') =
  z * pairTheta V W a' b f (g, h) :=
  have ⟨z, k, H⟩ := (flipCoords hc ht).exists_theta_omega_map (V.hom W) (W.hom V') (onHom (1, l))
    fun _ ↦ W.mem_ratVectors_hom.2 ∘ .imp' (V.J⁻¹ * ·ᴴ * W.J)
    (by simp_all [← conjTranspose_map_toAdele, V.map_J_inv, W.map_J, flipCoords_apply,
    ← V'.x.1.mul_assoc, conjTranspose_nonsing_inv, ↓onHom_mulVec]) ∘ V.mem_ratVectors_hom.1
  ⟨(b⁻¹ * upsilonU1 ^ card n).1 l.det / z, by simpa, by
    cases ht; intros; have : z ≠ 0 := by grind [norm_zero]
    simp [ext_mat (g' := l * .neg _) (by simpa), *, pairTheta, field, flipCoords_map_omega,
    rep_apply_apply, ← onHom.map_mul, mul_pow]⟩
```
