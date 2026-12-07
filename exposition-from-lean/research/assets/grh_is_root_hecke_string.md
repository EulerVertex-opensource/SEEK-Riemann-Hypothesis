---
type: lemma
title: "A string of Hecke roots from the normalized Galois representation"
status: draft
source:
  kind: note
depends_on: [grh_chi_one_inv_spec, grh_isotypic_is_eigenform, grh_attached_gal_rep, grh_has_hecke_poly_at_iff_local_form_rep, grh_is_root_string_of_norm, grh_is_unitary_local_form_rep, grh_spherical_compat_std, grh_card_res_field, grh_fin_place_is_place_over_place_over, grh_gap_inst_weil_data_e, grh_is_root_of_is_root_charpoly]
uses_definitions: [grh_has_hecke_poly_at, grh_rank_diff, grh_aux_pair_a, grh_chi_one_inv, grh_frob_value, grh_padic_iso, grh_parameters_2, grh_data_2, grh_aux_pair_2, grh_std_space_2, grh_aux_pair_kappa, grh_aux_pair_det_exp, grh_isotypic_gal_rep, grh_hecke_split, grh_place_over, grh_poly_kills_at, grh_af, grh_at_split, grh_data_e, grh_is_frob_2, grh_is_place_over_2, grh_space_char, grh_space_forms, grh_stably_unram, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isRoot_hecke_string"
  module: "New.Selmer.HeckeString"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/HeckeString.lean"
  lines: "52-62"
  statement_hash: "17c3612ef7ed"
  proof_hash: "b45347aee533"
---

## Statement

Let $`\ell`$ be prime and fix the chosen field isomorphism $`\iota_\ell\colon\mathbb C\to\overline{\mathbb Q}_\ell`$. Let $`P`$ be an admissible parameter pair, let $`D`$ be an admissible datum over $`P`$, and set $`E=E_D`$, with its fixed embedding in $`\Omega=\overline{\mathbb Q}`$. Let $`r`$ and $`n`$ be finite index sets with $`n`$ nonempty, and let $`O`$ be an auxiliary pair over $`E`$ indexed by $`r,n`$. Write $`R=|r|`$ and $`N=|n|`$, so $`R<N`$ by the rank inequality for the auxiliary pair.

On the standard definite Hermitian space $`I_n=I_{\bullet}(E,n)`$, let $`x`$ be an isotypic subspace of the complex algebraic modular forms of weight $`(\kappa_O,e_O)`$, where $`\kappa_O`$ is the mixed weight of $`O`$. Thus $`x`$ is cut out by a system of spherical Hecke eigenvalues at all but finitely many split places. Let $`f`$ be a form in this space of forms and assume $`f\in x`$ and $`f\ne0`$. Write $`\rho_x`$ for the representation $`\mathrm{Gal}(\Omega/E)\to\mathrm{GL}_n(\overline{\mathbb Q}_\ell)`$ chosen for this isotypic subspace, and let $`\theta`$ be the normalizing character of $`O`$. Assume that for every $`g\in\mathrm{Gal}(\Omega/E)`$, the matrix $`\theta(g)\rho_x(g)`$ has eigenvalue $`1`$.

Let $`w`$ be a finite place of $`E`$ with $`\bar w\ne w`$, let $`S\in\mathbb C[X]`$, and let $`i\in\mathbb N`$. Assume $`\ell\notin\mathfrak p_w`$, where $`\mathfrak p_w`$ is the prime ideal of $`\mathcal O_E`$ corresponding to $`w`$, and assume that $`f`$ has Hecke polynomial $`S`$ at $`w`$ in the sense of the split-place Hecke-polynomial condition. This means that $`f`$ is fixed by the subgroup of the standard finite adelic lattice stabilizer supported at $`w,\bar w`$, and that there is a sequence $`(t_j)_{j\in\mathbb N}`$ in $`\mathbb C`$ with $`T_{w,j}f=t_jf`$ for every $`j\in\mathbb N`$ and

```math
S(X)=\sum_{j=0}^{N}(-1)^j q^{\binom{j}{2}}t_jX^{N-j},\qquad q=|\mathcal O_E/\mathfrak p_w|.
```

Here $`T_{w,j}`$ is the split Hecke operator.

Let $`a=a_O`$, let $`\upsilon`$ be the splitting character in the Weil data of $`E`$, and put $`\chi=\mathrm{BC}(a)\upsilon^{-R}`$, where $`\mathrm{BC}(a)(z)=a(z/\bar z)`$. Set $`\nu=\chi(\varpi_w)(\sqrt q)^R`$, the Frobenius value of $`a`$ at $`w`$ for rank $`R`$, where $`\chi(\varpi_w)`$ denotes the value at the finite idele with the chosen uniformizer at $`w`$ and component $`1`$ elsewhere. If $`i<N-R`$, then

```math
S(\nu q^i)=0.
```

## Proof

Let $`s_D`$ be the tower exponent of $`D`$, so $`E=E_D=E(P,s_D)`$ by [Definition A.351](../definitions/grh_data_e.md). Use the CM type and the Weil datum $`\mathcal W_E`$ supplied by $`P`$ at $`s_D`$ ([Definition A.513](../definitions/grh_chi_one_inv.md) and [Weil data on the cyclotomic field of the parameters](grh_gap_inst_weil_data_e.md)). The Weil datum includes a primitive $`5040`$th root of unity in $`E`$ by [Definition A.85](../definitions/grh_weil_data.md), so $`E`$ is stably unramified in the sense of [Definition A.111](../definitions/grh_stably_unram.md).

Let $`A=A_{\mathrm{over}}(w)`$ be the chosen valuation ring of $`\Omega`$ lying over $`w`$ ([The chosen valuation subring of the algebraic closure lies over the given finite place](grh_fin_place_is_place_over_place_over.md)), and write $`\kappa_A=A/\mathfrak m_A`$. The ring $`A`$ contains $`\mathcal O_E`$ because it contains $`\mathbb Z`$ and is integrally closed in $`\Omega`$ [Neukirch, *Algebraic Number Theory*, Ch. II, §3, p. 121]. By [Definition A.204](../definitions/grh_is_place_over_2.md), $`\mathfrak m_A\cap\mathcal O_E=\mathfrak p_w`$, so reduction embeds $`\mathcal O_E/\mathfrak p_w`$ in $`\kappa_A`$. Reduction sends $`\ell`$ to a nonzero element, so $`\ell`$ is a unit of $`A`$ and $`v_A(\ell)=1`$.

Every monic polynomial of positive degree over $`\kappa_A`$ lifts to a monic polynomial over $`A`$. The lift has a root in $`\Omega`$ since $`\Omega`$ is algebraically closed. This root is integral over $`A`$, so it lies in $`A`$ and reduces to a root of the original polynomial. Thus $`\kappa_A`$ is algebraically closed. The embedded field $`\mathcal O_E/\mathfrak p_w`$ has $`q=p^d`$ elements for a prime $`p`$ and $`d\ge1`$, so $`\kappa_A`$ has characteristic $`p`$. The map $`x\mapsto x^q`$ is the $`d`$-fold iterate of the characteristic-$`p`$ Frobenius endomorphism. It is injective as a field homomorphism and surjective because $`X^q-y`$ has a root in $`\kappa_A`$ for every $`y\in\kappa_A`$. It fixes the embedded field because every nonzero element of that field has $`(q-1)`$st power $`1`$. Since $`\Omega/E`$ is normal algebraic, the residue-action map from the decomposition group at $`A`$ onto $`\mathrm{Aut}(\kappa_A/(\mathcal O_E/\mathfrak p_w))`$ is surjective [Neukirch, *Algebraic Number Theory*, Ch. II, Proposition (9.9), p. 172]. Choose $`\sigma`$ lifting $`x\mapsto x^q`$ and put $`g=\sigma^{-1}`$. Then $`g`$ is a geometric Frobenius lift at $`A`$ by [Definition A.203](../definitions/grh_is_frob_2.md) applied to $`\sigma`$.

Write $`(H_v)_v`$ for the chosen system of Hecke polynomials of $`x`$. The standard space has identity adelic point and all signs $`1`$ by [Definition A.121](../definitions/grh_std_space_2.md). Since $`E`$ is stably unramified, [Lemma A.190](grh_isotypic_is_eigenform.md) applies to $`f\in x`$ with $`f\ne0`$ and shows that the underlying function of $`f`$ is an eigenform for $`(H_v)_v`$. With the same standard space, the given embedding, the nonempty index set $`n`$, and $`\mathcal W_E`$, [Lemma A.192](grh_attached_gal_rep.md) shows that $`\rho_x`$ is attached to $`(H_v)_v`$.

Let $`S_\ell`$ be obtained by applying $`\iota_\ell`$ to the coefficients of $`S`$. The split-place Hecke-polynomial hypothesis says in particular that $`K_w`$ fixes $`f`$, as required by [Spherical local–global compatibility for Galois representations of definite unitary groups in every positive rank](grh_spherical_compat_std.md). Apply its split-place clause to $`\rho_x`$, $`f`$, $`S`$, $`A`$, and $`g`$. Since $`\ell`$ is a unit in $`A`$, this gives

```math
S_\ell(\rho_x(g))=0.
```

Both $`a_O`$ and $`\upsilon`$ take values on the unit circle ([Definitions A.414](../definitions/grh_aux_pair_a.md) and [A.85](../definitions/grh_weil_data.md)), so $`|\chi(\varpi_w)|=1`$ by [Twisted base change of an automorphic character](../definitions/grh_space_char.md). In particular, $`\nu=\chi(\varpi_w)(\sqrt q)^R`$ is nonzero because $`q>0`$. The normalizing character is $`\theta=\chi_{O,\ell}^{-1}`$ ([Definition A.513](../definitions/grh_chi_one_inv.md)). Since $`g^{-1}`$ induces the $`q`$-power map, the Frobenius formula in [Lemma A.514](grh_chi_one_inv_spec.md) with exponent $`1`$ gives $`\theta(g)=\iota_\ell(\nu^{-1})`$. Thus $`\theta(g)^{-1}=\iota_\ell(\nu)`$. By hypothesis there is a nonzero vector $`u`$ with $`\theta(g)\rho_x(g)u=u`$, hence $`\rho_x(g)u=\iota_\ell(\nu)u`$. Applying the matrix polynomial to $`u`$ gives

```math
0=S_\ell(\rho_x(g))u=S_\ell(\iota_\ell(\nu))u=\iota_\ell(S(\nu))u.
```

Since $`u\ne0`$ and $`\iota_\ell`$ is injective, $`S(\nu)=0`$.

Now regard $`f`$ as a vector in the local representation of $`\mathrm{GL}_N(E_w)`$ on the form space. This representation is obtained by restricting right translation along the split-place homomorphism ([Homomorphism into the finite adelic unitary group at a split place](../definitions/grh_at_split.md)) and relabelling the matrix indices. The split-place homomorphism is continuous in the restricted-product topology of [Definition A.98](../definitions/grh_af.md) because its two varying components are continuous and all other components are the identity. The relabelling permutes matrix coordinates and is continuous. Each form has an open right stabilizer (Algebraic modular forms of weight $`\kappa`$ on a definite unitary space [↗](../definitions/grh_space_forms.md)), whose preimage under the continuous map defining the local action is open. Thus the local representation is smooth. Its chosen positive definite form is invariant under the local action by [Invariance of the chosen positive definite form on algebraic modular forms under the local action](grh_is_unitary_local_form_rep.md). By [Hecke polynomials in the local representation at a split place](grh_has_hecke_poly_at_iff_local_form_rep.md), $`f`$ is fixed by $`\mathrm{GL}_N(\mathcal O_{E_w})`$, is an eigenvector for every local Hecke operator, and has $`S`$ as the polynomial of its local eigenvalue sequence. Here $`f\ne0`$ and $`N>0`$. By [Cardinality of the residue field at a finite place](grh_card_res_field.md), the residue field of $`E_w`$ has cardinality $`q`$.

Since $`|\chi(\varpi_w)|=1`$, we have $`|\nu|^2=q^R`$. The rank inequality $`R<N`$ of [Definition A.409](../definitions/grh_aux_pair_2.md) gives $`R+(N-R)=N`$, and therefore

```math
|\nu|^2q^{N-R}=q^N.
```

Apply [A norm criterion for strings of roots of a spherical Hecke polynomial](grh_is_root_string_of_norm.md) to this smooth unitary representation, the nonzero spherical Hecke eigenvector $`f`$, the root $`\nu`$ of $`S`$, and the length $`N-R`$. It gives $`S(\nu q^i)=0`$ for every $`i\in\mathbb N`$ with $`i<N-R`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/HeckeString.lean#L52-L62)

```lean
/-- Let every g have eigenvalue 1 on the normalised representation of the eigenform f. At a
split w ∤ ℓ of prime norm q where f has Hecke polynomial S, the numbers ν q^i, i < n − r,
are roots of S, ν = `AutChar.frobValue` of `AuxPair.a`. -/
lemma isRoot_hecke_string {w hw S i} (hℓ : ↑ℓ ∉ w.1) (hS : HasHeckePolyAt f.1 w hw S) :
  i < O.rankDiff → S.IsRoot (O.a.frobValue r w * w.q ^ i) := by
  obtain ⟨⟨s, b⟩, y, _, e, a⟩ := w.isPlaceOver_placeOver.exists_isFrob (AbsGal D),
    hasHeckePolyAt_iff_localFormRep.1 hS
  exact isRoot_string_of_norm isUnitary_localFormRep y h₀ e a (.of_map (by
    simpa [↓chiOneInv_spec w.isPlaceOver_placeOver hℓ 1, b] using
      isRoot_of_isRoot_charpoly (P := comp _ ((chiOneInv O s⁻¹).1⁻¹ • .X)) (by
    simpa [aeval_comp, Units.smul_def] using (((sphericalCompat_std w f.2 (x.isEigenform hf h₀)).2
    (x.attached_galRep hf h₀) hS.1 _ w.isPlaceOver_placeOver).2.2 _ _ hS s⁻¹ b).1
      (w.isPlaceOver_placeOver.valuation_natCast_eq_one_iff.2 hℓ)) (h s⁻¹))
    ιℓ.toRingHom.injective) (by simp [AutChar.frobValue, sq, ← mul_pow, ← pow_add, O.rank_lt.le])
```
