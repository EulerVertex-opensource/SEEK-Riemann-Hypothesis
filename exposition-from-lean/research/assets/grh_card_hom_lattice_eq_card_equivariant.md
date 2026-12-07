---
type: lemma
title: "Counting equivariant homomorphisms from a torsion-free quotient"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "card_hom_lattice_eq_card_equivariant"
  module: "Lib.ClassField.GreenbergWiles.ExtendCharacter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GreenbergWiles/ExtendCharacter.lean"
  lines: "64-99"
  statement_hash: "ad382774d4db"
  proof_hash: "fd2a5db8c1e0"
---

## Statement

Let $`B`$ and $`C`$ be abelian groups, let $`l\in\mathbb N`$ be nonzero, and assume that $`C`$ is finitely generated over $`\mathbb Z`$. Let $`\Delta`$ be a finite group and let $`Z`$ be a set. Assume that $`B`$ is finite, that $`\Delta`$ acts on the left on $`Z`$, and that $`l`$ is prime. Fix a $`\mathbb Z`$-linear representation $`\sigma`$ of $`\Delta`$ on $`B`$ and an additive endomorphism $`\tau`$ of $`B`$. Suppose that for every $`a\in B`$,

```math
\sum_{g\in\Delta}\sigma(g)\bigl(\tau(\sigma(g^{-1})a)\bigr)=a.
```

Equip $`B`$ with a $`\mathbb Z/l\mathbb Z`$-module structure. Let $`\rho`$ be a $`\mathbb Z`$-linear representation of $`\Delta`$ on $`C`$, and let $`(\Lambda_z)_{z\in Z}`$ be a family of $`\mathbb Z`$-linear maps $`C\to\mathbb R`$. Assume that for every $`g\in\Delta`$, $`z\in Z`$, and $`y\in C`$,

```math
\Lambda_z\bigl(\rho(g^{-1})y\bigr)=\Lambda_{g\cdot z}(y).
```

Assume also that $`(\Lambda_z)_{z\in Z}`$ is linearly independent over $`\mathbb R`$ in $`\mathrm{Hom}_{\mathbb Z}(C,\mathbb R)`$ and that $`\mathrm{rank}_{\mathbb Z}C\leq\#Z`$. Here $`\#`$ is the ordinary cardinality of a finite set, with the convention that $`\#`$ of an infinite set is $`0`$. Writing $`T`$ for the subgroup of elements of $`C`$ killed by a nonzero integer, one has

```math
\#\bigl\{f\in\mathrm{Hom}_{\mathbb Z}(C,B)\mid f\circ\rho(g)=\sigma(g)\circ f\text{ for every }g\in\Delta,\ T\subseteq\ker f\bigr\}
=
\#\bigl\{F:Z\to B\mid F(g\cdot z)=\sigma(g)F(z)\text{ for every }g\in\Delta\text{ and }z\in Z\bigr\}.
```

## Proof

The torsion subgroup $`T`$ is stable under every $`\rho(g)`$, because $`n\rho(g)y=\rho(g)(ny)`$ for every integer $`n`$. Thus $`L=C/T`$ carries the quotient representation, denoted by $`\rho_L`$. The quotient is finitely generated and torsion-free. Indeed, if $`n(y+T)=0`$ for $`n\ne 0`$, then $`ny\in T`$, so some $`m\ne 0`$ satisfies $`mny=0`$ and hence $`y\in T`$. The structure theorem for finitely generated abelian groups makes $`L`$ free of finite rank $`r`$. This is also the integer rank of $`C`$. A linearly independent family in $`L`$ lifts to a linearly independent family in $`C`$. Conversely, any nontrivial finite integer relation among the images of an independent family in $`C`$ would give a linear combination lying in $`T`$. Multiplying its coefficients by a nonzero integer annihilating that combination would give a nontrivial relation in $`C`$.

Each $`\Lambda_z`$ vanishes on $`T`$, since $`\mathbb R`$ has no nonzero additive torsion. Write $`\bar\Lambda_z`$ for the unique map on $`L`$ through which it factors. These maps remain linearly independent over $`\mathbb R`$, since any relation among them pulls back to the same relation among the $`\Lambda_z`$. Evaluating on a $`\mathbb Z`$-basis of $`L`$ identifies $`\mathrm{Hom}_{\mathbb Z}(L,\mathbb R)`$ with $`\mathbb R^r`$. Independence therefore forces $`Z`$ to be finite and $`|Z|\le r`$. The rank hypothesis gives $`r\le |Z|`$, so the $`\bar\Lambda_z`$ form a basis. The assumed identity descends to $`\bar\Lambda_z\circ\rho_L(g^{-1})=\bar\Lambda_{g\cdot z}`$.

Let $`P`$ be the free abelian group on the basis $`(e_z)_{z\in Z}`$ with permutation action $`g e_z=e_{g\cdot z}`$. The left-hand set in the statement is in bijection with the equivariant homomorphisms $`L\to B`$ by quotient factorization. Equivariance of the factor follows by evaluating on representatives in $`C`$, and composition with the quotient map gives the inverse. The right-hand set is in bijection with the equivariant homomorphisms $`P\to B`$. A function $`F`$ uniquely extends by $`e_z\mapsto F(z)`$, and the displayed equivariance condition is exactly the condition for this extension to intertwine the actions, since the $`e_z`$ generate $`P`$.

Set $`k=\mathbb Z/l\mathbb Z`$ and $`d=\dim_k B`$. Every additive endomorphism of $`B`$ is $`k`$-linear because every scalar in $`k`$ acts by an integer multiple. For a finite-rank free abelian group $`M`$ with representation $`r_M`$ of $`\Delta`$, put $`H_M=\mathrm{Hom}_{\mathbb Z}(M,B)`$, a finite-dimensional $`k`$-vector space by pointwise scalar multiplication. The action on $`H_M`$ is $`(g\cdot f)(x)=\sigma(g)f(r_M(g^{-1})x)`$. Its fixed subspace $`H_M^\Delta`$ consists exactly of the equivariant homomorphisms. Define a $`k`$-linear operator by

```math
(A_Mf)(x)=\sum_{g\in\Delta}\sigma(g)\bigl(\tau(f(r_M(g^{-1})x))\bigr).
```

For $`h\in\Delta`$, the sum defining $`(h\cdot A_Mf)(x)`$ has terms $`\sigma(hg)\tau(f(r_M((hg)^{-1})x))`$. Reindexing by $`g\mapsto hg`$ shows that $`A_Mf`$ is fixed. If $`f`$ is fixed, then $`f(r_M(g^{-1})x)=\sigma(g^{-1})f(x)`$, and the hypothesis on $`\tau`$ gives $`(A_Mf)(x)=f(x)`$. Consequently $`A_M`$ is a projection onto $`H_M^\Delta`$. In the decomposition $`H_M=\ker A_M\oplus H_M^\Delta`$, it acts as zero and the identity, respectively. If $`m_M=\dim_k H_M^\Delta`$, its characteristic polynomial is $`X^{\dim_k H_M-m_M}(X-1)^{m_M}`$. Thus the multiplicity of $`1`$ is exactly $`m_M`$, and the fixed subspace has $`l^{m_M}`$ elements.

To compare these multiplicities for $`L`$ and $`P`$, fix a $`k`$-basis of $`B`$. For each $`g`$, choose an integer matrix $`N_g`$ lifting the matrix of $`\sigma(g)\circ\tau`$ in that basis. Use these same matrices for both groups. For $`M^\vee=\mathrm{Hom}_{\mathbb Z}(M,\mathbb Z)`$, define $`D_M(g)\lambda=\lambda\circ r_M(g^{-1})`$. The free abelian group $`M^\vee\otimes_{\mathbb Z}\mathbb Z^d`$ has the integer-linear endomorphism

```math
\widetilde A_M=\sum_{g\in\Delta}D_M(g)\otimes N_g.
```

After extension of scalars to $`k`$, identify this tensor product with $`H_M`$ by sending the reduction of $`\lambda\otimes v`$ to $`x\mapsto\lambda(x)\bar v`$, where $`\bar v`$ is the vector in $`B`$ with the reduced coordinates of $`v`$. This is an isomorphism, as can be seen by taking a basis of $`M`$ and its dual basis. On such a tensor the reduced $`g`$-summand sends the associated map to $`x\mapsto\lambda(r_M(g^{-1})x)\sigma(g)\tau(\bar v)`$, which is the corresponding summand of $`A_M`$. Hence $`A_M`$ is the reduction of $`\widetilde A_M`$.

After extension of scalars to $`\mathbb R`$, identify $`M^\vee\otimes_{\mathbb Z}\mathbb R`$ with $`\mathrm{Hom}_{\mathbb Z}(M,\mathbb R)`$ by evaluating on a basis of $`M`$. For $`P`$, let $`\delta_z`$ be the coordinate functional dual to $`e_z`$. Then $`D_P(g)\delta_z=\delta_{g\cdot z}`$, as follows by evaluation on the $`e_w`$. For $`L`$, the descended identity gives $`D_L(g)\bar\Lambda_z=\bar\Lambda_{g\cdot z}`$. The real-linear isomorphism sending $`\delta_z`$ to $`\bar\Lambda_z`$ thus intertwines $`D_P(g)`$ and $`D_L(g)`$ for every $`g`$. Tensoring it with the identity on $`\mathbb R^d`$ conjugates the real extensions of $`\widetilde A_P`$ and $`\widetilde A_L`$, because their corresponding summands have the same second factor $`N_g`$.

The two real extensions have equal characteristic polynomials by invariance under change of basis. Taking characteristic polynomials commutes with mapping the matrix entries along a ring homomorphism, by the determinant formula for $`\det(XI-A)`$. Since $`\mathbb Z\to\mathbb R`$ is injective, the integer characteristic polynomials of $`\widetilde A_P`$ and $`\widetilde A_L`$ are equal. Reducing them to $`k`$ gives equal characteristic polynomials for $`A_P`$ and $`A_L`$, so $`m_P=m_L`$. Their fixed subspaces therefore have the same finite cardinality. The two bijections above give the claimed equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GreenbergWiles/ExtendCharacter.lean#L64-L99)

```lean
/-- Let a finite group Δ act on a finite set Z, a finitely generated abelian group C and a finite
projective 𝔽_l[Δ]-module B (∑ gτg⁻¹ = 1). If an equivariant C → ℝ^Z has full rank and rank C ≤ #Z,
then #Hom_Δ(C/torsion, B) = #Map_Δ(Z, B). -/
lemma card_hom_lattice_eq_card_equivariant (l : ℕ) [NeZero l] [Module.Finite ℤ C] {Δ Z : Type}
  [Group Δ] [Fintype Δ] [Finite
  B] [MulAction Δ Z] [Fact l.Prime] {σ : Representation ℤ Δ B} {τ : B →+ B} (hτ : ∀ a, ∑ g, σ g (τ
  (σ g⁻¹ a)) = a) [Module (ZMod l) B] {ρ} {Λ : Z → C →ₗ[ℤ] ℝ} (h : ∀ g z y, Λ z (ρ g⁻¹ y) = Λ (g •
  z) y) (hi : LinearIndependent ℝ Λ) (hr : finrank ℤ C ≤ .card Z) : Nat.card {f : IntertwiningMap
  ρ σ // torsion ℤ C ≤ ker f.1} = .card {F : Z → B // ∀ g z, F (g • z) = σ g (F z)} := by
  let c := finBasis (ZMod l) B
  let N g i j : ℤ := (c.repr (σ g (τ (c j))) i).val
  let ρ' := ρ.quotient (torsion ..) fun g _ ↦ .imp (by simp_all [← map_smul])
  have i := hi.of_comp (lcomp ℝ ℝ (mkQ _)) (v := fun z ↦ liftQ (torsion ℤ C) _ fun _ ⟨_, h⟩ ↦ by
    simpa [Submonoid.smul_def] using congr(Λ z $h))
  have := i.finite
  have k {L ι} [AddCommGroup L] [Free ℤ L] [Module.Finite ℤ L] [Finite ι] (b :
    Basis ι ℤ L) ρ : Nat.card (linHom ρ σ).invariants = .card _ ^ ((∑ g, (toMatrix b b (ρ
    g⁻¹))ᵀ.kronecker (of (N g))).charpoly.map (algebraMap _ (ZMod l))).rootMultiplicity 1 := (by
  let π := ((∑ g, ρ.linHom σ g) ∘ₗ .compRight ℤ τ.toIntLinearMap).toAddMonoidHom.toZModLinearMap l
  rw [← charpoly_map, (?_ : map _ _ = _), π.charpoly_toMatrix (((Pi.basis fun _ ↦ c).reindex
   (.sigmaEquivProd ..)).map (b.constr _)), ← finrank_maxGenEigenspace_eq, ← natCard_eq_pow_finrank]
  congr! 3 with x; simp [-mem_invariants]; use (fun _ ↦ ⟨1, by ext; simp_all [π,
    isIntertwiningMap_iff]⟩), (·.rec (·.rec (by bound) (fun _ I _ ↦ (sub_mem_iff_right
    (invariants _) (self_norm_apply _ · _)).1 ∘ I _) x))
  aesop)
  let γ := basisOfLinearIndependentOfCardEqFinrank' _ i (i.fintype_card_le_finrank.antisymm (by
    simp_all [finrank_linearMap]))
  rw [card_congr (.trans (.mk (fun ⟨f, h⟩ ↦ ⟨liftQ _ _ h, (linearMap_qext _ <| f.2 ·)⟩) (⟨·.comp ⟨_,
    fun _ ↦ rfl⟩, le_comap_mkQ _ (ker _)⟩)) (invariantsEquivIntertwiningMap ρ' _).symm.toEquiv),
    k (finBasis ..), ← (k (basis ..) (ofMulAction ..)).symm.trans (card_congr (((basis ..).constr
    ℕ).symm.subtypeEquiv fun _ ↦ inv_surjective.forall.trans (by simp [MonoidAlgebra.lhom_ext'_iff,
    LinearMap.ext_ring_iff, inv_apply_eq_iff])))]
  congr 3
  simp [← (Polynomial.map_injective _ (algebraMap _ ℝ).injective_int).eq_iff, ← charpoly_map]
  convert ((∑ g, TensorProduct.map (lcomp ℝ ℝ (ρ' g⁻¹)) (toLin' (of (N g · ·)))).charpoly_toMatrix
    (.tensorProduct (.ofEquivFun ((finBasis ..).constr ℝ).symm) (Pi.basisFun ..))).trans
    (charpoly_toMatrix _ (γ.tensorProduct (Pi.basisFun ..))).symm <;> ext ⟨⟩ ⟨⟩ <;> simp [mul_comm,
    basis, Finsupp.single_apply, eq_inv_smul_iff, eq_comm, show ∀ g z, (ρ' g⁻¹).lcomp ℝ ℝ (γ z) = γ
    (g • z) by clear * - h; aesop]
```
