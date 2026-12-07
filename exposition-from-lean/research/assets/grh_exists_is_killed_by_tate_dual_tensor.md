---
type: lemma
title: "A degree bound for an inertia annihilator on the Tate dual of a tensor product"
status: draft
source:
  kind: note
depends_on: [grh_in_class_tensor, grh_in_class_dual, grh_in_class_is_pot_crys, grh_linear_frob_apply]
uses_definitions: [lib_amax_bmax, grh_is_killed_by, grh_linear_frob, grh_in_class]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.exists_isKilledBy_tateDual_tensor"
  module: "Lib.PadicHodge.Crystalline.PairingDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/PairingDefs.lean"
  lines: "64-81"
  statement_hash: "13645877f381"
  proof_hash: "467056d84e0b"
---

## Statement

Let $`p`$ be a prime, let $`O`$ be a commutative $`\mathbb Z_p`$-algebra that is finite as a $`\mathbb Z_p`$-module, and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image. Let $`F`$ be a filter on $`\Gamma`$. Let $`K,K'`$ be predicates on $`\Gamma\times O[X]`$, and let $`U,U'`$ assign a finite subset of $`\mathbb Z`$ to each $`\mathbb Z_p`$-algebra homomorphism $`O\to\mathbb C_p`$. Let $`Y,L`$ be Galois lattices over $`O`$ for $`\Gamma`$, that is, finite free $`O`$-modules with $`O`$-linear $`\Gamma`$-actions and compatible $`\mathbb Z_p`$-module structures. Assume that $`Y`$ [lies in the class](../definitions/grh_in_class.md) $`(F,K,U)`$ and that $`L`$ lies in the class $`(F,K',U')`$, and assume $`O`$ is an integral domain.

Here a lattice $`T`$ lies in the class $`(F,K,U)`$ when, for $`B=B_{\mathrm{cris}}`$ ([Colmez's](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`B_{\max}`$), the periods fixed eventually for the filter $`\mathcal N_\Gamma\vee F`$ span $`B\otimes_{\mathbb Z_p}T`$ over $`B`$, where $`\mathcal N_\Gamma=j^*(\mathcal N_{G_p}(1))`$; for every $`\mathbb Z_p`$-algebra homomorphism $`\gamma\colon O\to\mathbb C_p`$, every nonzero Hodge–Tate jump multiplicity at $`\gamma`$ has its jump in $`U(\gamma)`$; and for every $`g\in\Gamma`$ and $`P\in O[X]`$, if $`K(g,P)`$ holds and $`j(g)`$ lies in inertia, then $`P`$ kills $`\beta^T_{g,0}`$ on $`T`$. The fixed-period condition uses the diagonal action $`j(g)\otimes\rho_T(g)`$. A polynomial $`P`$ [kills](../definitions/grh_is_killed_by.md) $`\beta^T_{g,0}`$ on $`T`$ if $`T`$ is potentially crystalline and its evaluation at the [chosen](../definitions/grh_linear_frob.md) $`B`$-linear operator $`\beta^T_{g,0}`$ is zero on $`B\otimes_{\mathbb Z_p}T`$, with coefficients acting through $`T`$. Potential crystallinity is the same spanning condition for $`\mathcal N_\Gamma`$ alone. The operator is defined by choosing a $`B`$-linear endomorphism agreeing with $`j(g)\otimes\rho_T(g)`$ on the periods for this latter filter, with an arbitrary value if no such endomorphism exists.

Let $`s\in\Gamma`$ have $`j(s)`$ in inertia, and let $`q,r\in\mathbb Z_p[X]`$ be monic. For $`P\in\mathbb Z_p[X]`$, write $`P_O`$ for its coefficientwise image in $`O[X]`$. If $`K(s,q_O)`$ and $`K'(s,r_O)`$ hold, then there exists a monic $`e\in\mathbb Z_p[X]`$ with $`\deg e\leq \deg q\,\deg r`$ such that $`e_O`$ kills $`\beta_{s^{-1},0}`$ on the Tate dual $`(Y\otimes_O L)^\vee(1)=\mathrm{Hom}_O(Y\otimes_O L,O(1))`$. The tensor product has the diagonal action $`\rho_Y\otimes\rho_L`$, and $`O(1)`$ has the action through the $`p`$-adic cyclotomic character composed with $`j`$.

## Proof

Put $`A=\mathbb Z_p`$, $`T=Y\otimes_O L`$, and $`M_B=B\otimes_A M`$ for each lattice $`M`$ under consideration. Write $`D_M=\beta^M_{s,0}`$. The polynomial conditions in the class memberships of $`Y`$ and $`L`$ give potential crystallinity of $`Y`$ and $`L`$, together with the annihilation identities for $`q_O`$ and $`r_O`$. For a coefficient $`a\in A`$, its image in $`O`$ acts on $`M_B`$ by multiplication by the image of $`a`$ in $`B`$, since $`b\otimes (ax)=(ab)\otimes x`$. Thus the two annihilation identities are $`q(D_Y)=0`$ and $`r(D_L)=0`$ with $`A`$ acting by scalars. By [admissibility and Hodge–Tate jumps of a tensor product](grh_in_class_tensor.md), $`T`$ lies in the class $`(F,\bot,W)`$, where $`\bot`$ is the always-false predicate and $`W(\gamma)=\{u+v:u\in U(\gamma),\ v\in U'(\gamma)\}`$. In particular, by [potential crystallinity of a lattice in the class](grh_in_class_is_pot_crys.md), $`T`$ is potentially crystalline.

Let $`R_q=A[X]/(q)`$ and $`R_r=A[X]/(r)`$, and denote the classes of $`X`$ by $`x_q`$ and $`x_r`$. Put $`S=R_q\otimes_A R_r`$ and $`w=x_q\otimes x_r`$. Since $`q`$ and $`r`$ are monic, division with remainder gives power bases in the two quotients. The tensors of these basis elements form an $`A`$-basis of $`S`$ of size $`N=\deg q\,\deg r`$. If either polynomial has degree zero, it is $`1`$ and the corresponding quotient is zero, with empty basis. Let $`e`$ be the characteristic polynomial of the matrix of multiplication by $`w`$ in this tensor basis. It is monic of degree $`N`$. The Cayley–Hamilton theorem, applied to this matrix, says that $`e`$ evaluated at multiplication by $`w`$ is the zero endomorphism. Applying this endomorphism to $`1_S`$ gives $`e(w)=0`$ in $`S`$. The construction includes rank zero, where the empty matrix has characteristic polynomial $`1`$ and $`1_S=0`$.

Let $`b_B\colon Y_B\times L_B\to T_B`$ be the $`B`$-bilinear base change of $`(y,l)\mapsto y\otimes_O l`$, so that $`b_B(b\otimes y,c\otimes l)=bc\otimes(y\otimes_O l)`$. For each $`g\in\Gamma`$ and $`M\in\{Y,L,T\}`$, write $`A_g^M=j(g)\otimes\rho_M(g)`$ for the $`\mathbb Z_p`$-linear diagonal action on $`M_B`$, and let $`D_{\mathrm{pcris}}(\rho_M)\subseteq M_B`$ be the set of potentially crystalline periods, that is, the elements fixed by $`A_g^M`$ for all $`g\in\Gamma`$ with $`j(g)`$ in some neighborhood of $`1`$ in $`G_p`$. Because $`j(g)`$ acts on $`B`$ by a $`\mathbb Z_p`$-linear ring endomorphism and $`(y,l)\mapsto y\otimes_O l`$ is $`\Gamma`$-equivariant for the diagonal action $`\rho_T=\rho_Y\otimes\rho_L`$, evaluating on pure tensors gives $`b_B(A_g^Y(b\otimes y),A_g^L(c\otimes l))=j(g)(b)j(g)(c)\otimes(\rho_Y(g)y\otimes_O\rho_L(g)l)=j(g)(bc)\otimes\rho_T(g)(y\otimes_O l)=A_g^T b_B(b\otimes y,c\otimes l)`$; by additivity in each argument, $`b_B(A_g^Y u,A_g^L v)=A_g^T b_B(u,v)`$ for all $`u\in Y_B`$ and $`v\in L_B`$. If $`u\in D_{\mathrm{pcris}}(\rho_Y)`$ and $`v\in D_{\mathrm{pcris}}(\rho_L)`$, then $`u`$ and $`v`$ are fixed on neighborhoods $`U_1`$ and $`U_2`$ of $`1`$ in $`G_p`$, respectively; their intersection $`U_1\cap U_2`$ is again a neighborhood of $`1`$ in $`G_p`$, and for every $`g\in\Gamma`$ with $`j(g)\in U_1\cap U_2`$, equivariance yields $`A_g^T b_B(u,v)=b_B(A_g^Y u,A_g^L v)=b_B(u,v)`$, so $`b_B(u,v)\in D_{\mathrm{pcris}}(\rho_T)`$. Since $`j(s)`$ lies in inertia, $`(j(s),0)`$ is a Weil pair, and we have already established that $`Y`$, $`L`$, and $`T`$ are potentially crystalline. Applying [agreement of the linear Frobenius with the semilinear Frobenius on potentially crystalline periods](grh_linear_frob_apply.md) at $`(s,0)`$ (where $`\varphi^0`$ is the identity, so the semilinear Frobenius on $`M_B`$ is $`A_s^M`$) to $`Y`$, $`L`$, and $`T`$, together with equivariance of $`b_B`$ at $`g=s`$, gives

```math
b_B(D_Y u,D_L v)=b_B(A_s^Y u,A_s^L v)=A_s^T b_B(u,v)=D_T b_B(u,v)
```

for all $`u\in D_{\mathrm{pcris}}(\rho_Y)`$ and $`v\in D_{\mathrm{pcris}}(\rho_L)`$. Because $`b_B`$ is $`B`$-bilinear and $`D_Y,D_L,D_T`$ are $`B`$-linear, both $`(u,v)\mapsto b_B(D_Y u,D_L v)`$ and $`(u,v)\mapsto D_T b_B(u,v)`$ are $`B`$-bilinear maps $`Y_B\times L_B\to T_B`$. Since $`D_{\mathrm{pcris}}(\rho_Y)`$ spans $`Y_B`$ over $`B`$ and $`D_{\mathrm{pcris}}(\rho_L)`$ spans $`L_B`$ over $`B`$, fixing $`v\in D_{\mathrm{pcris}}(\rho_L)`$ extends the equality to all $`u\in Y_B`$, and then fixing any $`u\in Y_B`$ extends it to all $`v\in L_B`$; thus $`b_B(D_Y u,D_L v)=D_T b_B(u,v)`$ for all $`u\in Y_B`$ and $`v\in L_B`$. Iterating this identity by induction on $`n\geq0`$—with $`n=0`$ holding trivially since $`D_M^0=\mathrm{id}_{M_B}`$, and the inductive step applying the $`n=1`$ case to $`(D_Y^n u,D_L^n v)`$—yields, for every $`n\geq0`$, $`u\in Y_B`$, and $`v\in L_B`$,

```math
b_B(D_Y^n u,D_L^n v)=D_T^n b_B(u,v).
```

For fixed $`u,v`$, the $`A`$-linear maps $`A[X]\to Y_B`$, $`P\mapsto P(D_Y)u`$, and $`A[X]\to L_B`$, $`P\mapsto P(D_L)v`$, factor through $`R_q`$ and $`R_r`$, respectively. Indeed, evaluation uses scalar coefficients, and any multiple of the corresponding annihilating polynomial evaluates to zero. Tensor the resulting maps over $`A`$ and compose with the linear map induced by $`b_B`$ to obtain an $`A`$-linear map $`\Phi_{u,v}\colon S\to T_B`$. Since $`w^n=x_q^n\otimes x_r^n`$, the pairing identity gives $`\Phi_{u,v}(w^n)=D_T^n b_B(u,v)`$ for every $`n\geq0`$. Applying $`\Phi_{u,v}`$ to $`e(w)=0`$ therefore gives $`e(D_T)b_B(u,v)=0`$. The image of the pairing spans $`T_B`$ over $`B`$: each $`b\otimes(y\otimes_O l)`$ equals $`b_B(b\otimes y,1\otimes l)`$, and tensors of this form generate $`T_B`$. Hence $`e(D_T)=0`$. Together with potential crystallinity of $`T`$ and scalar compatibility for the coefficients of $`e`$, this says that $`e_O`$ kills $`\beta^T_{s,0}`$ on $`T`$.

Define $`K_T(g,P)`$ to mean that $`P`$ kills $`\beta^T_{g,0}`$ on $`T`$. The class membership for $`T`$ with predicate $`\bot`$ supplies the required admissibility and jump conditions. The polynomial condition for $`K_T`$ holds by its definition, so $`T`$ lies in the class $`(F,K_T,W)`$. By [class membership under Tate duality](grh_in_class_dual.md), its Tate dual lies in the class with polynomial predicate $`(g,P)\mapsto K_T(g^{-1},P)`$ and with jump sets obtained from $`W`$ by $`u\mapsto -u-1`$. The identity already proved on $`T`$ gives $`K_T((s^{-1})^{-1},e_O)`$. Since inversion preserves Weil pairs of exponent zero, $`j(s^{-1})`$ lies in inertia. The polynomial condition for the Tate dual now says that $`e_O`$ kills $`\beta_{s^{-1},0}`$ on $`T^\vee(1)=\mathrm{Hom}_O(T,O(1))`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/PairingDefs.lean#L64-L81)

```lean
/-- Let j(s) lie in inertia, Y and L be potentially crystalline, and monic q, r in Z_p[X] kill (s,0)
on Y and L. Then a monic e in Z_p[X] of degree ≤ deg q · deg r kills (s⁻¹,0) on Hom(Y ⊗ L, O(1)). -/
lemma exists_isKilledBy_tateDual_tensor {s q r} (hs : IsWeilPair (toGp s) 0) (m : Monic q) (m' :
  Monic r) (k : K s (q.map (algebraMap ℤ_[p] _))) (k' : K' s (r.map (algebraMap ℤ_[p] _))) : ∃ e,
  Monic e ∧ e.natDegree ≤ q.natDegree * r.natDegree ∧
  IsKilledBy (tateDual (Y.tensor L)).ρ s⁻¹ 0 (e.map (algebraMap ℤ_[p] _)) := by
  obtain ⟨⟨u⟩, ⟨v⟩, ⟨a, b, -⟩, t, f⟩ := h.2.2 _ _ k hs, h'.2.2 _ _ k' hs, h.tensor h',
    (h.tensor h').isPotCrys, algEquivMatrix ((powerBasisAux' m).tensorProduct (powerBasisAux' m'))
  let B := (mk O Y L).restrictScalars₁₂ ℤ_[p] ℤ_[p]
  let A := f (.mulLeft _ (root q ⊗ₜ root r))
  refine ⟨_, A.charpoly_monic, by simp, (InClass.dual ⟨a, b, fun _ _ a _ ↦
    a⟩).2.2 _ _ ⟨t, ?_⟩ hs.inv⟩
  let c {Y : GalLattice O Γ} {q} m a := (aeval (linearFrob Y.ρ s 0)).toLinearMap.flip (1 ⊗ₜ a) ∘ₗ
    @modByMonicHom ℤ_[p] _ q m
  obtain _ := fun n ↦ linearFrob_baseChangePairing v (hs.pow n) u B (by tauto) t,
    fun a b ↦ congr(lift ((baseChangePairing
    B).restrictScalars₁₂ ..) (map (c m a) (c m' b) (f.symm $A.aeval_self_charpoly 1)))
  ext z; exact z.inductionOn (by simp_all [coefEnd, A, B, c, baseChangePairing,
    aeval_eq_sum_range, ↓aeval_modByMonic_eq_self_of_root, eval₂_map, ← mk_X, ← aeval_def,
    ← map_pow, DFunLike.ext_iff, ← linearFrob_pow]) (by grind [tmul_add])
```
