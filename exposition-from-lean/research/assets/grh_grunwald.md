---
type: lemma
title: "Grunwald’s theorem in prime exponent for finite ideles"
status: draft
source:
  kind: note
depends_on: [grh_exists_sup_ideles_unit_off_eq_top, grh_chebotarev, grh_dirichlet_unit_theorem, grh_exists_comp_artin_map, grh_artin_map_surjective_2]
uses_definitions: [grh_artin_map_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "grunwald"
  module: "Lib.ClassField.Grunwald.Grunwald"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Grunwald/Grunwald.lean"
  lines: "19-50"
  statement_hash: "875232c716e2"
  proof_hash: "53cdbe43e09e"
---

## Statement

Let $`E`$ be a totally complex number field with a chosen embedding into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$. Put $`G=\mathrm{Gal}(\Omega/E)`$ with its profinite topology, and let $`J_E^f=(\mathbb A_{E,f})^\times`$ be the group of finite ideles. Write $`\mathrm{Art}:J_E^f\to G^{\mathrm{ab}}`$ for the [global Artin map](../definitions/grh_artin_map_2.md), where $`G^{\mathrm{ab}}=G/\overline{[G,G]}`$. For a finite place $`u`$, let $`E_u`$ be the completion, $`q_u`$ the cardinality of the residue field, and $`v_u`$ the multiplicative valuation. Write $`\iota_u(x)`$ for the finite idele with component $`x`$ at $`u`$ and $`1`$ elsewhere.

Let $`p`$ be a prime natural number, let $`S`$ be a finite set of finite places of $`E`$, and let $`\psi:J_E^f\to\mathbb Q/\mathbb Z`$ be a group homomorphism with open kernel such that $`p\psi(a)=0`$ for every $`a\in J_E^f`$. The target $`\mathbb Q/\mathbb Z`$ is written additively and given the discrete topology. Then there is a continuous homomorphism $`\chi:G\to\mathbb Q/\mathbb Z`$ with $`p\chi=0`$ such that, for every finite place $`u`$ and every $`x\in E_u^\times`$ satisfying $`u\in S`$ or both $`q_u`$ is not prime and $`v_u(x)=1`$,

```math
\chi^{\mathrm{ab}}\bigl(\mathrm{Art}(\iota_u(x))\bigr)=\psi(\iota_u(x)),
```

where $`\chi^{\mathrm{ab}}:G^{\mathrm{ab}}\to\mathbb Q/\mathbb Z`$ is the homomorphism induced by $`\chi`$ on the topological abelianisation.

## Proof

Write $`J=J_E^f`$, let $`d:E^\times\to J`$, $`d(z)=z_f`$, be the diagonal map, and set $`P=d(E^\times)`$. For a set of finite places $`T`$, write $`B_T=(\mathbb A_{E,f}^{\mathrm{int},T})^\times`$ for the subgroup of finite ideles that are units outside $`T`$, the subgroup of ideles whose components outside $`T`$ have valuation $`1`$. By [principal representatives with a common finite set of exceptional places](grh_exists_sup_ideles_unit_off_eq_top.md), there is a finite $`T\supseteq S`$ with $`P B_T=J`$. Let $`U_T`$ be the group of $`T`$-units of $`E`$. In particular, $`d(z)\in B_T`$ implies $`z\in U_T`$, since the components of $`d(z)`$ are the local images of $`z`$. [Dirichlet's](grh_dirichlet_unit_theorem.md) $`S`$-unit theorem gives finite generation of $`U_T`$. Thus $`U_T/U_T^p`$ is finite. Indeed, the images of a finite generating set have order dividing $`p`$, so this quotient is a quotient of a finite direct product of copies of $`\mathbb Z/p\mathbb Z`$.

For each class $`c\in U_T/U_T^p`$, choose a representative $`z_c`$. The value $`\psi(d(z_c))`$ depends only on $`c`$ because $`\psi`$ kills $`p`$th powers. Let $`C`$ be the finite set of classes for which that value is nonzero. For each $`c\in C`$, choose $`r_c\in\Omega`$ with $`r_c^p=z_c`$, using the existence of $`n`$th roots in an absolutely integrally closed ring and identifying $`E`$ with its image in $`\Omega`$.

Let $`H`$ be the kernel of the mod-$`p`$ cyclotomic character $`\bar\chi_p`$, and let $`L=\Omega^H`$. The subgroup $`H`$ is open and hence closed. By the dimension of the fixed field of a closed subgroup and the identification of $`G/H`$ with the image of the cyclotomic character, the degree $`m=[L:E]`$ is the order of a subgroup of $`(\mathbb Z/p\mathbb Z)^\times`$. Therefore $`m`$ divides $`p-1`$ and is coprime to $`p`$.

For each $`c\in C`$, the set

```math
W_c=\{\sigma\in H:\sigma(r_c)\ne r_c\}
```

is open by closedness of orbit preimages under a profinite Galois action and the openness of $`H`$. It is nonempty. Otherwise $`r_c\in L`$, so $`y=N_{L/E}(r_c)`$ is in $`E^\times`$ and $`y^p=N_{L/E}(z_c)=z_c^m`$. Choose integers $`a,b`$ with $`am+bp=1`$. Then $`(y^a z_c^b)^p=z_c`$. Applying $`\psi\circ d`$ gives $`\psi(d(z_c))=0`$, contrary to $`c\in C`$.

Apply the [Chebotarev density theorem](grh_chebotarev.md) to each $`W_c`$, excluding $`T`$. It gives a finite place $`v_c\notin T`$ with $`q_{v_c}`$ prime, a place $`A_c`$ of $`\Omega`$ over $`v_c`$, and a Frobenius element $`\sigma_c\in W_c`$ at $`A_c`$. In particular $`\sigma_c`$ belongs to the decomposition group at $`A_c`$ and its mod-$`p`$ cyclotomic character is $`1`$. If $`z_c`$ were a $`p`$th power in $`E_{v_c}^\times`$, then, since an element of the decomposition group with trivial cyclotomic character fixes the $`p`$th roots of a local $`p`$th power, we would have $`\sigma_c(r_c)=r_c`$. This contradicts $`\sigma_c\in W_c`$. Thus $`z_c`$ is not a local $`p`$th power at $`v_c`$.

For each $`c\in C`$ let $`R_c`$ be the inverse image of $`(E_{v_c}^\times)^p`$ under the component map $`a\mapsto a_{v_c}`$, and put $`B=B_T\cap\bigcap_{c\in C}R_c`$. We claim $`\psi`$ vanishes on $`B\cap P`$. Suppose $`d(z)\in B`$ and $`\psi(d(z))\ne 0`$. Since $`d(z)\in B_T`$, we have $`z\in U_T`$, and its class $`c`$ lies in $`C`$. Write $`z=z_c w^p`$ with $`w\in U_T`$. Since $`d(z)\in R_c`$, the image of $`z`$ at $`v_c`$ is a $`p`$th power. Dividing it by the local image of $`w^p`$ makes $`z_c`$ a $`p`$th power there as well, a contradiction.

Apply extension of a homomorphism to a divisible abelian group while killing a subgroup to the inclusion $`B\hookrightarrow J`$, the restriction $`\psi|_B`$, and the subgroup $`P`$. The claim supplies its compatibility condition, and the target $`\mathbb Q/\mathbb Z`$ is divisible. We obtain a homomorphism $`\theta:J\to\mathbb Q/\mathbb Z`$ which vanishes on $`P`$ and agrees with $`\psi`$ on $`B`$. It is continuous. The subgroup $`B_T`$ is open by openness of the subgroup of finite ideles that are units outside a set of places. Each local $`p`$th-power subgroup is open, since a subgroup containing all $`n`$th powers in a completion is open and $`p\ne 0`$, so each $`R_c`$ is open by continuity of the local component map. Finiteness of $`C`$ makes $`B`$ open. The kernel of $`\theta`$ contains the open subgroup $`B\cap\ker\psi`$ and is therefore open, being a union of its cosets. Continuity follows from continuity of a homomorphism with open kernel.

For any $`j\in J`$, write $`j=d(z)b`$ with $`b\in B_T`$, using $`P B_T=J`$. Then $`b^p\in B`$. Indeed $`b^p\in B_T`$, and its component at every $`v_c`$ is a $`p`$th power. Consequently

```math
p\theta(j)=\theta(b^p)=\psi(b^p)=p\psi(b)=0.
```

Since $`E`$ is totally complex and $`\theta`$ is continuous and trivial on principal ideles, [factorization of finite idele homomorphisms through the global Artin map](grh_exists_comp_artin_map.md) gives a continuous character $`\chi:G\to\mathbb Q/\mathbb Z`$ satisfying $`\chi(g)=\theta(j)`$ whenever $`\mathrm{Art}(j)`$ is the class of $`g`$. For every $`g`$, such a $`j`$ exists by [surjectivity of the global Artin map on finite ideles](grh_artin_map_surjective_2.md). Thus $`p\chi=0`$. The kernel of $`\chi`$ is closed and contains the commutator subgroup, so $`\chi`$ induces $`\chi^{\mathrm{ab}}`$ on $`G^{\mathrm{ab}}`$. Taking a representative $`g`$ of $`\mathrm{Art}(j)`$ gives $`\chi^{\mathrm{ab}}(\mathrm{Art}(j))=\theta(j)`$ for every $`j\in J`$.

Finally, let $`u`$ and $`x`$ satisfy the stated condition. If $`u\in S`$, then $`u\in T`$. In the other case $`v_u(x)=1`$. In either case $`\iota_u(x)\in B_T`$, since all its other components are $`1`$. Moreover $`u`$ differs from every $`v_c`$. This follows from $`v_c\notin T`$ if $`u\in S`$, and from primality of $`q_{v_c}`$ if $`q_u`$ is not prime. Hence the component of $`\iota_u(x)`$ at each $`v_c`$ equals $`1`$ by the component of a local idele at a different finite place, so $`\iota_u(x)\in B`$. On $`B`$ we have $`\theta=\psi`$, which gives the required equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Grunwald/Grunwald.lean#L19-L50)

```lean
/-- Grunwald in prime exponent: for E totally complex, S finite, ψ a ℚ/ℤ-valued character of the
finite ideles with open kernel, pψ = 0, some Galois character χ, pχ = 0, has χ∘Art = ψ on
E_u^× for u ∈ S and on local units where N u is not prime.

Known result: Grunwald–Wang theorem in prime exponent. -/
lemma grunwald [NumberField.IsTotallyComplex E] {p S} (hp : p.Prime) (hS : Set.Finite S)
    (ψ : _ →* _) (c : ψ.ker.IsOpen) (t : ∀ a, ψ a ^ p = 1) : ∃ χ, p • χ = 0 ∧ ∀ u x, u ∈ S ∨
    ¬u.q.Prime ∧ Valued.v x.1 = 1 → QZChar.abelianLift χ (artinMap Gal(Ω/E) (locIdele u x)) =
  ψ (locIdele u x) := by
  obtain ⟨_, T, f, _, -, g⟩ := Fact.mk hp, exists_sup_idelesUnitOff_eq_top hS
  let N := (@powMonoidHom (T.unit E) _ p).range
  choose r hr using IsAIC.exists_pow_eq (A := Ω) p
  choose v _ _ A H σ K F using fun q : {q : _ ⧸ N // ψ (principalIdele q.out) ≠ 1} ↦
    chebotarev (.sdiff Fact.out (isClosed_setOf_smul _ (· = _))) (Set.not_subset.1 fun h ↦
    ((pow_mem_range_pow_of_coprime (.of_dvd_left (by grw [finrank_fixedFieldOf, index_ker,
    card_subgroup_dvd_card, Nat.card_units]) (by simp [hp.one_le])) _).1
    ⟨Algebra.norm E (⟨_, (h ·.2)⟩ : fixedFieldOf (cycCharMod Ω p).ker), (map_pow ..).symm.trans
    ((congrArg _ (by bound)).trans (Algebra.norm_algebraMap q.1.out.1.1))⟩).elim
    fun z e ↦ q.2 ((Units.ofPow _ z hp.ne_zero e ^ p).ext e ▸ by simp [t])) f
  let R q := (powMonoidHom p).range.comap (ideleAt (v q))
  obtain ⟨_, θ, k, hB⟩ := N.finiteIndex_iff.2 (index_range_pow_eq
    (mod_cast @cokerKerIndex_eq_pow_finrank _ _ _ _ (SUnit.dirichlet_unit_theorem f).1)).1,
    exists_monoidHom_extend (d := by exact instDivisibleByQZInt) (idelesUnitOff T ⊓ iInf R).subtype
    (ψ.domRestrict _) principalIdele.range (by
    simp; rintro _ a b x ⟨⟩
    obtain ⟨⟨_, y, ⟨⟩⟩, e⟩ := QuotientGroup.mk_out_eq_mul N ⟨x, by aesop⟩
    exact by_contra fun _ ↦ (K ⟨_, e ▸ by simpa [t]⟩).2 ((H _).smul_root_eq_of_local_pow
      (congr($e.1 ∈ (R _).comap _).mpr (mul_mem (b ..) (by simp [R]))) (hr _) _ (F _).1.1 (K _).1))
  have ⟨μ, C, h⟩ := exists_comp_artinMap Gal(Ω/E) θ (.of_isOpen_ker _ ((_ ⊓ _ ⊓ iInf R).isOpen_mono
    (by simp_all [LE.le]) ((c.inter (isOpen_idelesUnitOff T)).and
    (coe_iInf.substr (isOpen_iInter_of_finite fun q ↦ (isOpen_of_forall_pow_mem hp.ne_zero
    (MonoidHom.mem_range.2 ⟨·, rfl⟩)).preimage_of_continuous))))) (k ⟨·, rfl⟩)
  use ⟨μ, C, μ.2⟩,
    Subtype.ext (funext (artinMap_surjective _ ⟦·⟧ |>.elim (congr($(h · _ ·) ^ p).trans
    (sup_le (c := (θ ^ p).ker) (by simp_all [LE.le]) (by simpa [t] using hB ⟨· ^ p, by simp [R,
    pow_mem ·]⟩) (g.ge ⟨⟩))))), fun w x _ ↦ .trans (by rcases _ : artinMap _ _; tauto) (hB ⟨locIdele
    w x, by simpa +contextual [← and_forall_ne w, R, show ∀ q, v q ≠ w by grind] using by tauto⟩)
```
