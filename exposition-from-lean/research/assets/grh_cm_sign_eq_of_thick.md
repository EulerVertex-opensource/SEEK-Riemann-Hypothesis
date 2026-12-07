---
type: lemma
title: "Equality of CM signs at two thick places above a conductor prime"
status: draft
source:
  kind: note
depends_on: [grh_cm_sign_spec, grh_is_primitive_root_zeta, grh_place_class_of_thick, grh_pow_d_ne_neg_one, grh_c0_in_e_mul_one_sub, grh_dvd_norm_c0, grh_place_class_ratio]
uses_definitions: [grh_cyclo_conductor, grh_cm_sign, grh_complex_emb_of, grh_data_n1, grh_sqrt_neg_d_in_e, grh_parameters_2, grh_data_2, grh_parameters_place_class]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "cmSign_eq_of_thick"
  module: "New.Selmer.ThickSpacing"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/ThickSpacing.lean"
  lines: "64-75"
  statement_hash: "f84c033352b2"
  proof_hash: "3d1c0a826fd5"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) with $`N_0,d\in\mathbb N`$, where $`18480\mid N_0`$, $`d`$ is prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$ with exponent $`s`$ and finite set $`\mathrm{Thick}`$ of thick infinite places. Put $`K=\mathbb Q(i\sqrt d)`$, $`N_1=N_0\,3^{\ell_3(s)+5}2^s`$, and $`E=K(\zeta)`$, with $`\zeta`$ the chosen primitive $`N_1`$-th root of unity. Here $`\ell_3(s)=\lfloor\log_3 s\rfloor`$ for $`s\ge 1`$ and $`\ell_3(0)=0`$.

Let $`\ell\in\mathbb N`$ be prime, let $`e:E\hookrightarrow\overline{\mathbb Q}_\ell`$ be a field embedding, and let $`g,g'\in G_\ell=\mathrm{Gal}(\overline{\mathbb Q}_\ell/\mathbb Q_\ell)`$. Fix a ring isomorphism $`\iota_\ell:\mathbb C\to\overline{\mathbb Q}_\ell`$. For $`h\in G_\ell`$ write $`\sigma_h=\iota_\ell^{-1}\circ h^{-1}\circ e`$ for the [associated complex embedding](../definitions/grh_complex_emb_of.md), and write $`v_h`$ for the infinite place of $`E`$ induced by $`\sigma_h`$. For a complex embedding $`\sigma`$, let the [sign](../definitions/grh_cm_sign.md) $`\mathrm{sgn}_\Phi(\sigma)\in\mathbb Z^\times`$ be $`1`$ if $`\sigma`$ is the representative chosen at its place by the CM type of embeddings extending the given inclusion $`K\subset\mathbb C`$, and $`-1`$ otherwise. If $`v_g,v_{g'}\in\mathrm{Thick}`$ and $`\ell\mid N_1d`$, the [cyclotomic conductor](../definitions/grh_cyclo_conductor.md), then

```math
\mathrm{sgn}_\Phi(\sigma_g)=\mathrm{sgn}_\Phi(\sigma_{g'}).
```

## Proof

Write $`\varepsilon_h=\mathrm{sgn}_\Phi(\sigma_h)`$. Suppose the two signs differ. Since they are integer units, $`\varepsilon_g+\varepsilon_{g'}=0`$ and $`\varepsilon_g\varepsilon_{g'}=-1`$.

First suppose $`\ell\mid N_1`$. Let $`c_0`$ be the image in $`E`$ of $`(1+i\sqrt d)/2\in K`$, and put $`x=e(c_0)`$. The first identity in [the CM sign determining the images of the quadratic generator and the chosen root of unity](grh_cm_sign_spec.md), applied to the element $`2c_0-1`$ of $`E`$, gives $`\sigma_h(2c_0-1)=\varepsilon_h i\sqrt d`$ for $`h=g,g'`$. Adding these two identities yields $`\sigma_g(c_0)+\sigma_{g'}(c_0)=1`$. Applying $`\iota_\ell`$ and then $`g`$ yields

```math
x+(gg'^{-1})(x)=1.
```

The $`G_\ell`$ action is isometric and fixes zero, so $`\lVert 1-x\rVert_\ell=\lVert x\rVert_\ell`$. By [the product of the quadratic integer and its complement in the cyclotomic extension](grh_c0_in_e_mul_one_sub.md), $`x(1-x)`$ is the image of the natural number $`q=\lfloor(d+1)/4\rfloor`$. Since [every prime divisor](grh_dvd_norm_c0.md) of $`N_1(s)`$ divides $`(d+1)/4`$, $`\ell\mid q`$. The extended $`\ell`$-adic norm of this integer is strictly less than $`1`$, so multiplicativity gives $`\lVert x\rVert_\ell^2<1`$. The ultrametric inequality then gives

```math
1=\lVert x+(1-x)\rVert_\ell\le\max\{\lVert x\rVert_\ell,\lVert 1-x\rVert_\ell\}=\lVert x\rVert_\ell<1,
```

which is a contradiction.

Now suppose $`\ell\nmid N_1`$. Primality and $`\ell\mid N_1d`$ give $`\ell\mid d`$, hence $`\ell=d`$ because $`d`$ is prime. Put $`z=e(\zeta)`$. Since [the chosen cyclotomic element is a primitive root of unity](grh_is_primitive_root_zeta.md), $`z^{N_1}=1`$. Applying the description of Galois conjugates of prime-to-$`\ell`$ roots of unity as iterated Frobenius powers to $`g'g^{-1}`$ gives $`n\in\mathbb N`$ such that $`(g'g^{-1})(z)=z^{\ell^n}`$.

In the group of infinite places of $`E`$ identified with $`\mathrm{Gal}(E/K)`$, set $`y=v_g/v_{g'}`$, so $`v_{g'}y=v_g`$. Take the [reduction modulo](../definitions/grh_parameters_place_class.md) $`N_0`$ of the cyclotomic class, $`\mathrm{cyc}_{N_0}`$. It is defined since $`N_0\mid N_1`$. The thick-place condition in the definition of admissible data applies with modulus $`N_0`$ since $`N_0\mid N_0\,3^{\ell_3(s)+5}`$. The map therefore sends both $`v_g`$ and $`v_{g'}`$ to $`-1`$, and its homomorphism property gives class $`1`$ for $`y`$. On the other hand, [the residue class of a ratio of infinite places](grh_place_class_ratio.md) with $`a=0`$ and $`m=N_0`$ applies by the Frobenius power identity just obtained, the equality $`v_{g'}y=v_g`$, and $`\gcd(\ell^0,N_0)=1`$. After passing from units to residues, it gives

```math
1=\varepsilon_g\varepsilon_{g'}\,\ell^n=-d^n\qquad\text{in }\mathbb Z/N_0\mathbb Z.
```

To rule out $`d^n\equiv-1\pmod{N_0}`$, first note that $`d`$ is odd, since the parameters satisfy $`d\equiv7\pmod8`$. Thus $`d^2-1=2(d+1)(d-1)/2`$ is divisible by $`N_0`$, since $`(d-1)/2`$ is an integer and $`N_0\mid2(d+1)`$. For even $`n`$, including $`n=0`$, the residue of $`d^n`$ is $`1`$. This differs from $`-1`$ because $`18480\mid N_0`$ implies $`N_0\nmid2`$. For odd $`n`$, the residue of $`d^n`$ is $`d`$, which differs from $`-1`$ by $`N_0\nmid d+1`$. This is the required contradiction in the second case. The signs are therefore equal.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/ThickSpacing.lean#L64-L75)

```lean
/-- Let the prime ℓ divide N₁d and e embed E in Q̄_ℓ. If the complex embeddings `complexEmbOf e g`
and `complexEmbOf e g'` (g, g' in G_ℓ) both define thick places, then both or neither belong to the
CM type. -/
lemma cmSign_eq_of_thick (c : ℓ ∣ D.cycloConductor) : cmSign (complexEmbOf e g) =
  cmSign (complexEmbOf e g') := units_ne_iff_eq_neg.not_right.2 fun _ ↦ if b : ℓ ∣ D.N₁ then by
    let x := e (P.c₀InE D.s)
    rcases congr(g (ιℓ ($((cmSign_spec (complexEmbOf e g)).1) + $((cmSign_spec
      (complexEmbOf e g')).1)))), P.dvd_norm_c₀ out b, congr(‖e $(P.c₀InE_mul_one_sub D.s)‖),
      IsUltrametricDist.norm_add_le_max x (1 - x), dist_smul (g * g'⁻¹) x 0
    simp_all [sqrtNegDInE, map_ofNat, complexEmbOf, ← Padic.norm_natCast_lt_one_iff,
      ← PadicAlgCl.norm_extends]
    grind [sq_nonneg (‖x‖ - 1), sq] else (exists_apply_eq_pow b (by simp [← map_pow,
  isPrimitiveRoot_zeta.1]) _).elim fun n ↦ mt (placeClass_ratio e g g' 0 n · _ ⟨_, rfl⟩ (by simp))
  (by simp_all [D.placeClass_of_thick, hp.1.dvd_mul, Nat.prime_dvd_prime_iff_eq, out]; grind
  [pow_d_ne_neg_one])
```
