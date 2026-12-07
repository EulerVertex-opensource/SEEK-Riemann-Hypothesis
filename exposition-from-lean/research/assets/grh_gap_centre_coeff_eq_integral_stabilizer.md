---
type: lemma
title: "Fourier coefficients of a theta lift as periods over stabilisers"
status: draft
source:
  kind: note
depends_on: [grh_integral_tsum_orbit, grh_gap_theta_term_rat_embed_mul, grh_space_witt, grh_gap_centre_coeff_integral_eq_tsum, grh_rat_embed_injective, grh_continuous_pair_weil, lib_adele_fundamental_domain_volume]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_aut_char, grh_space_hom, grh_g, grh_pair_theta, grh_theta_term, grh_space_quot_measure, grh_quot_mean, grh_std_add_char, grh_rat_embed, grh_space_gamma, grh_subgroup_qms, grh_space_theta, grh_splitting_zero_term, grh_space_u3f1, grh_pair_weil]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.Splitting.centreCoeff_eq_integral_stabilizer"
  module: "Lib.Weil.DualPair.FourierCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/FourierCoefficient.lean"
  lines: "166-175"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md) and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ with distinguished element $`\jmath`$. Let $`n,n_0,m,p`$ be finite index sets, $`W`$, $`W_0`$, $`V`$ [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) of signs $`s`$, $`s_0`$, $`t`$ on $`n`$, $`n_0`$, $`m`$, with Gram matrices $`J_W`$, $`J_V`$, and $`D\in\mathrm{Spl}_p(W,W_0)`$ a [splitting](../definitions/grh_splitting.md). Let $`a,b\in\widehat{[U(1)]}`$ be [automorphic characters](../definitions/grh_aut_char.md), $`f\in\mathcal S(\mathrm{Hom}(W,V))`$ a vector in the vacuum model of the [Hom space](../definitions/grh_space_hom.md), $`g\in G(E,s)`$, and $`y\colon G(E,t)\to\mathbb C`$, where $`G(E,\cdot)`$ is the [adelic unitary group](../definitions/grh_g.md). Write $`\theta^{W,V}_{a,b}(f)`$ for the [pair theta kernel](../definitions/grh_pair_theta.md), $`\theta^D(x;g,h)`$ for the [theta kernel term](../definitions/grh_theta_term.md) of a rational $`m\times p`$ matrix $`x`$, and $`\mu_V`$ for the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) on $`G(E,t)`$. For a function $`F`$ on $`G(E,s)`$ and a $`p\times p`$ matrix $`T`$ over $`E`$, write $`F^D_T(g)`$ for the Fourier coefficient of $`F`$ along the centre of the radical of $`D`$: the [mean](../definitions/grh_quot_mean.md) over adelic $`p\times p`$ matrices $`u`$ modulo the rational matrices of $`\psi_E(\mathrm{tr}(Tu))\,F(\mathsf z_D(u)g)`$, where $`\psi_E`$ is the [standard additive character](../definitions/grh_std_add_char.md) and $`\mathsf z_D(u)`$ is the element of the centre of the unipotent radical of the stabiliser of the isotropic frame $`k`$ of $`D`$ whose matrix is $`1+k_{\mathbb A}(u-u^*)\,C_l`$ (with $`k_{\mathbb A}`$ and $`C_l`$ the adelic frame and coordinate matrices of $`D`$). Write

```math
\Theta(y)(g')=\int_{G(E,t)}\theta^{W,V}_{a,b}(f)(g',h)\,y(h)\,d\mu_V(h)\qquad(g'\in G(E,s))
```

for the lift of $`y`$. Assume that $`y`$ is continuous and that $`D`$ has integrable terms for $`(V,a,b,f,g,y)`$, that is,

```math
\int_{G(E,t)}\sum_{x\in\mathrm{Mat}_{m\times p}(E)}\bigl|\theta^D(x;g,h)\,y(h)\bigr|\,d\mu_V(h)<\infty.
```

Assume moreover that $`y`$ is left invariant under the [image](../definitions/grh_space_gamma.md) $`\Gamma_V`$ of the rational unitary group. Let $`x_0\in\mathrm{Mat}_{m\times p}(E)`$ be such that $`T_0=x_0^*J_Vx_0`$ is invertible, and let $`S\le G(E,t)`$ be the subgroup of the elements $`x_V^{-1}\gamma x_V`$, images under the [rational unitary homomorphism](../definitions/grh_rat_embed.md), of the $`\gamma\in U(J_V)(E)`$ with $`\gamma x_0=x_0`$. Put $`F(h)=\theta^D(x_0;g,h)\,y(h)`$. Then $`F`$ is left invariant under $`S`$, $`F`$ is integrable for the [cutoff-weighted measure](../definitions/grh_subgroup_qms.md) $`\beta_S\mu`$ of $`S`$ (with $`\mu`$ the Haar measure of $`G(E,t)`$), and

```math
\Theta(y)^D_{\jmath T_0}(g)=\int_{G(E,t)}F(h)\,d(\beta_S\mu)(h).
```

## Proof

**Step 0 (setup).** Put $`\Lambda=U(J_V)(E)`$ and $`Y=\mathrm{Mat}_{m\times p}(E)`$. Let $`\Lambda`$ act on $`Y`$ on the left by $`\gamma\cdot z=\gamma z`$ (matrix product). The set $`Y`$ is countable because the number field $`E`$ is countable. Let $`i\colon\Lambda\to G(E,t)`$, $`i(\gamma)=x_V^{-1}\gamma x_V`$, be the [rational unitary homomorphism](../definitions/grh_rat_embed.md). It is a group homomorphism, it is [injective](grh_rat_embed_injective.md), and its range is $`\Gamma_V`$ by the definition of the [image of the rational unitary group](../definitions/grh_space_gamma.md). Let $`\mu`$ be the Haar measure $`\mu_G`$ of $`G(E,t)`$. By the definitions of the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) of $`V`$ and of the [cutoff-weighted measure of a subgroup](../definitions/grh_subgroup_qms.md), $`\mu_V=\beta_{\Gamma_V}\mu`$. Define

```math
k(z,h)=\theta^D(z;g,h)\,y(h)\qquad(z\in Y,\ h\in G(E,t)),\qquad \mathcal O=\{z\in Y: z^*J_Vz=T_0\}.
```

Then $`F=k(x_0,\cdot)`$.

**Step 1 (Claim 1: topology).** *$`G(E,t)`$ is a locally compact, Hausdorff, second-countable topological group, and $`\Gamma_V`$ is a discrete subgroup.*

For a commutative ring $`R`$ with involution and a Hermitian invertible $`B`$, $`U(B)(R)=\{g\in\mathrm{Mat}_m(R): g^*Bg=B\}`$, because $`g^*Bg=B`$ forces $`\det g`$ to be a unit. This is a closed subset of $`\mathrm{Mat}_m(R)`$ when $`R`$ is a Hausdorff topological ring with continuous involution, and the inverse $`g\mapsto B^{-1}g^*B`$ is continuous. Apply this to $`R=\mathbb C`$, $`B=\mathrm{diag}(t)`$ and to $`R=\mathbb A_{E,f}`$, $`B=I_m`$. Since $`\mathbb C`$ and $`\mathbb A_{E,f}`$ are locally compact, Hausdorff and second countable ($`\mathbb A_{E,f}`$ is a restricted product over the countably many finite places), so are the closed subsets $`U(\mathrm{diag}(t))(\mathbb C)`$ and $`U(I_m)(\mathbb A_{E,f})`$. Hence so is the finite product $`G(E,t)`$, which is a topological group.

For discreteness, view $`G(E,t)`$ inside $`\mathrm{Mat}_m(\mathbb A_E)`$, where $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$, and let $`\varphi(h)=x_Vhx_V^{-1}`$. The map $`\varphi`$ is continuous and injective, and $`\varphi(i(\gamma))=\iota_m(\gamma)`$ lies in $`\iota_m(\mathrm{Mat}_m(E))`$. All infinite places of the CM field $`E`$ are complex, so $`\mathbb A_E`$ is the adele ring of $`E`$. By [discreteness of a number field in its adeles](../library/tate_fourier_analysis/assets/lib_adele_fundamental_domain_volume.md), $`\iota(E)`$ is discrete in $`\mathbb A_E`$, so $`\iota_m(\mathrm{Mat}_m(E))`$ is discrete in $`\mathrm{Mat}_m(\mathbb A_E)`$. Given $`\delta=i(\gamma)\in\Gamma_V`$, choose an open $`U\subseteq\mathrm{Mat}_m(\mathbb A_E)`$ with $`U\cap\iota_m(\mathrm{Mat}_m(E))=\{\iota_m(\gamma)\}`$. Then $`\varphi^{-1}(U)`$ is open in $`G(E,t)`$, and by injectivity of $`\varphi`$ it meets $`\Gamma_V`$ only in $`\delta`$. So $`\Gamma_V`$ is discrete.

**Step 2 (Claim 2: measurability).** *For every $`z\in Y`$, $`h\mapsto k(z,h)`$ is continuous, hence Borel measurable.*

By the definition of the [theta kernel term](../definitions/grh_theta_term.md),

```math
\theta^D(z;g,h)=\Bigl(\theta_{H_0}\circ Z_{\mathrm{Hom}(D,V)}\circ\varrho_H(v_z)\Bigr)\bigl(\omega_{a,b}(g,h)f\bigr),
```

with $`v_z=\mathrm{vec}((x_V^{-1}z_{\mathbb A})\tilde k^\vee)`$ fixed. Here the [theta functional](../definitions/grh_space_theta.md) $`\theta_{H_0}`$, the [zero-term map](../definitions/grh_splitting_zero_term.md) $`Z_{\mathrm{Hom}(D,V)}`$ and the [Heisenberg operator](../definitions/grh_space_u3f1.md) $`\varrho_H(v_z)`$ are bounded linear maps, hence continuous. By [joint continuity of the twisted Weil representation](grh_continuous_pair_weil.md), $`h\mapsto\omega_{a,b}(g,h)f`$ is continuous into $`\mathcal S(H)`$. So $`h\mapsto\theta^D(z;g,h)`$ is continuous. Since $`y`$ is continuous, so is the product $`k(z,\cdot)`$.

**Step 3 (Claim 3: equivariance).** *$`k(\gamma z,i(\gamma)h)=k(z,h)`$ for $`\gamma\in\Lambda`$, $`z\in Y`$, $`h\in G(E,t)`$.*

By [covariance of the theta kernel term](grh_gap_theta_term_rat_embed_mul.md) (with source $`W`$, base $`W_0`$, and target $`V`$), $`\theta^D(\gamma z;g,i(\gamma)h)=\theta^D(z;g,h)`$. Since $`i(\gamma)\in\Gamma_V`$ and $`y`$ is left $`\Gamma_V`$-invariant, $`y(i(\gamma)h)=y(h)`$. Multiply.

**Step 4 (Claim 4: stabiliser and orbit).** *$`i(\mathrm{Stab}_\Lambda(x_0))=S`$, and for every $`z\in Y`$, $`z\in\mathcal O`$ if and only if $`x_0\in\Lambda\cdot z`$.*

The first assertion is the hypothesis defining $`S`$: $`S`$ consists exactly of the $`i(\gamma)`$ with $`\gamma\in\Lambda`$ and $`\gamma x_0=x_0`$.

(a) *Unitary elements preserve Gram matrices.* For $`\gamma\in\Lambda`$ and $`A,B\in\mathrm{Mat}_{m\times p}(E)`$, $`(\gamma A)^*J_V(\gamma B)=A^*(\gamma^*J_V\gamma)B=A^*J_VB`$.

(b) *An invertible Gram matrix gives a left inverse.* If $`z^*J_Vz=T_0`$ with $`T_0`$ invertible, then $`L_z=T_0^{-1}z^*J_V`$ satisfies $`L_zz=I_p`$.

Suppose $`z\in\mathcal O`$. By (b), both $`z`$ and $`x_0`$ have left inverses, and $`z^*J_Vz=T_0=x_0^*J_Vx_0`$. By [Witt's theorem for frames in a Hermitian space](grh_space_witt.md), there is $`\gamma\in U(J_V)(E)=\Lambda`$ with $`\gamma z=x_0`$, that is, $`x_0\in\Lambda\cdot z`$. Conversely, if $`x_0=\gamma z`$ with $`\gamma\in\Lambda`$, then (a) gives $`T_0=x_0^*J_Vx_0=z^*J_Vz`$, so $`z\in\mathcal O`$.

**Step 5 (unfolding).** Apply [the unfolding of an orbit sum over the image of a stabilizer](grh_integral_tsum_orbit.md). Its data are the group $`\Lambda`$, the group $`G(E,t)`$ with its Borel structure (Claim 1), the countable $`\Lambda`$-set $`Y`$, the injective homomorphism $`i`$, the discrete subgroup $`\Gamma_V=i(\Lambda)`$ (Claim 1), the subgroup $`S`$, the Haar measure $`\mu`$, the set $`\mathcal O\subseteq Y`$, the function $`k`$ and the point $`x_0`$. Measurability is Claim 2, equivariance is Claim 3, and the stabiliser and orbit conditions are Claim 4. The integrability hypothesis of the target is exactly the first alternative,

```math
\int_{G(E,t)}\sum_{z\in Y}\lVert k(z,h)\rVert\,d(\beta_{\Gamma_V}\mu)(h)<\infty,
```

because $`\beta_{\Gamma_V}\mu=\mu_V`$. The lemma gives three conclusions. First, $`F(sh)=F(h)`$ for $`s\in S`$, the first assertion of the target. Second, $`F`$ is $`\beta_S\mu`$-integrable, the second assertion. Third, the termwise identity

```math
\sum_{z\in\mathcal O}\int_{G(E,t)}\theta^D(z;g,h)\,y(h)\,d\mu_V(h)=\int_{G(E,t)}F(h)\,d(\beta_S\mu)(h).
```

**Step 6 (conclusion).** By the [sum formula for Fourier coefficients of a theta lift](grh_gap_centre_coeff_integral_eq_tsum.md) with $`\beta=T_0`$, which uses the continuity of $`y`$ and the same integrability hypothesis,

```math
\Theta(y)^D_{\jmath T_0}(g)=\sum_{\substack{z\in Y\\ z^*J_Vz=T_0}}\int_{G(E,t)}\theta^D(z;g,h)\,y(h)\,d\mu_V(h).
```

The index set is $`\mathcal O`$. Both sums are unconditional sums over the same set with the same summands, under the same conventions (a non-summable family has sum zero, a non-integrable integrand has integral zero). So the right side equals the left side of Step 5's identity. Hence $`\Theta(y)^D_{\jmath T_0}(g)=\int F\,d(\beta_S\mu)`$, the third assertion. $`\square`$

## Formalization

```lean
lemma centreCoeff_eq_integral_stabilizer {x₀} (h₀ : IsUnit (x₀ᴴ * V.J * x₀)) {S : Subgroup _} (hS :
  ∀ k, k ∈ S ↔ ∃ γ, γ.1.1 * x₀ = x₀ ∧ V.ratEmbed γ = k) (hy : Continuous y := by fun_prop)
  (hΓ : V.Γ.FixesLeft y := by simp) : let F h := D.thetaTerm V a b f g x₀ h * y h
  S.FixesLeft F ∧ Integrable F S.qms ∧ D.centreCoeff (H.j • (x₀ᴴ * V.J * x₀))
        (∫ h, pairTheta W V a b f ⟨·, h⟩ * y h ∂V.quotMeasure) g = ∫ h, F h ∂S.qms :=
```
