---
type: lemma
title: "Admissibility and Hodge–Tate jumps of a tensor product"
status: draft
source:
  kind: note
depends_on: [grh_in_class_is_pot_crys, grh_exists_is_hodge_tate_frame, lib_infinite_galois_theory, lib_tate_cp_galois_invariants]
uses_definitions: [grh_in_class, grh_jump, grh_is_killed_by, grh_linear_frob]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.InClass.tensor"
  module: "Lib.PadicHodge.Crystalline.PairingDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/PairingDefs.lean"
  lines: "50-60"
  statement_hash: "ef12522fc124"
  proof_hash: "0c46e07ef7ca"
---

## Statement

Let $`p`$ be prime, let $`O`$ be a commutative integral domain that is finite as a $`\mathbb Z_p`$-module via its $`\mathbb Z_p`$-algebra structure, and let $`\Gamma`$ be a group equipped with a homomorphism $`j:\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image. Let $`F`$ be a filter on $`\Gamma`$. Let $`K`$ and $`K'`$ be predicates on $`\Gamma\times O[X]`$, and let $`U`$ and $`U'`$ assign a finite subset of $`\mathbb Z`$ to every $`\mathbb Z_p`$-algebra homomorphism $`\gamma:O\to\mathbb C_p`$. Let $`Y`$ and $`L`$ be Galois lattices over $`O`$ for $`\Gamma`$, meaning finite free $`O`$-modules with compatible $`\mathbb Z_p`$-module structures and $`O`$-linear representations of $`\Gamma`$.

Write $`N=\mathcal N_\Gamma=j^*\mathcal N_{G_p}(1)`$ for the pullback of the neighborhood filter at the identity in $`G_p`$. Here a lattice $`T`$ [lies in the class](../definitions/grh_in_class.md) $`(F,A,V)`$ when the following three conditions hold.

1. The vectors of $`B_{\mathrm{cris}}\otimes_{\mathbb Z_p}T`$ fixed by the diagonal action $`j(g)\otimes\rho_T(g)`$ for $`(N\vee F)`$-almost all $`g\in\Gamma`$ span that tensor product over $`B_{\mathrm{cris}}`$. Here $`\vee`$ is the supremum in the filter lattice.
2. For every $`\mathbb Z_p`$-algebra homomorphism $`\gamma:O\to\mathbb C_p`$ and every $`u\in\mathbb Z`$, if the [jump multiplicity](../definitions/grh_jump.md) $`\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\rho_T,\gamma)`$ is nonzero, then $`u\in V(\gamma)`$. The multiplicity is the $`\overline{\mathbb Q}_p`$-dimension, with value zero in infinite dimension, of the space $`\mathrm{HT}_u(\rho_T,\gamma)`$ of $`\gamma`$-semilinear maps $`f:T\to\mathbb C_p`$ such that for every $`x\in T`$ and for $`N`$-almost all $`g\in\Gamma`$,

   $`\displaystyle f(\rho_T(g)x)=\chi(g)^{-u}\,j(g)(f(x)),`$

   where $`\chi=\chi_{\mathrm{cyc}}\circ j`$ and its values act by scalar multiplication.
3. For every $`s\in\Gamma`$ and $`Q\in O[X]`$, if $`A(s,Q)`$ holds and $`j(s)`$ is in inertia, then $`Q`$ [kills](../definitions/grh_is_killed_by.md) $`\beta_{s,0}`$ on $`\rho_T`$. This requires potential crystallinity and vanishing of the polynomial evaluation at the designated $`B_{\mathrm{cris}}`$-linear endomorphism $`\beta_{s,0}`$ [↗](../definitions/grh_linear_frob.md) of $`\rho_T`$, with coefficients acting through the $`T`$ factor.

Suppose $`Y`$ lies in the class $`(F,K,U)`$ and $`L`$ lies in the class $`(F,K',U')`$. Then the tensor product $`Y\otimes_O L`$, with its diagonal $`\Gamma`$-action $`\rho_Y\otimes\rho_L`$, lies in the class $`(F,\bot,W)`$, where $`\bot(s,Q)`$ is always false and

```math
W(\gamma)=\{a+b:a\in U(\gamma),\ b\in U'(\gamma)\}.
```

## Proof

Set $`E=N\vee F`$, write $`B=B_{\mathrm{cris}}`$, and set $`V_T=B\otimes_{\mathbb Z_p}T`$ for any Galois lattice $`T`$. Since the $`\mathbb Z_p`$-module structures on $`Y`$ and $`L`$ are compatible with their $`O`$-module structures, the pairing $`\beta(y,z)=y\otimes_O z`$ is $`\mathbb Z_p`$-bilinear and $`\Gamma`$-equivariant for the diagonal action $`\rho_Y\otimes\rho_L`$ on $`Y\otimes_O L`$. For each $`y\in Y`$, the $`\mathbb Z_p`$-linear map $`z\mapsto 1\otimes(y\otimes_O z)`$ extends by $`B`$-linearity to $`V_L\to V_{Y\otimes_O L}`$, $`d\otimes z\mapsto d\otimes(y\otimes_O z)`$, and this depends $`\mathbb Z_p`$-linearly on $`y`$; extending by $`B`$-linearity in the first variable yields a $`B`$-bilinear map $`\widetilde\beta:V_Y\times V_L\to V_{Y\otimes_O L}`$ (equivalently, a $`B`$-linear map $`V_Y\otimes_B V_L\to V_{Y\otimes_O L}`$) characterized on pure tensors by $`\widetilde\beta(b\otimes y,\,d\otimes z)=(bd)\otimes(y\otimes_O z)`$. Because each $`j(g)`$ acts on $`B`$ by a $`\mathbb Z_p`$-linear ring endomorphism, checking on pure tensors and extending by additivity in each argument shows that

```math
\widetilde\beta\bigl((j(g)\otimes\rho_Y(g))x,\,(j(g)\otimes\rho_L(g))w\bigr)=\bigl(j(g)\otimes(\rho_Y\otimes\rho_L)(g)\bigr)\widetilde\beta(x,w)
```

for all $`g\in\Gamma`$, $`x\in V_Y`$, and $`w\in V_L`$. Let $`D_T\subseteq V_T`$ be the set of vectors fixed by $`j(g)\otimes\rho_T(g)`$ for $`E`$-almost all $`g\in\Gamma`$. If $`x\in D_Y`$ and $`w\in D_L`$, then $`x`$ and $`w`$ are simultaneously fixed on the intersection of their two $`E`$-large sets, which belongs to the filter $`E`$, so equivariance gives $`\widetilde\beta(x,w)\in D_{Y\otimes_O L}`$. By the first conditions on $`Y`$ and $`L`$, $`D_Y`$ spans $`V_Y`$ over $`B`$ and $`D_L`$ spans $`V_L`$ over $`B`$. For any $`y\in Y`$ and $`z\in L`$, expressing $`1\otimes y`$ as a $`B`$-linear combination of elements of $`D_Y`$ and $`1\otimes z`$ as a $`B`$-linear combination of elements of $`D_L`$, $`B`$-bilinearity of $`\widetilde\beta`$ writes $`1\otimes(y\otimes_O z)=\widetilde\beta(1\otimes y,\,1\otimes z)`$ as a $`B`$-linear combination of elements of $`\widetilde\beta(D_Y\times D_L)\subseteq D_{Y\otimes_O L}`$. Since pure tensors generate $`Y\otimes_O L`$ as an additive group (so the induced $`\mathbb Z_p`$-linear map $`Y\otimes_{\mathbb Z_p}L\to Y\otimes_O L`$ is surjective), $`1\otimes t`$ lies in $`\mathrm{span}_B D_{Y\otimes_O L}`$ for every $`t\in Y\otimes_O L`$. As the vectors $`1\otimes t`$ span $`V_{Y\otimes_O L}=B\otimes_{\mathbb Z_p}(Y\otimes_O L)`$ over $`B`$, it follows that $`D_{Y\otimes_O L}`$ spans $`V_{Y\otimes_O L}`$ over $`B`$, proving the first condition for $`Y\otimes_O L`$.

Fix a $`\mathbb Z_p`$-algebra homomorphism $`\gamma:O\to\mathbb C_p`$. By [potential crystallinity of a lattice in the class](grh_in_class_is_pot_crys.md), both representations are potentially crystalline. The frame theorem and the jump computation below use that $`O`$ is algebraic over $`\mathbb Z_p`$: for any $`a\in O`$, express multiplication by $`a`$ on a finite set of $`\mathbb Z_p`$-module generators by a matrix $`M`$ over $`\mathbb Z_p`$. The adjugate identity for $`aI-M`$ shows that the monic polynomial $`\det(XI-M)`$ evaluated at $`a`$ annihilates all the generators, hence it annihilates $`1\in O`$ and vanishes at $`a`$.

Choose $`O`$-bases $`(e_i)_{i\in I}`$ and $`(f_a)_{a\in J}`$ of $`Y`$ and $`L`$, with finite index sets. Let $`A(g)`$ and $`D(g)`$ be the matrices of their actions in these bases, with $`\gamma`$ applied entrywise. By [Hodge–Tate frames for potentially crystalline representations](grh_exists_is_hodge_tate_frame.md), there are invertible matrices $`P,Q`$ over $`\mathbb C_p`$ and integer families $`(k_i)_{i\in I}`$ and $`(\ell_a)_{a\in J}`$ whose multisets give the jumps of $`Y`$ and $`L`$ at $`\gamma`$, respectively. Write $`R=P^{-1}`$ and $`S=Q^{-1}`$. Intersect the two eventual frame conditions $`A(g)\,j(g)(P)\,\mathrm{diag}_{i\in I}(\chi(g)^{k_i})=P`$ and $`D(g)\,j(g)(Q)\,\mathrm{diag}_{a\in J}(\chi(g)^{\ell_a})=Q`$ in $`N`$. Since $`j(g)`$ acts on $`\mathbb C_p`$ by a ring automorphism, it acts entrywise on matrices multiplicatively, so $`j(g)(P)\,j(g)(R)=\mathrm{Id}_I`$ and $`j(g)(Q)\,j(g)(S)=\mathrm{Id}_J`$, where $`\mathrm{Id}_I`$ and $`\mathrm{Id}_J`$ are the identity matrices indexed by $`I`$ and $`J`$, respectively. Multiplying the first frame identity on the left by $`R`$ and on the right by $`\mathrm{diag}_{i\in I}(\chi(g)^{-k_i})\,j(g)(R)`$ gives $`RA(g)=\mathrm{diag}_{i\in I}(\chi(g)^{-k_i})\,j(g)(R)`$, and similarly $`SD(g)=\mathrm{diag}_{a\in J}(\chi(g)^{-\ell_a})\,j(g)(S)`$. Taking entries yields, for every $`g`$ in the resulting eventual set and all row and column indices,

```math
(RA(g))_{ih}=\chi(g)^{-k_i}j(g)(R_{ih}),\qquad
(SD(g))_{ab}=\chi(g)^{-\ell_a}j(g)(S_{ab}).
```

In the basis $`(e_i\otimes_O f_a)_{(i,a)\in I\times J}`$, the tensor action matrix after applying $`\gamma`$ is the Kronecker product $`A(g)\otimes D(g)`$, since the coefficient at $`(i,a),(h,b)`$ is $`A(g)_{ih}D(g)_{ab}`$. The matrix $`C=R\otimes S`$ is invertible, with inverse $`P\otimes Q`$, as for the Kronecker product of invertible matrices. The entry at $`(i,a),(h,b)`$ of $`C(A(g)\otimes D(g))`$ is the sum over $`(r,c)\in I\times J`$ of $`R_{ir}S_{ac}A(g)_{rh}D(g)_{cb}`$. By commutativity and distributivity this equals $`(RA(g))_{ih}(SD(g))_{ab}`$. The two row identities, the multiplicativity of the Galois action on $`\mathbb C_p`$, and the integer power law for the unit $`\chi(g)`$ give

```math
\bigl(C(A(g)\otimes D(g))\bigr)_{(i,a),(h,b)}
=\chi(g)^{-(k_i+\ell_a)}j(g)(C_{(i,a),(h,b)}).
```

Set $`T=Y\otimes_O L`$, $`\rho_T=\rho_Y\otimes\rho_L`$, $`\Lambda=I\times J`$, $`v_{(i,a)}=e_i\otimes_O f_a`$, $`w_{(i,a)}=k_i+\ell_a`$, and $`M(g)=A(g)\otimes D(g)`$. Let $`V_\gamma`$ be the $`\mathbb C_p`$-vector space of $`\gamma`$-semilinear maps $`T\to\mathbb C_p`$ under pointwise operations. Evaluation on the finite $`O`$-basis $`(v_\alpha)_{\alpha\in\Lambda}`$ is a $`\mathbb C_p`$-linear isomorphism $`V_\gamma\xrightarrow{\sim}\mathbb C_p^\Lambda`$, $`f\mapsto(f(v_\alpha))_{\alpha\in\Lambda}`$, since a $`\gamma`$-semilinear map is uniquely and freely determined by its values on an $`O`$-basis. Because $`C\in\mathrm{GL}_\Lambda(\mathbb C_p)`$ is invertible, its rows $`(C_{\alpha\beta})_{\beta\in\Lambda}`$ ($`\alpha\in\Lambda`$) form a $`\mathbb C_p`$-basis of $`\mathbb C_p^\Lambda`$, and pulling them back gives a $`\mathbb C_p`$-basis $`(b_\alpha)_{\alpha\in\Lambda}`$ of $`V_\gamma`$ with $`b_\alpha(v_\beta)=C_{\alpha\beta}`$ for all $`\alpha,\beta\in\Lambda`$.

We first verify that $`b_\alpha\in\mathrm{HT}_{w_\alpha}(\rho_T,\gamma)`$ for every $`\alpha\in\Lambda`$. Since $`O`$ is algebraic over $`\mathbb Z_p`$, for each $`r\in O`$ there is a nonzero polynomial in $`\mathbb Z_p[X]`$ vanishing at $`r`$, hence at $`\gamma(r)\in\mathbb C_p`$; thus $`\gamma(r)`$ is algebraic over $`\mathbb Q_p`$ and lies in $`\overline{\mathbb Q}_p\subset\mathbb C_p`$. For any $`c\in\overline{\mathbb Q}_p`$, the extension $`\mathbb Q_p(c)/\mathbb Q_p`$ is finite, so by [infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md) its fixing subgroup $`\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p(c))`$ is open in $`G_p`$, and therefore $`j(g)(c)=c`$ for $`N`$-almost all $`g\in\Gamma`$. For every $`g`$ in the $`N`$-large set where the tensor row identity holds and all $`\alpha,\beta\in\Lambda`$, $`\gamma`$-semilinearity of $`b_\alpha`$ gives

```math
b_\alpha(\rho_T(g)v_\beta)=\sum_{\delta\in\Lambda}M(g)_{\delta\beta}\,b_\alpha(v_\delta)=\bigl(CM(g)\bigr)_{\alpha\beta}=\chi(g)^{-w_\alpha}\,j(g)\bigl(b_\alpha(v_\beta)\bigr).
```

Given any $`x=\sum_{\beta\in\Lambda}r_\beta v_\beta\in T`$ with $`r_\beta\in O`$, intersecting this $`N`$-large set with the finitely many $`N`$-large sets on which $`j(g)`$ fixes $`\gamma(r_\beta)\in\overline{\mathbb Q}_p`$ yields an $`N`$-large set of $`g\in\Gamma`$ on which, because $`\rho_T(g)`$ is $`O`$-linear and $`j(g)`$ is a ring automorphism of $`\mathbb C_p`$ commuting with the $`\mathbb Z_p`$-scalar $`\chi(g)^{-w_\alpha}`$,

```math
b_\alpha(\rho_T(g)x)=\sum_{\beta\in\Lambda}\gamma(r_\beta)\,\chi(g)^{-w_\alpha}\,j(g)\bigl(b_\alpha(v_\beta)\bigr)=\chi(g)^{-w_\alpha}\,j(g)\Bigl(\sum_{\beta\in\Lambda}\gamma(r_\beta)\,b_\alpha(v_\beta)\Bigr)=\chi(g)^{-w_\alpha}\,j(g)\bigl(b_\alpha(x)\bigr).
```

Hence $`b_\alpha\in\mathrm{HT}_{w_\alpha}(\rho_T,\gamma)`$.

Now fix $`u\in\mathbb Z`$. We show that $`\{b_\alpha:w_\alpha=u\}`$ is a $`\overline{\mathbb Q}_p`$-basis of $`\mathrm{HT}_u(\rho_T,\gamma)`$. Because $`(b_\alpha)_{\alpha\in\Lambda}`$ is $`\mathbb C_p`$-linearly independent, this subfamily is $`\overline{\mathbb Q}_p`$-linearly independent; moreover, since $`\mathrm{HT}_u(\rho_T,\gamma)`$ is a $`\overline{\mathbb Q}_p`$-vector subspace of $`V_\gamma`$ (any finite $`\overline{\mathbb Q}_p`$-linear combination of weight-$`u`$ maps satisfies the defining identity on the intersection of the eventual sets for the summands and for fixing the finitely many coefficients in $`\overline{\mathbb Q}_p`$), it contains the $`\overline{\mathbb Q}_p`$-span of $`\{b_\alpha:w_\alpha=u\}`$. Conversely, let $`\varphi\in\mathrm{HT}_u(\rho_T,\gamma)`$ and write $`\varphi=\sum_{\alpha\in\Lambda}c_\alpha b_\alpha`$ with $`c_\alpha\in\mathbb C_p`$. Intersecting the finitely many $`N`$-large sets for the defining identity of $`\varphi`$ at each $`v_\beta`$ with the $`N`$-large set for the row identities gives a neighborhood $`V`$ of $`1`$ in $`G_p`$ such that, whenever $`j(g)\in V`$ and $`\beta\in\Lambda`$,

```math
\varphi(\rho_T(g)v_\beta)=\chi(g)^{-u}\,j(g)\Bigl(\sum_{\alpha\in\Lambda}c_\alpha b_\alpha(v_\beta)\Bigr)=\sum_{\alpha\in\Lambda}\chi(g)^{w_\alpha-u}\,j(g)(c_\alpha)\,b_\alpha(\rho_T(g)v_\beta).
```

Thus the two $`\gamma`$-semilinear maps $`\varphi\circ\rho_T(g)`$ and $`\bigl(\sum_{\alpha\in\Lambda}\chi(g)^{w_\alpha-u}\,j(g)(c_\alpha)\,b_\alpha\bigr)\circ\rho_T(g)`$ agree on the $`O`$-basis $`(v_\beta)_{\beta\in\Lambda}`$, hence coincide on $`T`$. Since $`\rho_T(g)`$ is bijective (with inverse $`\rho_T(g^{-1})`$), $`\varphi=\sum_{\alpha\in\Lambda}\chi(g)^{w_\alpha-u}\,j(g)(c_\alpha)\,b_\alpha`$, and comparing coefficients in the $`\mathbb C_p`$-basis $`(b_\alpha)_{\alpha\in\Lambda}`$ gives

```math
\chi_{\mathrm{cyc}}(j(g))^{w_\alpha-u}\,j(g)(c_\alpha)=c_\alpha,\qquad\text{equivalently}\qquad j(g)(c_\alpha)=\chi(g)^{u-w_\alpha}\,c_\alpha,
```

for every $`\alpha\in\Lambda`$ and every $`g\in\Gamma`$ with $`j(g)\in V`$. Fix $`\alpha\in\Lambda`$ and let $`H_\alpha=\{\sigma\in G_p:\chi_{\mathrm{cyc}}(\sigma)^{w_\alpha-u}\,\sigma(c_\alpha)=c_\alpha\}`$. Because each $`\sigma\in G_p`$ acts on $`\mathbb C_p`$ as a field automorphism fixing $`\mathbb Z_p`$, $`H_\alpha`$ is a subgroup of $`G_p`$, and it contains $`V\cap j(\Gamma)`$, which is a neighborhood of $`1`$ in $`G_p`$ because $`j(\Gamma)`$ is open. A subgroup containing a neighborhood of the identity is open, so by [infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md) $`H_\alpha=\mathrm{Gal}(\overline{\mathbb Q}_p/K)=G_K`$ for some finite extension $`K/\mathbb Q_p`$ inside $`\overline{\mathbb Q}_p`$. By definition of $`H_\alpha`$, $`c_\alpha`$ lies in $`\mathbb C_p(w_\alpha-u)^{G_K}`$. By [Tate's theorem](../library/tate_p_divisible_groups/assets/lib_tate_cp_galois_invariants.md), $`c_\alpha=0`$ if $`w_\alpha\ne u`$, and $`c_\alpha\in\mathbb C_p^{G_K}=K\subseteq\overline{\mathbb Q}_p`$ if $`w_\alpha=u`$. Therefore $`\varphi=\sum_{w_\alpha=u}c_\alpha b_\alpha`$ belongs to the $`\overline{\mathbb Q}_p`$-span of $`\{b_\alpha:w_\alpha=u\}`$.

Consequently $`\{b_\alpha:w_\alpha=u\}`$ is a finite $`\overline{\mathbb Q}_p`$-basis of $`\mathrm{HT}_u(\rho_T,\gamma)`$, so the jump multiplicity $`\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\rho_T,\gamma)`$ equals $`\#\{(i,a)\in I\times J:k_i+\ell_a=u\}`$. If this multiplicity is nonzero, there exists $`(i,a)\in I\times J`$ with $`u=k_i+\ell_a`$. Then $`k_i`$ has positive count in $`(k_{i'})_{i'\in I}`$, so the jump multiplicity of $`Y`$ at $`(\gamma,k_i)`$ is nonzero and hence $`k_i\in U(\gamma)`$; likewise $`\ell_a\in U'(\gamma)`$, whence $`u\in W(\gamma)`$. (If $`I`$ or $`J`$ is empty, then $`\Lambda=\emptyset`$, every $`\mathrm{HT}_u(\rho_T,\gamma)`$ has dimension $`0`$, and the condition holds vacuously.) As $`\gamma`$ was arbitrary, this gives the required jump condition.

For each $`s`$ and $`Q`$, the premise $`\bot(s,Q)`$ of the killing implication is false, so the implication holds. These three conditions give the asserted membership.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/PairingDefs.lean#L50-L60)

```lean
/-- Let j(Γ) be open, and let every set of F contain all g with j(g) near 1. If Y, L are
admissible along F with jumps in U, U' at each embedding (`Lift.InClass`), so is Y ⊗ L with
jumps in U + U', without killing condition. -/
lemma InClass.tensor : InClass F ⊥ (fun g ↦ .image₂ (· + ·) (U g) (U' g)) (Y.tensor L) :=
  ⟨.of_bilinear _ (by tauto) h.1 h'.1 (mapOfCompatibleSMul_surjective O _ _ _ _), fun g _ ↦ by
  obtain ⟨⟨P, k, H, J, -⟩, ⟨Q, l, G, I, -⟩⟩ := h.isPotCrys.exists_isHodgeTateFrame (finBasis ..) g,
    h'.isPotCrys.exists_isHodgeTateFrame (finBasis ..) g, h.2.1 g, h'.2.1 g
  rw [(hasJumps_of_rows (.tensorProduct ..) (kroneckerGL P⁻¹ Q⁻¹) (k · + l ·).uncurry (H.mp (G.mono
    fun g f e ⟨_, _⟩ ⟨_, _⟩ ↦ by
    simpa [Matrix.mul_apply, zpow_add, mul_smul, Finset.sum_mul_sum,
      Fintype.sum_prod_type, LinearMap.toMatrix_apply, mul_comm (_ : O), kroneckerGL,
      mul_mul_mul_comm] using congr($(inv_mul_apply_of_isHodgeTateFrame
      e ..) * $(inv_mul_apply_of_isHodgeTateFrame f ..))))).1]
  simp_all [J _, I _, -Fin.univ_val_map]; grind, nofun⟩
```
