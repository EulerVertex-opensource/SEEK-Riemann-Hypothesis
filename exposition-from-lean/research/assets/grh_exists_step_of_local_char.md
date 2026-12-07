---
type: lemma
title: "A prime-degree CM step realizing a prescribed tame local character"
status: draft
source:
  kind: note
depends_on: [grh_grunwald, grh_abelian_lift_symmetrise, grh_artin_at_units_trivial_iff_unramified, grh_is_split_of_q_prime, grh_artin_map_loc_idele, grh_range_abelian_lift_artin_at, grh_is_step_step_field, grh_ncard_above_mul_rel_index, grh_nonempty_weil_data_of_unramified, lib_conjugacy_of_extended_valuations, grh_ramification_in_tower, lib_dedekind_different_theorem]
uses_definitions: [grh_embedded_number_field, grh_cm_type_2, grh_weil_data, grh_step_field, grh_is_step, grh_idele_char, grh_artin_at, grh_symmetrise, grh_cm_over, grh_stably_unram, grh_closure_place, grh_fin_place, grh_is_place_over_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_step_of_local_char"
  module: "Lib.GaloisRep.Main.AttachedDeterminant"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Main/AttachedDeterminant.lean"
  lines: "90-115"
  statement_hash: "cde666b94d23"
  proof_hash: "9d8b5abe6443"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$. Let $`E`$ be a CM number field with a chosen embedding into $`\Omega`$, a CM type, and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$ for that type. Let $`w`$ be a finite place of $`E`$ with $`\bar w\ne w`$, let $`A`$ be a valuation subring of $`\Omega`$ lying above $`w`$, and let $`p`$ be a prime natural number. Write $`E_w`$ for the completion, $`v_w`$ for its multiplicative valuation, and $`q_w`$ for the size of its residue field. Write $`\mathbb Q/\mathbb Z`$ multiplicatively in the target of the local character.

Let $`\chi\colon E_w^\times\to(\mathbb Q/\mathbb Z)_{\mathrm{mult}}`$ be a group homomorphism. Suppose that $`x_0\in E_w^\times`$ satisfies $`\chi(x_0)\ne 1`$, that $`\chi(x)^p=1`$ for every $`x\in E_w^\times`$, and that $`\chi(x^{q_w-1})=1`$ for every $`x\in E_w^\times`$ with $`v_w(x)=1`$.

Put $`G=\mathrm{Gal}(\Omega/E)`$. For a continuous additive character $`\theta\colon G\to\mathbb Q/\mathbb Z`$, with discrete target, write $`\theta^{\mathrm{ab}}`$ for its induced character on the topological abelianization of $`G`$, with values written multiplicatively. Write $`\mathrm{Art}_v\colon E_v^\times\to G^{\mathrm{ab}}`$ for the [local Artin map](../definitions/grh_artin_at.md) into this abelianization and $`\mathrm{Art}_E`$ for the Artin map on finite ideles. If $`\mathsf c`$ is the chosen complex conjugation on $`\Omega`$, put $`\theta^{\mathrm{sym}}(g)=\theta(g)+\theta(\mathsf cg\mathsf c)`$, the [symmetrisation](../definitions/grh_symmetrise.md) of $`\theta`$. The [finite idele character](../definitions/grh_idele_char.md) $`\theta_{\mathbb A}`$ is obtained by composing $`\theta^{\mathrm{ab}}\circ\mathrm{Art}_E`$ with $`t\mapsto e^{2\pi i t}`$, where $`t`$ is the underlying class in $`\mathbb Q/\mathbb Z`$.

There exists such a continuous character $`\nu`$ for which, on setting $`E'=\Omega^{\ker(\nu^{\mathrm{sym}})}`$, the [step field](../definitions/grh_step_field.md), there exist a finite place $`u`$ of $`E'`$ and Weil data on $`E'`$ for its induced CM type satisfying all of the following. The pair $`(E',\nu_{\mathbb A})`$ is a [step](../definitions/grh_is_step.md) over $`E`$, and $`E'/E`$ has degree $`p`$. The place $`u`$ satisfies $`\bar u\ne u`$, and for every finite place $`u'`$ of $`E'`$, the place of $`E`$ below $`u'`$ is $`w`$ if and only if $`u'=u`$. The valuation subring $`A`$ lies above $`u`$. The local character identities are

```math
\nu^{\mathrm{ab}}(\mathrm{Art}_w(x))=1
\quad\text{for every }x\in E_w^\times,
```

and

```math
(\nu^{\mathrm{sym}})^{\mathrm{ab}}(\mathrm{Art}_w(x))=\chi(x)
\quad\text{for every }x\in E_w^\times.
```

Here being a step means that $`E`$ contains a primitive $`5040`$th root of unity, that $`E'`$ is a CM number field Galois of prime degree over $`E`$, and that some $`b\in\mathcal O_{E'}`$ has $`\mathrm{Tr}_{E'/E}(b)=1`$. It also requires that $`\nu_{\mathbb A}`$ have open kernel and be trivial on principal ideles. For every finite idele $`z`$ of $`E`$, it requires $`\nu_{\mathbb A}(z\bar z)=1`$ if and only if $`z`$ is the product of the principal idele of some $`a\in E^\times`$ and the norm of some finite idele of $`E'`$.

## Proof

For a finite place $`v`$ of $`E`$, let $`x\mapsto[x]_v`$ denote the map to finite ideles that puts $`x\in E_v^\times`$ in the $`v`$-component and $`1`$ at every other place. Let $`C_v\colon E_v^\times\to E_{\bar v}^\times`$ be induced by complex conjugation. These maps satisfy $`C_{\bar v}C_v=\mathrm{id}`$, since their compositions extend the square of complex conjugation on the dense subfield $`E`$. By the conjugation of a local idele and the invariance of the valuation under conjugation, one has $`\overline{[x]_v}=[C_vx]_{\bar v}`$ and $`v_{\bar v}(C_vx)=v_v(x)`$.

Let $`S`$ consist of $`w`$, $`\bar w`$, and all finite places whose prime ideals contain $`p`$. This set is finite, since $`p\ne0`$. On the finite ideles of $`E`$ define $`\psi(a)=\chi((\bar a)_w)`$, using the $`w`$-component of the conjugate idele. This is a homomorphism with $`\psi(a)^p=1`$ for every $`a`$. On $`E_w`$ the map $`y\mapsto y^p`$ has strict derivative $`p`$ at $`1`$, which is nonzero since $`E_w`$ has characteristic zero. By the inverse function theorem its image contains a neighborhood of $`1`$. The preimage of this neighborhood under the continuous inclusion $`E_w^\times\to E_w`$ is a neighborhood of $`1`$ in $`E_w^\times`$. Each element of that preimage is a power $`y^p`$ with $`y\ne0`$, so $`\chi(y^p)=\chi(y)^p=1`$. Thus $`\ker\chi`$ contains an identity neighborhood and is open, since its translates by elements of the kernel cover the kernel. Conjugation on the finite adeles is continuous and hence acts continuously on finite ideles, acting on both the element and its inverse in the units topology. The component projection $`a\mapsto a_w`$ is continuous. Thus the kernel of $`\psi`$, the preimage of the kernel of $`\chi`$ under conjugation followed by projection, is open.

The CM field $`E`$ is totally complex, so [Grunwald's theorem in prime exponent](grh_grunwald.md) yields a continuous character $`\nu`$ with $`p\nu=0`$. With $`F_v(x)=\nu^{\mathrm{ab}}(\mathrm{Art}_v(x))`$, its matching property, using [the global Artin map on a finite idele supported at one place](grh_artin_map_loc_idele.md), reads

```math
F_v(x)=\psi([x]_v)
\quad\text{if } v\in S\text{ or if }q_v\text{ is composite and }v_v(x)=1.
```

Here the nonprime condition in Grunwald's theorem is equivalent to compositeness because $`q_v>1`$. The component formulas for $`[\cdot]_v`$ show that $`\psi([x]_v)=1`$ when $`\bar v\ne w`$ and $`\psi([x]_v)=\chi(C_vx)`$ when $`\bar v=w`$. In particular, $`F_w(x)=1`$ for all $`x`$ and $`F_{\bar w}(y)=\chi(C_{\bar w}y)`$ for all $`y`$. Applying [the evaluation of a symmetrised character on the Artin image of a finite idele](grh_abelian_lift_symmetrise.md) to $`[x]_v`$ and using the Artin map on local ideles gives

```math
(\nu^{\mathrm{sym}})^{\mathrm{ab}}(\mathrm{Art}_v(x))
=F_v(x)F_{\bar v}(C_vx).
```

At $`v=w`$ this is $`\chi(x)`$, since $`C_{\bar w}C_wx=x`$. Thus both local identities hold on all of $`E_w^\times`$.

We next show that $`\ker(\nu^{\mathrm{sym}})`$ contains the inertia group at every valuation subring of $`\Omega`$ above a place $`v`$ for which $`\bar v=v`$ or $`p`$ belongs to the prime ideal of $`v`$. First, if $`p`$ belongs to the prime ideal of $`w`$, then $`p\mid q_w`$ by the criterion for natural numbers in a prime above a rational prime, since the absolute norm $`q_w`$ belongs to that ideal. Consequently $`p`$ and $`q_w-1`$ are coprime. For $`y\in E_w^\times`$ with $`v_w(y)=1`$, both $`\chi(y)^p`$ and $`\chi(y)^{q_w-1}=\chi(y^{q_w-1})`$ equal $`1`$. Bézout's identity gives $`\chi(y)=1`$.

Now fix a place $`v`$ satisfying either condition in the inertia assertion and take $`x\in E_v^\times`$ with $`v_v(x)=1`$. If $`\bar v=v`$, then $`q_v`$ is nonprime because [a finite place of prime absolute norm is split](grh_is_split_of_q_prime.md), using the primitive $`5040`$th root supplied by the Weil data on $`E`$. If the prime ideal of $`v`$ contains $`p`$, then so does that of $`\bar v`$, since conjugation fixes the integer $`p`$. In either case the matching property applies to both $`F_v(x)`$ and $`F_{\bar v}(C_vx)`$, since $`C_v`$ preserves the valuation. Their product is $`1`$ when $`v`$ lies outside $`\{w,\bar w\}`$, as neither of the two conjugated local ideles contributes a component at $`w`$. If $`v`$ is $`w`$ or $`\bar w`$, then $`\bar v\ne v`$, so the prime ideal of $`v`$ contains $`p`$ and hence so does that of $`w`$. The only factor that can contribute is the value of $`\chi`$ on a valuation-one element of $`E_w^\times`$. That value is $`1`$ by the coprimality argument. This proves that the symmetrized character is trivial on the valuation-one subgroup at each of the indicated places. [The equivalence of triviality on local units and on inertia](grh_artin_at_units_trivial_iff_unramified.md) now gives the claimed inertia containment for every valuation subring above each such place.

Set $`H=\ker(\nu^{\mathrm{sym}})`$ and $`E'=\Omega^H`$, and let $`D_A`$ be the decomposition group of $`A`$ in $`G`$. The identity at $`w`$ gives $`(\nu^{\mathrm{sym}})^{\mathrm{ab}}(\mathrm{Art}_w(x_0))=\chi(x_0)\ne1`$. By [the description of the image of the local Artin map under a character](grh_range_abelian_lift_artin_at.md), there is $`g_0\in D_A`$ whose value under $`\nu^{\mathrm{sym}}`$, written multiplicatively, is $`\chi(x_0)`$. Hence $`g_0\notin H`$. Apply [the step cut out by a symmetrised Galois character](grh_is_step_step_field.md) with $`p\nu=0`$, $`\nu^{\mathrm{sym}}(g_0)\ne0`$ in additive notation, and the inertia containment at all places containing $`p`$. Its stable unramifiedness hypothesis on $`E`$ is supplied by the Weil data. It shows that $`(E',\nu_{\mathbb A})`$ is a step over $`E`$, and $`[E':E]=p`$.

By the existence of a finite place of the intermediate field below a valuation subring, there is a finite place $`u`$ of $`E'`$ above $`w`$ with $`A`$ above $`u`$. The subgroup $`H`$ is open and normal, since it is the kernel of a continuous character into a discrete abelian group. For its fixed field, [the count of places above a finite place times the decomposition-group index](grh_ncard_above_mul_rel_index.md) gives

```math
\#\{u'\text{ finite in }E'\mid u'|_E=w\}\,[D_A:D_A\cap H]=[E':E]=p.
```

The element $`g_0`$ makes $`D_A\cap H`$ a proper subgroup of $`D_A`$, so the index is greater than $`1`$. Primality of $`p`$ forces the index to equal $`p`$ and the number of places above $`w`$ to equal $`1`$. Thus $`u`$ is the unique such place. Since contraction of finite places commutes with conjugation, the place below $`\bar u`$ is $`\bar w`$, so $`\bar u\ne u`$.

Finally, the [compatible CM type](../definitions/grh_cm_over.md) on the step field equips $`E'`$ with the CM type extending that of $`E`$. At each infinite place it chooses the embedding in the conjugate pair whose restriction is the chosen embedding of $`E`$ at the place below. The primitive $`5040`$th root in $`E`$ remains primitive in $`E'`$, so $`E'`$ is [stably unramified](../definitions/grh_stably_unram.md). For any finite place $`v'`$ of $`E'`$ fixed by conjugation, the commutation of contraction with conjugation shows that the place $`v=v'|_E`$ is also fixed by conjugation. Since $`\Omega`$ is an algebraic closure of $`E'`$, the [extension theorem for valuations, part 1](../library/neukirch_algebraic_number_theory/assets/lib_conjugacy_of_extended_valuations.md) gives a valuation subring $`B`$ of $`\Omega`$ above $`v'`$. Its maximal ideal contracts to the prime of $`v'`$ in $`\mathcal O_{E'}`$ and hence to the prime of $`v`$ in $`\mathcal O_E`$. Thus the inertia containment at $`v`$ gives $`I_B\subseteq H`$. Applying the [ramification theorem for a tower, part 2](grh_ramification_in_tower.md) to $`B`$ above $`v'`$ and $`v`$, with the open subgroup $`H=\mathrm{Gal}(\Omega/E')`$, gives $`e(v'/v)=1`$. The residue fields are finite, so their extension is separable. Hence $`E'_{v'}/E_v`$ is unramified and its local different is the unit ideal. By [Dedekind's theorem on the different](../library/neukirch_algebraic_number_theory/assets/lib_dedekind_different_theorem.md), the prime of $`v'`$ does not divide the relative different of $`E'/E`$. Applying [the extension of Weil data to a stably unramified CM field](grh_nonempty_weil_data_of_unramified.md) with this condition at every conjugation-fixed finite place gives the required Weil data on $`E'`$. Together with $`\nu`$ and $`u`$, these data satisfy the conclusion.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Main/AttachedDeterminant.lean#L90-L115)

```lean
/-- Grunwald: for E with Weil data, w split and χ ≠ 1 a tame character of E_w^× killed by the
prime p, some ν trivial at w gives a degree-p step E' with Weil data and one place above w,
split, where ννᶜ corresponds to χ at w.

Known result: Grunwald–Wang theorem in prime exponent. -/
lemma exists_step_of_local_char {E} [Field E] [EmbeddedNumberField E] [CMType E] {w :
  FinPlace E} {A : ClosurePlace} [WeilData E] {p} (hw : w.IsSplit) (hA : IsPlaceOver A w) (hp :
  p.Prime) (χ : _ →* _) {x₀} (h₁ : χ x₀ ≠ 1) (hχ : ∀ x, χ x ^ p = 1) (ht : ∀ x, Valued.v x.1 = 1 →
  χ (x ^ (w.q - 1)) = 1) : ∃ ν : QZChar Gal(Ω/E), let E' := QZChar.stepField ν; ∃ (u : FinPlace E')
    (_ : WeilData E'), IsStep E' (QZChar.ideleChar ν) ∧ Module.finrank E E' = p ∧ u.IsSplit ∧ (∀ u',
    u'.below E = w ↔ u' = u) ∧ IsPlaceOver A u ∧ (∀ x, QZChar.abelianLift ν (artinAt _ w x) = 1) ∧
    ∀ x, QZChar.abelianLift (QZChar.symmetrise ν) (artinAt _ w x) = χ x := by
  obtain ⟨_, ν, hν, h⟩ := Fact.mk hp, grunwald hp (((@finite_natCast_mem _ _ _ _ ⟨hp.ne_zero⟩
    ).insert w).insert (star w)) (.mk' (χ ∘ ideleAt w ∘ star) (by simp)) (isOpen_of_forall_pow_mem
    hp.ne_zero (T := χ.ker) (by simpa)).preimage_of_continuous (by tauto)
  replace ht h x e := (pow_eq_one_iff_of_coprime (.of_dvd_left
    ((w.natCast_mem_iff_dvd h).1 w.1.absNorm_mem) (by simp))).1 ⟨hχ _, map_pow χ .. ▸ ht x e⟩
  have h₆ := by simpa [star_locIdele, hw.symm] using h w
  have h₅ x := by simpa [*, star_locIdele (v := w) x ▸ h ..] using
    QZChar.abelianLift_symmetrise ν (locIdele w x)
  replace h {A u} (hA : IsPlaceOver A u) (a : star u = u ∨ ↑p ∈ u.1) :=
    (hA.artinAt_units_trivial_iff_unramified (QZChar.symmetrise ν)).1 fun x b ↦ by_cases (by aesop)
    fun _ : w ≠ u ↦ by by_cases w = star u <;> subst_eqs <;> cases a <;> simp_all [star_locIdele,
    mt isSplit_of_q_prime, ← artinMap_locIdele, QZChar.abelianLift_symmetrise]
  obtain ⟨⟨_, hg₀, e₀⟩, u, _, ⟨⟩⟩ := (hA.range_abelianLift_artinAt _).le ⟨_, h₅ x₀⟩,
    hA.exists_above (L := QZChar.stepField ν)
  obtain ⟨_, ⟨⟩⟩ := isStep_stepField ν hp hν (e₀ ▸ h₁) (h · ∘ .inr)
  simp [← hA.ncard_above_mul_relIndex (QZChar.ker (QZChar.symmetrise ν)), Nat.prime_mul_iff,
    Set.ext_iff, LE.le] at hp hg₀
  use ν, u, (nonempty_weilData_of_unramified fun v e ↦
    QZChar.not_dvd_differentIdeal_stepField _ (h · ?_)).some <;> grind [below_star]
```
