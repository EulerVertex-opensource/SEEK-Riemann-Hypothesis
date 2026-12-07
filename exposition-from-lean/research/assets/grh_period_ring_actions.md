---
type: lemma
title: "Frobenius, Galois actions, and scalar structures on the period rings"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_frob_gal, grh_eps_root, lib_amax_bmax, grh_bd_r_plus_2, grh_theta_equiv]
tags: [lean, grh-lean, instance-node]
formal:
  system: lean4
  decl: "actAmax"
  module: "Lib.PadicHodge.PeriodRings.AmaxStructure"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/PeriodRings/AmaxStructure.lean"
  lines: "215-232"
---

## Statement

**Setting.** Fix a prime $`p`$, put $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$, and write $`M`$ for the [product monoid](../definitions/grh_frob_gal.md) $`\mathbb N\times G_p`$ with multiplication $`(n,g)(k,h)=(n+k,gh)`$. Write $`A_{\inf}=W(\mathcal O^\flat)`$ for the $`p`$-typical Witt vectors of the tilt of the integers of $`\mathbb C_p`$. The element $`\xi=\sum_{i=0}^{p-1}[\varepsilon^{1/p}]^i`$ uses the [chosen cyclotomic element](../definitions/grh_eps_root.md) and its Teichmüller lift. Use the [completed ring and its localization](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) and the canonical maps in the following constructions.
```math
A_{\max}=\bigl(A_{\inf}[X]/(pX-\xi)\bigr)^{\wedge}_{(p)},\qquad
B^+=A_{\max}[1/p],\qquad
D^+=(B^+)^{\wedge}_{(\xi)},\qquad D=\mathrm{Frac}(D^+).
```
Here $`D^+`$ is the [positive de Rham period ring](../definitions/grh_bd_r_plus_2.md). On $`A_{\inf}`$, $`(n,g)`$ acts by Witt functoriality from the action on the tilt given by $`g`$ followed by $`n`$ iterations of Frobenius. For an action on scalars $`R`$ and on a space $`T`$ with scalar multiplication $`r\cdot x`$, compatibility below means the identity $`m(r\cdot x)=(mr)\cdot(mx)`$. For an $`R`$-algebra $`T`$ the scalar product is $`\iota(r)x`$, where $`\iota:R\to T`$ is its structure map.

1. $`M`$ acts on $`A_{\max}`$ by unital ring endomorphisms.
2. This action is compatible with $`A_{\inf}`$-scalars on $`A_{\max}`$.
3. $`M`$ acts on $`B^+`$ by unital ring endomorphisms.
4. The action on $`B^+`$ is compatible with $`A_{\max}`$-scalars.
5. The action on $`B^+`$ is compatible with $`A_{\inf}`$-scalars.
6. $`B^+`$ has a $`\mathbb Q_p`$-algebra structure given by extending $`\mathbb Z_p\to B^+`$ to its fraction field.
7. On every commutative ring $`A`$ with an $`M`$-action by ring endomorphisms, $`g\mapsto(0,g)`$ induces a $`G_p`$-action by ring endomorphisms.
8. Let $`S,A`$ be commutative rings with such $`M`$-actions and let $`S`$ act by scalars on $`A`$. If their $`M`$-actions are compatible with that scalar multiplication, the restricted $`G_p`$-actions are compatible with it as well.
9. $`G_p`$ acts by unital ring endomorphisms on $`D^+`$.
10. Suppose a commutative ring $`R`$ has a scalar operation of $`G_p`$, $`B^+`$ is an $`R`$-algebra, and the $`G_p`$-operations on $`R,B^+`$ are compatible with its $`R`$-scalars. Then the $`G_p`$-operations on $`R,D^+`$ are compatible with $`R`$-scalars on $`D^+`$ through $`B^+`$.
11. For each commutative ring $`R`$ for which $`D^+`$ is an $`R`$-algebra, $`D`$ inherits an $`R`$-algebra structure.
12. Suppose $`R,S`$ are commutative rings, $`R`$ acts by scalars on $`S`$, and $`D^+`$ is an algebra over each. If $`(r\cdot s)\cdot x=r\cdot(s\cdot x)`$ for $`r\in R`$, $`s\in S`$, $`x\in D^+`$, the same scalar-tower identity holds for $`x\in D`$.
13. $`D`$ with the canonical map from $`D^+`$ is a fraction ring of $`D^+`$, that is, its localization at the non-zero-divisors.
14. If $`D^+`$ is an $`R`$-algebra for a commutative ring $`R`$ and $`R`$ acts faithfully on $`D^+`$, then it acts faithfully on $`D`$. Thus two scalars that act identically on all of $`D`$ coincide.
15. $`G_p`$ acts by unital ring endomorphisms on $`D`$.

## Proof

1. Fix $`m=(n,g)\in M`$. We first show that $`m\xi\in(p,\xi)`$ in $`A_{\inf}`$. Fontaine's map $`\theta\colon A_{\inf}\to\mathcal O_C`$ is $`G_p`$-equivariant and has kernel $`(\xi)`$, so $`\theta(g\xi)=g(\theta(\xi))=0`$ and hence $`g\xi\in(\xi)`$ in $`A_{\inf}`$. Since $`\mathcal O^\flat`$ is a perfect ring of characteristic $`p`$, the $`0`$-th Witt coordinate $`a\mapsto a_0`$ identifies $`A_{\inf}/pA_{\inf}`$ with $`\mathcal O^\flat`$ (with kernel $`pA_{\inf}`$), and Witt functoriality gives $`(m\xi)_0=((g\xi)_0)^{p^n}`$. From $`\xi\mid g\xi`$ in $`A_{\inf}`$ we obtain $`\xi_0\mid (g\xi)_0`$ in $`\mathcal O^\flat`$, and since $`p^n\ge 1`$ we have $`(g\xi)_0\mid ((g\xi)_0)^{p^n}=(m\xi)_0`$, hence $`\xi_0\mid (m\xi)_0`$ in $`\mathcal O^\flat`$. Lifting this divisibility modulo $`pA_{\inf}`$ back to $`A_{\inf}`$ yields $`m\xi\in(p,\xi)`$. Write $`\iota\colon A_{\inf}\to A_{\max}`$ for the structure map and $`X\in A_{\max}`$ for the image of the indeterminate, so $`pX=\iota(\xi)`$. Writing $`m\xi=pu+v\xi`$ with $`u,v\in A_{\inf}`$ gives $`\iota(m\xi)=p(\iota(u)+\iota(v)X)`$ in $`A_{\max}`$, so we may set $`x_m=\iota(u)+\iota(v)X\in A_{\max}`$ with $`px_m=\iota(m\xi)`$. The ring homomorphism $`A_{\inf}[X]\to A_{\max}`$ given by $`a\mapsto\iota(ma)`$ on $`A_{\inf}`$ and $`X\mapsto x_m`$ vanishes on $`pX-\xi`$, hence factors through $`A_{\inf}[X]/(pX-\xi)\to A_{\max}`$; because it sends $`(p)`$ into $`(p)`$ and $`A_{\max}`$ is $`p`$-adically complete, functoriality of $`p`$-adic completion yields a unital ring endomorphism $`\phi_m`$ of $`A_{\max}`$ with $`\phi_m(\iota(a))=\iota(ma)`$ for all $`a\in A_{\inf}`$. To see that any two unital ring endomorphisms $`F,G`$ of $`A_{\max}`$ agreeing on $`\iota(A_{\inf})`$ coincide, fix $`y\in A_{\max}`$ and $`k\in\mathbb N`$. Because $`A_{\max}`$ is the $`p`$-adic completion of $`A_{\inf}[X]/(pX-\xi)`$, the canonical map $`A_{\inf}[X]\to A_{\max}/p^k A_{\max}`$ is surjective, so there exist $`d\in\mathbb N`$, $`c_0,\dots,c_d\in A_{\inf}`$, and $`w\in A_{\max}`$ with $`y-p^k w=\sum_{j=0}^d\iota(c_j)X^j`$. Multiplying by $`p^d`$ and using $`pX=\iota(\xi)`$ gives $`p^d(y-p^k w)=\sum_{j=0}^d\iota(c_j)p^{d-j}(pX)^j=\iota(a)`$, where $`a=\sum_{j=0}^d c_j p^{d-j}\xi^j\in A_{\inf}`$. Applying $`F`$ and $`G`$ yields $`p^d F(y-p^k w)=F(\iota(a))=G(\iota(a))=p^d G(y-p^k w)`$. Canceling $`p^d`$ using $`p`$-torsion-freeness of $`A_{\max}`$ gives $`F(y)-G(y)=p^k(F(w)-G(w))\in p^k A_{\max}`$. Since this holds for every $`k\in\mathbb N`$ and $`A_{\max}`$ is $`p`$-adically separated, $`F(y)=G(y)`$, so $`F=G`$. Uniqueness gives the identity and composition laws on $`A_{\max}`$ from those on $`A_{\inf}`$: $`\phi_{(0,1)}`$ agrees with $`\mathrm{id}_{A_{\max}}`$ on $`\iota(A_{\inf})`$, and for $`m_1,m_2\in M`$ both $`\phi_{m_1 m_2}`$ and $`\phi_{m_1}\circ\phi_{m_2}`$ send $`\iota(a)`$ to $`\iota((m_1 m_2)a)`$.
2. By the lift in part 1, $`m(\iota(a))=\iota(ma)`$ for $`a\in A_{\inf}`$. Apply multiplicativity to $`\iota(a)x`$.
3. Each endomorphism fixes the integer $`p`$, whose image in $`B^+`$ is a unit. Localize the endomorphism from part 1, sending $`a/p^k`$ to $`(ma)/p^k`$. The localization property gives the action laws.
4. The localization lift agrees with the given endomorphism on each numerator. Multiplicativity gives compatibility with $`A_{\max}`$-scalars.
5. Compose the coefficient map of part 2 with the localization map of part 4. The composite intertwines the actions, so multiplying by the image of a coefficient commutes with the action in the stated sense.
6. Every nonzero $`p`$-adic integer is a power of $`p`$ times a unit. Its image in $`B^+`$ is invertible. The universal property of $`\mathbb Q_p=\mathrm{Frac}(\mathbb Z_p)`$ extends the coefficient homomorphism and gives the algebra structure.
7. Precompose the $`M`$-action with the monoid homomorphism $`g\mapsto(0,g)`$.
8. Substitute $`m=(0,g)`$ into the assumed compatibility identity, using part 7 on both rings.
9. By parts 3, 5, 7, and 8, $`G_p`$ acts on $`B^+`$ by unital ring endomorphisms compatibly with $`A_{\inf}`$-scalars, so each $`g\in G_p`$ sends the image of $`\xi`$ in $`B^+`$ to the image of $`g\xi\in A_{\inf}`$. Since $`g\xi\in(\xi)`$ in $`A_{\inf}`$ by part 1 (equivalently, the image of $`g\xi`$ under the [map with kernel](../definitions/grh_theta_equiv.md) $`(\xi)`$ is zero, by restriction to $`A_{\inf}`$ and Galois equivariance of Fontaine's map there), each $`g`$ preserves the ideal $`(\xi)`$ of $`B^+`$ and hence all its powers $`(\xi)^k`$. The endomorphism of $`B^+`$ thus induces compatible unital ring endomorphisms on $`B^+/(\xi)^k`$ and hence a unital ring endomorphism of their inverse limit $`D^+`$. The identity and multiplication laws hold after each quotient projection, so they hold on $`D^+`$.
10. The completion map intertwines the actions by construction in part 9. For $`r\in R`$, first use scalar compatibility on $`B^+`$ (at $`1`$) and then this intertwining identity on the image of $`r`$. Multiplication in $`D^+`$ gives the desired scalar identity for all $`x`$.
11. Compose $`R\to D^+`$ with the canonical fraction map $`D^+\to D`$.
12. Apply the canonical fraction map to the assumed scalar-tower equality at $`x=1`$ in $`D^+`$. Multiplying the resulting equality of scalar images by any fraction gives the identity in $`D`$.
13. The construction of $`D`$ localizes $`D^+`$ at its non-zero-divisors. They become units, every element is a fraction, and equality of fractions is the localization equality.
14. If two scalars act alike on $`D`$, evaluate at $`1`$. Their images from $`D^+`$ are equal in $`D`$. The canonical map into this localization is injective, so the scalars have equal images in $`D^+`$ and act alike there. Faithfulness on $`D^+`$ makes them equal.
15. Each $`g\in G_p`$ acts on $`D^+`$ by a ring automorphism, with inverse given by $`g^{-1}`$ in part 9, so it maps non-zero-divisors of $`D^+`$ to non-zero-divisors (if $`g(b)y=0`$ with $`b`$ a non-zero-divisor, applying $`g^{-1}`$ gives $`b\,g^{-1}(y)=0`$, hence $`g^{-1}(y)=0`$ and $`y=0`$). The composite of $`g`$ with the canonical map $`D^+\to D`$ therefore sends non-zero-divisors to units in $`D`$, so by the universal property of localization (part 13) it extends uniquely to a unital ring endomorphism of $`D`$ sending each fraction $`a/b`$ to $`(ga)/(gb)`$. By uniqueness in the localization property, the identity and composition laws on $`D`$ follow from those on $`D^+`$.

## Formalization

[Parts 1–6, lines 215–232](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/PeriodRings/AmaxStructure.lean#L215-L232)

```lean
instance actAmax : MulSemiringAction FrobGal Amax :=
  extendAction _ _ _ (fun _ ↦ (exists_lift ((algebraMap ..).comp (toRingHom ..)) _ (@pow_one .. ▸
  p_pow_dvd_of_mem_pow (by simp)).choose_spec).choose_spec.1) fun h ↦ ringHom_ext_of_approx
  (exists_algebraMap_eq_p_pow_mul_sub · · |>.rec fun _ ⟨a, _, e⟩ ↦ ⟨_, by simpa [e, pow_mem,
  mul_cancel_left_mem_nonZeroDivisors, p_mem_nonZeroDivisors] using (h a), _, sub_sub_self ..⟩)

instance : SMulDistribClass FrobGal Ainf Amax :=
  smulDistribClass_of_tower (by delta actAmax; generalize_proofs; tauto)

/-- Frobenius and `G_p` act on `B⁺`. -/
instance actBPlus : MulSemiringAction FrobGal BPlus := locAction _ (p : Amax) (by simp)

instance : SMulDistribClass FrobGal Amax BPlus := smulDistribClass_of_tower (lift_eq _)

instance : SMulDistribClass FrobGal Ainf BPlus := smulDistribClass_of_tower (lift_eq _)

instance : Algebra ℚ_[p] BPlus := (IsLocalization.lift (g := algebraMap ℤ_[p] _) fun y : _⁰ ↦
  PadicInt.unitCoeff_spec (coe_ne_zero y) ▸ by simp).toAlgebra
```

[Part 7, lines 138–139](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/PeriodRings/Ainf.lean#L138-L139)

```lean
instance (priority := 100) FrobGal.galAct : MulSemiringAction (Gp p) A :=
  compHom (M := FrobGal) _ (.inr ..)
```

[Part 8, lines 174–175](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/PeriodRings/Ainf.lean#L174-L175)

```lean
instance [SMul S A] [SMulDistribClass FrobGal S A] : SMulDistribClass (Gp p) S A :=
  ⟨(smul_distrib_smul <| (1, ·) ·)⟩
```

[Parts 9–10, lines 147–153](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/PeriodRings/BdR.lean#L147-L153)

```lean
instance actBdRPlus : MulSemiringAction (Gp p) BdRPlus := by
  apply actionOfHoms _ fun g ↦
    adicMap (toRingHom _ _ g) (by simp [mem_span_singleton, ↓← thetaBPlus_eq_zero_iff])
    <;> intros <;> exact DFunLike.ext' (map_ext _ fun _ ↦ ext_evalₐ (by simp [mul_smul]))

instance : SMulDistribClass (Gp p) R BdRPlus := smulDistribClass_of_tower fun _ :
  BPlus ↦ by apply adicMap_algebraMap
```

[Parts 11–14, lines 158–160](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/PeriodRings/BdR.lean#L158-L160)

```lean
variable [Algebra R BdRPlus] [Algebra S BdRPlus] [IsScalarTower R S BdRPlus]
  [FaithfulSMul R BdRPlus] in
deriving instance Algebra R, IsScalarTower R S, IsFractionRing BdRPlus, FaithfulSMul R for @BdR p _
```

[Part 15, lines 164–165](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/PeriodRings/BdR.lean#L164-L165)

```lean
/-- `G_p` acts on `B_dR`. -/
instance actBdR : MulSemiringAction (Gp p) BdR := mulSemiringAction _ BdRPlus _
```
