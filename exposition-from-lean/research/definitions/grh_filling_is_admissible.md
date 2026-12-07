---
type: definition
title: "Admissibility conditions for filling data"
status: draft
depends_on: [grh_incl_h_fin, grh_filling_kappa, grh_shape_k, grh_filling_g, grh_bessel_degree, grh_tail_scale, grh_bessel_energy, grh_main_energy, lib_unitary_group_hermitian_adelic, grh_volud4, grh_unip_covolume, grh_shape_n, grh_band_const, grh_codim_factor, grh_bessel_coord, grh_packet_const, grh_open_cell_const, grh_frame_scale_prod, grh_filling_2, grh_filling_g_fin, grh_column_dim]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.IsAdmissible"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "301-318"
  statement_hash: "e106536f79c1"
  proof_hash: "62a83fc8f51e"
uses_definitions: [grh_filling_reduction, grh_kf, grh_lat_stabilizer, grh_num_inf_places]
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding $`\Phi_v:E\hookrightarrow\mathbb C`$ inducing each infinite place $`v`$. Fix a shape $`\mathfrak s`$ with $`\rho`$ hyperbolic planes, a finite index set $`J`$ for the summand $`X_0`$, and a distinguished index in $`J`$. Write $`k=|J|`$ for the [number of indices](grh_shape_k.md), $`n=\rho+1`$ for the [number of frame vectors](grh_shape_n.md), and $`r=k+2\rho+1`$. Let $`S`$ be a [filling datum](grh_filling_2.md) for $`E`$ and $`\mathfrak s`$. Write $`V_E^\infty`$ for the infinite places of $`E`$ and $`f=\#\mathrm{Inf}(E)=|V_E^\infty|`$ for their number. Use the real scale $`b\in\mathbb R`$, the prime $`N\in\mathbb N`$, and the different generator $`\varpi\in\mathcal O_E`$ of $`S`$, and let $`g=g_0g_1`$ be the [product](grh_filling_g.md) of its two level primes $`g_0,g_1`$. All products over $`v`$ below run over $`V_E^\infty`$.

Let $`G^{\mathrm{lat}}_f`$ be the [full finite adelic unitary group of the filling in its lattice basis](grh_filling_g_fin.md), and let $`H_f`$ be the finite adelic unitary group of the identity form on $`X_0`$. Write $`\widehat{\mathcal O}_E`$ for the ring of integral finite adeles. Let $`K^{\mathrm{lat}}=G^{\mathrm{lat}}_f\cap\mathrm{GL}_r(\widehat{\mathcal O}_E)`$ be the lattice stabilizer and $`K_0=H_f\cap\mathrm{GL}_k(\widehat{\mathcal O}_E)`$ the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) of $`H_f`$. Let $`\iota:H_f\to G^{\mathrm{lat}}_f`$ be the [inclusion in the lattice basis](grh_incl_h_fin.md): it acts by the given element on $`X_0`$ and fixes the other basis vectors in the standard basis, then expresses the result in the lattice basis. For the sets $`\mathcal P_i`$ of chosen finite places in $`S`$, let

```math
\mathsf G_S=\prod_{i\in\{0,1\}}\prod_{w\in \mathcal P_i}\mathrm{GL}_r(k_w),
```

where $`k_w`$ is the residue field at $`w`$. The reduction $`\mathrm{red}:K^{\mathrm{lat}}\to \mathsf G_S`$ reduces matrix entries at each chosen place. Write $`K(g)=\ker(\mathrm{red})`$, viewed as a subgroup of $`G^{\mathrm{lat}}_f`$ (the principal congruence subgroup), and write $`K_c`$ for the column level of $`S`$ in $`H_f`$.

For the local Bessel system at $`v`$, write $`I_v`$ for its finite nonempty coordinate set and $`\delta_v`$ for its positive degree. Put $`I_S=\prod_v I_v`$, the set of [Bessel coordinate tuples](grh_bessel_coord.md), and let $`\deg S=\prod_v\delta_v`$ be the [Bessel degree](grh_bessel_degree.md). Let $`B\le G^{\mathrm{lat}}_f`$ be the Bessel subgroup acting unitriangularly on the frame $`(e_1,\ldots,e_\rho,z)`$, and let $`\overline B=\mathrm{red}(B\cap K^{\mathrm{lat}})`$. Let $`\mathcal C_S=\Gamma\backslash H_f/K_c`$, where $`\Gamma`$ is the finite adelic image of the rational points of the standard definite unitary group on $`X_0`$. The [column dimension](grh_column_dim.md) is $`\dim_{\mathrm{col}}S=|\mathcal C_S|\,|I_S|`$. Let $`m_r`$ be the mass of the standard rank-$`r`$ Hermitian lattice genus over $`E`$, the sum of the reciprocal automorphism group orders over its classes. Define the [main energy](grh_main_energy.md), the [Bessel energy](grh_bessel_energy.md), the [tail scale](grh_tail_scale.md) $`\tau=\tau_S`$, and the [codimension factor](grh_codim_factor.md) $`\eta`$ by

```math
 d_{\mathrm{main}}=\frac{(\dim_{\mathrm{col}}S)^2}{(\deg S)\, m_r},\qquad
 d_1=|\overline B|\dim_{\mathrm{col}}S,\qquad
 \tau=b^{kf/4},\qquad
 \eta=\left(\frac b g\right)^{kf}(2\tau^2).
```

Write $`D_E=\mathrm{disc}(E)`$ and let $`V_E=2^{r_2}/\sqrt{|D_E|}`$ be the [volume constant](grh_volud4.md) of $`\widehat{\mathcal O}_E`$, where $`r_2`$ is the number of complex places of $`E`$. For the compact unitary volumes use $`u_j=\prod_{i=0}^{j-1}(2\pi^{i+1}/i!)`$. The [band constant](grh_band_const.md) and the [open-cell constant](grh_open_cell_const.md) are

```math
 \Theta_{\mathfrak s}=\frac{u_k}{u_r}\pi^{(2\rho+1)k},\qquad
 c_{G,\mathfrak s}=\frac{u_k}{u_r}\frac{2\pi^k}{(k-1)!}.
```

The [scalars at infinity](grh_filling_kappa.md), the [frame scale product](grh_frame_scale_prod.md), and the [unipotent covolume](grh_unip_covolume.md) are given by

```math
 \kappa_v=\mathrm{Re}\!\left(\frac{g\Phi_v(\varpi)}{2\pi i}\right),\qquad
 \Lambda^{\mathrm{fr}}_S=\prod_v\prod_{a=0}^{\rho}\left(\frac{\kappa_v^{2(\rho-a)}}{N}\right)^{k+2(\rho-a)},
```

```math
 d=\sum_{a=0}^{\rho-1}(a+(k+1)+a),\qquad
 d_{\mathrm{unip}}(S)=\frac{(g^{2d+\rho}/N^k)^f}{V_E^d}\frac{(\sqrt{\sqrt{|D_E|}})^\rho}{\Lambda^{\mathrm{fr}}_S}.
```

The [packet constant](grh_packet_const.md) is

```math
 a_*=|\overline B|\,g^{f\rho(2k+2\rho+1)}\,|\mathcal C_S|\,c_*,\qquad
 c_*=\left(\frac{\pi^k}{(k-1)!\,N^k}\right)^f\sqrt{\sqrt{|D_E|}}\,V_E^k.
```

We say that $`S`$ is admissible if the following thirteen conditions hold.

1. The column level satisfies $`K_c=\iota^{-1}(K(g))`$ as a subgroup of $`H_f`$.
2. The reduction map $`\mathrm{red}:K^{\mathrm{lat}}\to \mathsf G_S`$ is surjective.
3. For every $`v\in V_E^\infty`$, the complex norm satisfies $`|\Phi_v(\varpi)|\le b`$.
4. For every $`v\in V_E^\infty`$, $`1\le |\kappa_v|`$.
5. For every $`v\in V_E^\infty`$, $`|\kappa_v|\le b^{23}`$.
6. The prime $`N`$, viewed as a real number, satisfies $`N\le b^{60n}`$.
7. The band product satisfies

   $`\displaystyle \prod_{v\in V_E^\infty}\left[\Theta_{\mathfrak s}\,b^{7k}\left(\frac{|\kappa_v|^{2\rho+1}}{gN}\right)^{k-n^7}\right]\le (\deg S)^{-1}.`$

   The exponent $`k-n^7`$ is natural-number subtraction, and the filling data ensure $`n^7\le k`$.
8. The scaled Bessel energy satisfies $`\tau^{44}d_1\le d_{\mathrm{main}}`$.
9. The scaled main energy satisfies $`\tau^{18}\eta d_{\mathrm{main}}\le d_1`$.
10. The codimension factor satisfies $`\eta\le 1`$.
11. The number of Bessel coordinate tuples satisfies $`|I_S|\le b^{2kf}`$.
12. The relative index satisfies

    $`\displaystyle \left(\frac{N^k}{b}\right)^f\le [K_0:K_0\cap\iota^{-1}(K^{\mathrm{lat}})].`$

    The right side is the index as a natural number, with the convention that it is zero when there are infinitely many cosets, and it is viewed as a real number in the inequality.
13. The packet constant satisfies

    $`\displaystyle a_*\le \frac{(1+(b^{-1})^9)\,d_{\mathrm{main}}\,(\deg S)\,c_{G,\mathfrak s}^f}{V_E^n}\left(\frac{d_{\mathrm{unip}}(S)\,\Lambda^{\mathrm{fr}}_S}{|I_S|}\right)^2.`$

The numerical inequalities use real arithmetic, with natural counts and parameters cast to real numbers where needed. Real reciprocals and quotients use the convention that the reciprocal of zero and division by zero give zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L301-L318)

```lean
/-- The standing hypotheses: Kc is the preimage of K(g), reduction K → Gq is onto, and size
inequalities hold between b, ϱ, k, the degree, the primes, N, ϖ, dimensions, an index and
the mass. -/
class IsAdmissible where
  columnLevel_eq : S.columnLevel = S.principalLevel.comap S.inclHFin
  reduction_surjective : Function.Surjective S.reduction
  ϖ_le v : ‖Φ v S.ϖ.val‖ ≤ S.b
  one_le_abs_kappa v : 1 ≤ |S.kappa v|
  abs_kappa_le v : |S.kappa v| ≤ S.b ^ 23
  N_le : S.N ≤ S.b ^ (60 * 𝔰.n)
  prod_band_le_inv_deg : ∏ v, 𝔰.bandConst * S.b ^ (7 * 𝔰.k) *
    (|S.kappa v| ^ (2 * 𝔰.ϱ + 1) / (S.g * S.N)) ^ (𝔰.k - 𝔰.n ^ 7) ≤ S.besselDegree⁻¹
  besselEnergy_le : S.tailScale ^ 44 * S.besselEnergy ≤ S.mainEnergy
  mainEnergy_le : S.tailScale ^ 18 * S.codimFactor * S.mainEnergy ≤ S.besselEnergy
  codimFactor_le_one : S.codimFactor ≤ 1
  card_besselCoord_le : card S.BesselCoord ≤ S.b ^ (2 * 𝔰.k * numInfPlaces E)
  le_relIndex : (S.N ^ 𝔰.k / S.b) ^ numInfPlaces E ≤
    (S.latStabilizer.comap S.inclHFin).relIndex (Kf E _)
  packetConst_mul_mass_le : S.packetConst ≤
    (1 + S.b⁻¹ ^ 9) * S.mainEnergy * S.besselDegree * 𝔰.openCellConst ^ numInfPlaces E /
    volÔ E ^ 𝔰.n * (S.unipCovolume * S.frameScaleProd / card S.BesselCoord) ^ 2
```
