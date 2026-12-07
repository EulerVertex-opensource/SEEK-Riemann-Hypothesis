---
type: lemma
title: "Determinant-character action on the block-inclusion datum"
status: draft
source:
  kind: note
depends_on: [grh_mod_datum_vac_vector, grh_pair_weil_mod_datum_single, grh_mu0_has_weight, grh_splitting_char_u1_weights, grh_upsilon_u1_det_of_mem_kf]
uses_definitions: [grh_data_level_places, grh_incl_y, grh_theta_kernel_y, grh_upsilon_y, grh_lift_tame, grh_lift_char, grh_data_w, grh_lift_tame_part, grh_aux_pair, grh_aux_pair_2, grh_parameters_2, grh_data_2, grh_data_tame_char, grh_data_e, grh_data_y, grh_space_y, grh_chain_char, grh_data_u1d52a, grh_level_modulus, grh_rank_twist, grh_pair_theta_ker, grh_pair_weil, grh_vacuum_datum, grh_mod_datum, grh_pair_char, grh_incl_matrix, grh_splitting_char, grh_has_weight]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.thetaKernelY_omega_upsilonY"
  module: "New.Seesaw.GradingsOfY"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GradingsOfY.lean"
  lines: "52-62"
  statement_hash: "d620e822e0cf"
  proof_hash: "223da0150db0"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$, $`\vartheta`$ a [tame character](../definitions/grh_data_tame_char.md) of $`D`$, and $`j\in\mathbb N`$. Let $`E`$ be the [CM field](../definitions/grh_data_e.md) of $`D`$, and let $`B=I_{Y_j}`$ and $`B'=I_{Y_{j+1}}`$ be the [basis index sets](../definitions/grh_data_y.md). Write $`S=Y_j`$ and $`T=Y_{j+1}`$ for the corresponding [chosen framed Hermitian spaces](../definitions/grh_space_y.md). Let $`\iota\colon B\hookrightarrow B'`$ be the [first-summand inclusion](../definitions/grh_incl_y.md). For a coefficient ring $`R`$, let $`C_R=P_\iota`$ be the $`B'\times B`$ matrix of $`\iota`$ over $`R`$, whose column at $`b`$ is the standard basis vector at $`\iota(b)`$.

Let $`I=I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}`$ be the disjoint union of the chosen and twist index sets of the [level places](../definitions/grh_data_level_places.md) $`\mathsf P_\vartheta`$. For $`x\in I`$, write $`w_x`$ for its finite place and $`k_{w_x}`$ for the residue field there. Thus the family includes the chosen places and the places of the finite set $`Q`$ of $`\vartheta`$. Let $`\psi_w=\psi^Y_{\vartheta,j,w}`$ be the [tame residue-field character](../definitions/grh_lift_tame.md) at $`w`$ for the [chain character](../definitions/grh_chain_char.md) $`\nu=\mu^0_{j+1}\vartheta^{j+1}`$, and put $`\psi_x=\psi_{w_x}`$. Let $`\Omega`$ be the representation of the [theta kernel](../definitions/grh_theta_kernel_y.md) $`\mathcal K^Y_{\vartheta,j}`$ on $`\mathcal S(\mathrm{Hom}(S,T))`$, and let $`\Upsilon=\Upsilon^Y_{\vartheta,j}`$ be the [vacuum datum](../definitions/grh_upsilon_y.md) named by the characteristic function of $`C_{\mathcal O_E/\mathfrak m}`$, where $`\mathfrak m`$ is the product of the prime ideals at the places $`w_x`$.

Take $`h\in K_0(E,B)`$ and $`h'\in K_0(E,B')`$, where $`K_0(E,A)`$ is the stabilizer of the standard integral lattice in the finite adelic unitary group on coordinates $`A`$. Take families $`g=(g_x)_{x\in I}`$ and $`g'=(g'_x)_{x\in I}`$ with $`g_x\in\mathrm{GL}_B(k_{w_x})`$ and $`g'_x\in\mathrm{GL}_{B'}(k_{w_x})`$. Assume that the simultaneous reduction of $`h`$ at the places $`w_x`$ is $`g`$, that the simultaneous reduction of $`h'`$ there is $`g'`$, and that for every $`x\in I`$,

```math
g'_x C_{k_{w_x}}=C_{k_{w_x}}g_x.
```

Then, with $`1`$ denoting the respective archimedean identity elements,

```math
\Omega\bigl((1,h),(1,h')\bigr)\Upsilon
=\left(\prod_{x\in I}\frac{\psi_x(\det g'_x)}{\psi_x(\det g_x)}\right)\Upsilon.
```

## Proof

Put $`R=\mathcal O_E/\mathfrak m`$ and let $`A=\mathrm{red}_{\mathfrak m}(h)`$ and $`A'=\mathrm{red}_{\mathfrak m}(h')`$ be the invertible matrices over $`R`$ obtained by the reduction modulo $`\mathfrak m`$. The ideal of the [level modulus](../definitions/grh_data_u1d52a.md) $`\mathfrak m_{\mathsf P_\vartheta}(1)`$ is $`\mathfrak m`$ by the definition of the [level modulus of a datum of places](../definitions/grh_level_modulus.md), with exponent one and the twist places included. The map $`x\mapsto w_x`$ is injective because the level places are apart. Hence matrix equality detected by reduction at distinct finite places says that matrices over $`R`$ agree if they agree after entrywise reduction at every $`w_x`$.

By the compatibility of modulus reduction with reduction at a finite place and the two reduction hypotheses, the images of $`A`$ and $`A'`$ over $`k_{w_x}`$ are $`g_x`$ and $`g'_x`$. Entrywise reduction preserves matrix products and inverses of invertible matrices. It also sends $`C_R`$ to $`C_{k_{w_x}}`$, since inclusion matrices commute with entrywise ring homomorphisms. The image of $`A'^{-1}C_R A`$ at $`w_x`$ is therefore $`(g'_x)^{-1}C_{k_{w_x}}g_x`$, which equals $`C_{k_{w_x}}`$ by the assumed intertwining identity. Here, by column selection by right matrix multiplication, $`g'_xC_{k_{w_x}}`$ is the submatrix of $`g'_x`$ obtained by keeping all rows and selecting columns along $`\iota`$. Matrix extensionality now gives

```math
A'^{-1}C_R A=C_R.
```

Let $`a=\nu\,\upsilon_{U(1)}^{\lfloor |B|/2\rfloor}`$ and $`b=\nu\,\upsilon_{U(1)}^{\lfloor |B'|/2\rfloor}`$ be the [rank twists](../definitions/grh_rank_twist.md) of $`\nu`$. These multiply $`\nu`$ by the restricted splitting character $`\upsilon_{U(1)}`$ to the powers $`\lfloor |B|/2\rfloor`$ and $`\lfloor |B'|/2\rfloor`$, respectively. By the definitions of $`\mathcal K^Y_{\vartheta,j}`$ and of the [pair theta kernel](../definitions/grh_pair_theta_ker.md) $`\mathcal K^{S,T}_{a,b}`$, the representation $`\Omega`$ is the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) $`\omega_{a,b}`$ for $`S,T`$. Let $`\mathbf 1_{C_R}`$ take value $`1`$ at $`C_R`$ and $`0`$ elsewhere. By the definitions of $`\Upsilon`$ and of the [vacuum datum](../definitions/grh_vacuum_datum.md) $`\Psi\otimes\varphi^\circ`$, and by [the modulus datum at the Gaussian vacuum](grh_mod_datum_vac_vector.md), the image of $`\Upsilon`$ in the ambient Weil model is the [modulus datum](../definitions/grh_mod_datum.md) $`v\otimes\mathbf 1_{C_R}\otimes\varphi^\circ`$ with archimedean input $`v`$ the Fock vacuum. Apply the [action of integral finite unitary elements on a single residue-class datum](grh_pair_weil_mod_datum_single.md) with both matrix labels equal to $`C_R`$. The equality just proved is its matrix hypothesis. Thus, for $`p=((1,h),(1,h'))`$, the action sends $`\Upsilon`$ to $`\chi_{a,b}(p)\,\Upsilon`$, where $`\chi_{a,b}`$ is the [pair character](../definitions/grh_pair_char.md).

Put $`r=j+1`$. By the [weight and tame part](grh_mu0_has_weight.md) of $`\mu_r^0`$, its weight is $`-w_r`$ and its tame part is $`\omega^r`$. The character $`\vartheta^r`$ has weight zero and tame part equal to the $`r`$th power of that of $`\vartheta`$. Multiplying the two weight formulas gives $`\nu`$ weight $`-w_r`$ and tame part $`(\psi_w)_w`$, the [tame part of the lift](../definitions/grh_lift_tame_part.md). It is trivial off the range of $`x\mapsto w_x`$ by the requirement $`\psi_w=1`$ off the level places in the [auxiliary pair](../definitions/grh_aux_pair.md) $`O_{\vartheta^{j+1},j+1}`$, since taking the power retains the same set $`Q`$. Since $`B`$ and $`B'`$ are finite, [parts 1, 3–5 of the rank-twist formula](grh_splitting_char_u1_weights.md) apply to $`\nu`$. The powers of $`\upsilon_{U(1)}`$ have trivial tame part, so $`a`$ and $`b`$ both have tame part $`(\psi_w)_w`$.

For $`k=h`$ or $`h'`$, put $`u=\det(1,k)`$. Both $`k`$ and $`k^{-1}`$ preserve the standard integral lattice, so $`u_f`$ and $`u_f^{-1}`$ are integral. Every infinite component of $`u`$ is $`1`$. The [splitting-character formula on integral units](../definitions/grh_splitting_char.md) therefore gives $`\upsilon_{U(1)}(u)=\prod_{v\mid\infty}u_v/|u_v|=1`$, as in [triviality on determinants of lattice stabilizers](grh_upsilon_u1_det_of_mem_kf.md). Thus $`a(\det(1,h'))=\nu(\det(1,h'))`$ and $`b(\det(1,h))=\nu(\det(1,h))`$. In the [weight and tame-part formula](../definitions/grh_has_weight.md) for $`\nu`$, the infinite factor is $`1`$. Since $`u_f`$ reduces to a unit at every finite place, the factors off the level places are also $`1`$. The places $`w_x`$ are distinct, and reduction commutes with the determinant, giving $`\det g'_x`$ for $`h'`$ and $`\det g_x`$ for $`h`$. Hence

```math
a(\det(1,h'))=\prod_{x\in I}\psi_x(\det g'_x),\qquad
b(\det(1,h))=\prod_{x\in I}\psi_x(\det g_x).
```

By the definition of $`\chi_{a,b}`$, the scalar is the first character value times the inverse of the second. Each $`\det g_x`$ is a unit, and its character value is nonzero because the character sends a unit and its inverse to values whose product is $`1`$. The quotient of the two finite products is therefore the product of the pointwise quotients, as claimed.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GradingsOfY.lean#L52-L62)

```lean
/-- Let k, k' in K₀ for Y_j, Y_{j+1} have reductions g, g' with g'(1;0) = (1;0)g at all chosen
places and places of Q. Then (k, k') multiplies `Data.upsilonY` by ∏ ψ(det g')/ψ(det g) over
these places, ψ = `Data.liftTame`. -/
lemma Data.thetaKernelY_omega_upsilonY {k k' g g'} (e : reduceFamily _ k = g) (e' :
  reduceFamily (D.levelPlaces ϑ).placeAt k' = g') (h : ∀ x, (g' x).1.submatrix id (D.inclY j) =
  inclMatrix _ (D.inclY j) * (g x).1) : (thetaKernelY ϑ j).ω ((1, k), 1, k') (upsilonY ϑ j) =
  (∏ x, liftTame ϑ j _ (g' x).1.det / liftTame ϑ j _ (g x).1.det) • upsilonY ϑ j := by
  subst_vars; simp [upsilonY, ← modDatum_vacVector]
  rw [pairWeil_modDatum_single _ _
    ((Modulus.matrix_ext_modulusResidue (D.levelPlaces ϑ).apart.1).2 fun x ↦ ?_)]
  simp [D.hasWeight_liftChar.hasWeight_rankTwist.apply_det_eq_prod (auxPair ..).apart.1
    (AuxPair.tame_eq_one _), -_root_.mul_inv_rev]; rfl
  simp [← map_inv, map_inclMatrix]
  erw [← h, ← mul_inclMatrix]; simp [reduceFamily]
```
