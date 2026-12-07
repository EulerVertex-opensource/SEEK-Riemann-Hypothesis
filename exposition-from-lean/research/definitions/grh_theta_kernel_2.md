---
type: definition
title: "Theta kernel of the standard definite unitary pair"
status: draft
depends_on: [grh_has_weight, grh_pair_weil_finite, grh_std_space_2, grh_schur_jet, grh_jet_series, grh_space_finite_part, grh_weight_rep, grh_conj_weyl_rep, grh_emb_fin, grh_kernel_2, lib_fischer_pairing, grh_weil_data, grh_is_lift_weight, grh_space_hom, grh_fin_heis_op, grh_weyl_index, grh_pair_weil, grh_poly_vector, grh_space_theta, grh_schur_2, grh_nabla_basis, grh_det_pow_2, grh_schur_det_exp, grh_row_subst]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "thetaKernel"
  module: "Lib.Weil.CompactLift.BranchingPeriod"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/CompactLift/BranchingPeriod.lean"
  lines: "133-141"
  statement_hash: "09e6765b4f83"
  proof_hash: "61241568e48a"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and equipped with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Write $`\Phi`$ for its set of infinite places. Let $`n,n'`$ be finite index sets of cardinalities $`r,r'`$, let $`\kappa:\Phi\to(\mathbb N\to\mathbb N)`$, and let $`e_b,e:\Phi\to\mathbb Z`$. Assume $`r< r'`$ and, for every $`\tau\in\Phi`$, assume that $`\kappa_\tau(h)=0`$ for every natural number $`h`$ with $`r< h< r'`$ and that $`e(\tau)=e_b(\tau)+\kappa_\tau(r)`$, with the last summand viewed as an integer. These conditions say that $`(\kappa,e_b,e)`$ is a [lift weight](grh_is_lift_weight.md) from $`n`$ to $`n'`$.

Take any $`c\in\mathbb C`$. Let $`a,b`$ be continuous circle-valued characters of the norm-one adeles of $`E`$, trivial on the rational norm-one elements. Let $`e_a:\Phi\to\mathbb Z`$ and let $`\psi,\psi'`$ be families of complex-valued multiplicative characters of the residue fields at the finite places of $`E`$, each extended by zero at zero. Assume that $`a`$ has [weight](grh_has_weight.md) $`e_a`$ with tame residue characters $`\psi`$, and that $`b`$ has weight $`e_b`$ with tame residue characters $`\psi'`$. For each of these triples $`(\mu,t,\chi)`$, only finitely many $`\chi_w`$ are nontrivial, and every norm-one adele $`u`$ with integral finite part satisfies

```math
\mu(u)=\left(\prod_{\tau\in\Phi}u_\tau^{t(\tau)}\right)\left(\prod_{w:\,\chi_w\ne 1}\chi_w(\mathrm{red}_w(u_f))\right).
```

Here $`\mathrm{red}_w`$ is reduction at $`w`$. The reductions are units because $`u_f^{-1}=\overline{u_f}`$ is also integral. Let $`K`$ be any subgroup of $`G_f(E,n)`$, where $`G_f(E,m)`$ consists of invertible matrices indexed by $`m`$ over the finite adeles satisfying $`g^*g=1`$.

For $`m=n,n'`$, let $`I_m`$ be the [standard definite space](grh_std_space_2.md), with identity Gram matrix and identity adelic frame. Put $`W=\mathrm{Hom}(I_n,I_{n'})`$ with the Hermitian form and frame of the [Hom space](grh_space_hom.md). Let $`S=\mathcal W_f(W)`$ be the [finite part](grh_space_finite_part.md): the complex subspace of the adelic Heisenberg model $`\mathcal S(W)`$ spanned by the vectors $`\varrho_f(x)\varphi^\circ_W`$ as $`x`$ ranges over finite adelic vectors indexed by $`n'\times n`$, where $`\varrho_f`$ is the [finite Heisenberg operator](grh_fin_heis_op.md) of $`W`$ and $`\varphi^\circ_W`$ is its vacuum vector. Set $`B_m=I_{m,\kappa}`$, the [Weyl index set](grh_weyl_index.md), and $`V_m=\mathbb C^{B_m}`$. An element of $`B_m`$ chooses at each $`\tau`$ a filling from the chosen standard set with row type $`m`$ and $`\kappa_\tau(h)`$ columns of each height $`0\le h<|m|`$.

We write $`k^\theta_c`$ for the theta kernel of the standard definite pair: it is an [abstract theta kernel](grh_kernel_2.md) with parameters $`(n,n',\kappa,e,e_a,K,S)`$, with the following four components.

1. The representation $`\omega`$ of $`G_f(E,n)\times G_f(E,n')`$ on $`S`$ is the [finite adelic Weil representation](grh_pair_weil_finite.md) $`\omega^f_{a,b}`$ for $`I_n,I_{n'},a,b`$. For $`(g,h)`$ in this product, write $`\widehat g=(1,g)`$ and $`\widehat h=(1,h)`$ for the adelic elements with identity archimedean components. Then $`\omega(g,h)`$ is the restriction to $`S`$ of the [determinant-twisted Weil operator](grh_pair_weil.md) $`\omega_{a,b}(\widehat g,\widehat h)`$. This is the Weil operator associated with $`X\mapsto\widehat hX\widehat g^{-1}`$, multiplied by $`a(\det\widehat h)b(\det\widehat g)^{-1}`$.

2. The jet matrix $`\mathcal J_{k^\theta_c}`$, abbreviated $`J`$, is the complex-linear map $`J:S\to\mathrm{Hom}_{\mathbb C}(V_n,V_{n'})`$ defined as follows. For $`f\in S`$, view $`f`$ in $`\mathcal S(W)`$. In the variables $`z_{\tau,i,j}`$ indexed by $`\Lambda=\Phi\times(n'\times n)`$, the [scaled formal theta Taylor series](grh_jet_series.md) $`T_{W,c}f`$ has coefficients

   $`\displaystyle [z^\alpha]T_{W,c}f=\frac{c^{|\alpha|}}{\alpha!}\,\theta_W\bigl(I_W(v_\alpha)f\bigr),\qquad |\alpha|=\sum_{\lambda\in\Lambda}\alpha_\lambda,\qquad \alpha!=\prod_{\lambda\in\Lambda}\alpha_\lambda!.`$

   Here $`\alpha`$ ranges over natural-number multi-indices, $`v_\alpha`$ is the Fock vector that the [polynomial vector map](grh_poly_vector.md) $`v`$ attaches to the monomial $`z^\alpha`$, and $`\theta_W`$ is the [theta functional](grh_space_theta.md) of $`W`$. The operator $`I_W`$ is the integrated Heisenberg representation of $`W`$ (not a standard space): it integrates the archimedean Heisenberg action against the Fock vector. The convention $`c^0=1`$ applies also at $`c=0`$.

   Let $`P=S_\kappa(z)`$ be the [Schur matrix](grh_schur_2.md) of the family of variable matrices $`z_\tau=(z_{\tau,i,j})_{i,j}`$ over $`R=\mathbb C[z_\lambda\mid\lambda\in\Lambda]`$. Write $`b_j=b_j^{R,n,\kappa}`$ and $`b'_i=b_i^{R,n',\kappa}`$ for the [blockwise products of tableau minors](grh_nabla_basis.md) over $`R`$ indexed by $`j\in B_n`$ and $`i\in B_{n'}`$, respectively. Put $`D=\Delta_n^{e^{\mathrm{sch}}}`$, the [product of powers of block determinants](grh_det_pow_2.md) with the [Schur determinant exponents](grh_schur_det_exp.md) $`e^{\mathrm{sch}}=(e^{\mathrm{sch}}_\tau)_{\tau\in\Phi}`$ of $`(n,n',\kappa)`$, and let $`L`$ be the linear combination map $`u\mapsto\sum_{j\in B_n}u_j b_jD`$. Let $`s_L`$ be a chosen section of $`L`$, so $`L(s_L(p))=p`$ for every $`p`$ in the image of $`L`$. The entry in row $`i`$, column $`j`$ is

   $`\displaystyle P_{ij}=\bigl[s_L\bigl(b'_i(zY)\bigr)\bigr]_j.`$

   Here $`f\mapsto f(zY)`$ is the [row substitution](grh_row_subst.md) determined by the family $`z`$ in the Schur matrix, and $`s_L`$ takes a chosen preimage when one exists and an arbitrary value otherwise. The entries of $`P`$ pair with the coefficients of $`T_{W,c}f`$ by the [factorial-weighted pairing](../library/bargmann_hilbert_space_analytic/definitions/lib_fischer_pairing.md), and the resulting matrix acts on column vectors by ordinary matrix multiplication; this matrix is the [entrywise jet](grh_schur_jet.md) $`\mathcal J_\kappa(T_{W,c}f)`$. Thus for $`\xi\in V_n`$ and $`i\in B_{n'}`$,

   $`\displaystyle (J(f)\xi)_i=\sum_{j\in B_n}\left(\sum_{\alpha\in\mathrm{supp} P_{ij}}\alpha!\,[z^\alpha]P_{ij}\,[z^\alpha]T_{W,c}f\right)\xi_j.`$

3. It is required that for every $`\gamma\in U(I_n)(E)`$, $`\delta\in U(I_{n'})(E)`$, $`f\in S`$, and $`\xi\in V_n`$,

   $`\displaystyle J\bigl(\omega(\gamma_f,\delta_f)f\bigr)\bigl(\rho^{I_n}_{\kappa,e}(\gamma)\xi\bigr)=\rho^{I_{n'}}_{\kappa,e_a}(\delta)\bigl(J(f)\xi\bigr).`$

   Here $`\gamma_f,\delta_f`$ are the images under the finite-adelic embedding $`\gamma\mapsto\gamma_f`$. For any map $`t:\Phi\to\mathbb Z`$, the representation $`\rho^{I_m}_{\kappa,t}`$ is the [weight representation](grh_weight_rep.md) for $`I_m`$, obtained by applying the Weyl matrix representation of weight $`(\kappa,t)`$ to the entrywise complex conjugates of the archimedean components, that is, through the [complex-conjugate Weyl representation](grh_conj_weyl_rep.md) $`\overline\rho_{\kappa,t}`$. This equivariance holds for the jet $`J`$ fixed in item 2. Indeed, because $`(\kappa,e_b,e)`$ is a [lift weight](grh_is_lift_weight.md), the [scaling law for the Schur jet of a scaled Taylor series](../assets/grh_schur_jet_jet_series_eq_smul.md) pulls out a common power of $`c`$ from both sides and reduces the identity to $`c=1`$. Pairing both sides with an arbitrary vector $`\eta\in V_{n'}`$ via the [bilinear Schur-jet pairing identity](../assets/grh_dot_product_schur_jet_mul_vec.md) and applying the [theta-value formula for the jet series](../assets/grh_jet_jet_series_eq_theta.md) rewrites $`\sum_i \eta_i \bigl(J(\omega(\gamma_f,\delta_f)f)(\rho^{I_n}_{\kappa,e}(\gamma)\xi)\bigr)_i`$ as $`\theta_W\bigl(I_W(v(P_{\eta,\rho^{I_n}_{\kappa,e}(\gamma)\xi}))\,\omega_{a,b}(\widehat{\gamma_f},\widehat{\delta_f})f\bigr)`$, where $`P_{\eta,\xi}=\sum_{i,j}\eta_i P_{ij}\xi_j`$. Factoring the rational adelic pair $`(\gamma,\delta)`$ into its archimedean and finite parts, [compatibility of the pair-Weil action with integrated vectors](../assets/grh_pair_weil_integrated_all.md) moves $`\omega_{a,b}(\widehat{\gamma_f},\widehat{\delta_f})`$ out as $`\omega_{a,b}(\gamma,\delta)`$ at the cost of applying the inverse real pair-Weil operator $`\omega^{\mathrm{real}}_{e_a,e_b}(\gamma_\infty^{-1},\delta_\infty^{-1})`$ to the Fock vector, and [rational Weil invariance of the theta functional](../assets/grh_pair_weil_of_mem_gamma.md) at $`0`$ cancels $`\omega_{a,b}(\gamma,\delta)`$. By the [real pair-Weil transformation of the Schur coefficient polynomial](../assets/grh_real_pair_weil_schur_coeff_poly.md) (using $`e=e_b+\kappa(r)`$), the inverse real action transforms $`v(P_{\eta,\rho^{I_n}_{\kappa,e}(\gamma)\xi})`$ into $`v\bigl(P_{(\rho^{I_{n'}}_{\kappa,e_a}(\delta))^{\mathsf T}\eta,\,\rho^{I_n}_{\kappa,e}(\gamma^{-1})\rho^{I_n}_{\kappa,e}(\gamma)\xi}\bigr) = v\bigl(P_{(\rho^{I_{n'}}_{\kappa,e_a}(\delta))^{\mathsf T}\eta,\,\xi}\bigr)`$. Re-applying the [theta-value formula](../assets/grh_jet_jet_series_eq_theta.md) and the [bilinear Schur-jet pairing identity](../assets/grh_dot_product_schur_jet_mul_vec.md) recovers $`\sum_i \eta_i \bigl(\rho^{I_{n'}}_{\kappa,e_a}(\delta)(J(f)\xi)\bigr)_i`$ for every $`\eta\in V_{n'}`$, proving item 3.

4. It is required that for every $`f\in S`$ the subgroup

```math
\bigl\{q\in G_f(E,n)\times G_f(E,n')\mid \omega(pq)f=\omega(p)f\text{ for every }p\in G_f(E,n)\times G_f(E,n')\bigr\}
```

is open in the product topology. This is the right stabilizer $`\mathrm{Stab}_R`$ of the orbit map $`p\mapsto\omega(p)f`$, equivalently the subgroup of elements fixing $`f`$. Its openness follows from [existence of open stabilizing levels for the pair-Weil action](../assets/grh_exists_level_pair_weil.md), which gives open subgroups $`K_1\le G_f(E,n)`$ and $`K_2\le G_f(E,n')`$ whose product fixes $`f`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/CompactLift/BranchingPeriod.lean#L133-L141)

```lean
/-- The theta kernel of the definite pair I_n, I_{n′}: finite data 𝒲_f with action `pairWeilFinite`,
each f giving the matrix of jets of T_c f along S_κ. -/
def thetaKernel {ψ ψ'} (ha : a.HasWeight ea ψ) (hb : b.HasWeight eb ψ') K :=
  (⟨pairWeilFinite (stdSpace ..) (stdSpace ..) a b,
  toLin'.1 ∘ₗ schurJet κ ∘ₗ jetSeries _ c ∘ₗ (finitePart _).subtype, fun γ γ' f ↦ by simp [
  weightRep, conjWeylRep, ← dotProduct_eq_iff, @pairWeil_integrated_all E, embFin,
  schurJet_jetSeries_eq_smul hκ c, dotProduct_comm, dotProduct_mulVec, ↓dotProduct_schurJet_mulVec,
  realPairWeil_schurCoeffPoly hκ, -mulVec_mulVec, ← map_mul,
  ← by simpa using fun w ↦ pairWeil_of_mem_Gamma _ _ a b ⟨γ, rfl⟩ ⟨γ', rfl⟩ (integrated _ w f) 0],
  (exists_level_pairWeil a b ·.2 |>.elim fun K ⟨K', _⟩ ↦ isOpen_mono (by simp_all [LE.le, mem_prod,
  Subtype.ext_iff]) (K.prod K').2)⟩ : Kernel n n' κ e ea K _)
```
