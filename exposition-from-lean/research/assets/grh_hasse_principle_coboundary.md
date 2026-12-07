---
type: lemma
title: "A Hasse principle for coboundaries in the definite unitary group"
status: draft
source:
  kind: note
depends_on: [grh_is_tame_at_level_gal, grh_space_landherr, grh_hilbert90_gl]
uses_definitions: [grh_cm_type_2, grh_stably_unram, lib_unitary_group_hermitian_adelic, grh_twisted_norm, grh_std_space_2, grh_is_tame_at_level, grh_mk_adelic_gl, grh_space_2, grh_af]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "U.hasse_principle_coboundary"
  module: "Lib.GaloisRep.BaseChange.UnitaryRoots"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/UnitaryRoots.lean"
  lines: "96-118"
  statement_hash: "d8bf842caa6d"
  proof_hash: "cc9d952d7317"
---

## Statement

Let $`E'`$ be a CM number field and let $`n`$ be a finite index set. Let $`E`$ be a CM number field equipped with a CM type, given by a choice of complex embedding $`\Phi_w`$ inducing each infinite place $`w`$ of $`E`$. Let $`E'/E`$ be Galois and fix a nonidentity element $`\sigma\in\mathrm{Gal}(E'/E)`$. Assume that $`p=[E':E]`$ is prime and that $`E`$ is [stably unramified](../definitions/grh_stably_unram.md), that is, $`E`$ contains a primitive $`5040`$th root of unity.

For a ring $`R`$ with involution, write $`U_n(R)=\{g\in\mathrm{GL}_n(R):g^*g=I_n\}`$, where $`g^*`$ is the conjugate transpose. Use CM conjugation on $`E'`$ and its induced involution on the finite adele ring $`\mathbb A_{E',f}`$. Write $`a`$ for the diagonal embedding $`E'\to\mathbb A_{E',f}`$ and $`\sigma_{\mathbb A_f}`$ for the induced action on the finite adeles. These maps, as well as $`\sigma`$, act on matrices entrywise.

Let $`s\in U_n(E')`$ and $`u\in U_n(\mathbb A_{E',f})`$. Suppose that
```math
a(s)=u\,\sigma_{\mathbb A_f}(u)^{-1}
\qquad\text{and}\qquad
s\,\sigma(s)\cdots\sigma^{p-1}(s)=I_n,
```
where the twisted norm product is taken in increasing order of the exponents. Then there exists $`g\in U_n(E')`$ such that
```math
\sigma(g)=s^{-1}g.
```

## Proof

Write $`j:E\hookrightarrow E'`$ for the field inclusion, $`\iota_{E'/E}:\mathbb A_{E,f}\to\mathbb A_{E',f}`$ for the induced finite adelic inclusion, and $`a_E:E\to\mathbb A_{E,f}`$ for the diagonal embedding. Use the same notation for their entrywise actions. The induced maps on finite adeles are compatible with the diagonal embeddings, so $`\iota_{E'/E}\circ a_E=a\circ j`$ and $`\sigma_{\mathbb A_f}\circ a=a\circ\sigma`$. The maps $`j`$, $`\iota_{E'/E}`$, $`a`$ and $`\sigma`$ commute with the respective involutions, since ring homomorphisms of CM fields commute with conjugation, induced maps on finite adeles commute with conjugation, and conjugation on $`\mathbb A_{E',f}`$ commutes with the diagonal embedding; so they preserve conjugate transposes.

The Galois group has order $`p`$, and the order of its nonidentity element $`\sigma`$ divides $`p`$ and is greater than one. Thus $`\sigma`$ has order $`p`$. The inclusion $`U_n(E')\hookrightarrow\mathrm{GL}_n(E')`$ commutes with the entrywise action of $`\sigma`$, so, since homomorphisms intertwining the twists preserve twisted norms, the same norm identity holds for $`s`$ in the general linear group. By [the tameness of Galois automorphisms at level one](grh_is_tame_at_level_gal.md), the entrywise action comes from the ring automorphism $`\sigma`$, which is [tame](../definitions/grh_is_tame_at_level.md) of order $`p`$ at level $`1`$. The field $`E'`$ is Artinian, and the required matrix condition at level $`1`$ holds with $`Y=s-I_n`$, since $`s=I_n+1\cdot Y`$. Applying [Hilbert's Theorem 90 for the general linear group at a tame level](grh_hilbert90_gl.md) yields $`k\in\mathrm{GL}_n(E')`$ satisfying
```math
s\,\sigma(k)=k.
```

Put $`k_f=a(k)`$. The adelic hypothesis gives $`u^{-1}a(s)=\sigma_{\mathbb A_f}(u)^{-1}`$, so
```math
\sigma_{\mathbb A_f}(u^{-1}k_f)
=\sigma_{\mathbb A_f}(u)^{-1}\sigma_{\mathbb A_f}(k_f)
=u^{-1}a(s)\,a(\sigma(k))
=u^{-1}k_f.
```
By descent of finite adeles fixed by a nonidentity automorphism in prime degree, every scalar fixed by $`\sigma_{\mathbb A_f}`$ lies in the image of $`\iota_{E'/E}`$. Since $`\iota_{E'/E}`$ is injective, lifting fixed invertible matrices along an injective homomorphism gives $`y\in\mathrm{GL}_n(\mathbb A_{E,f})`$ with $`\iota_{E'/E}(y)=u^{-1}k_f`$.

The matrix $`k^*k`$ is invertible and fixed by $`\sigma`$. Indeed, $`\sigma(k)=s^{-1}k`$ and $`s^{-1}`$ is unitary, so
```math
\sigma(k^*k)=(s^{-1}k)^*(s^{-1}k)=k^*k.
```
By descent of fixed elements in a prime-degree Galois extension, every scalar fixed by $`\sigma`$ lies in the image of $`j`$. Lifting fixed invertible matrices along the injective map $`j`$ gives $`J\in\mathrm{GL}_n(E)`$ with $`j(J)=k^*k`$. The injectivity of $`j`$ and its compatibility with conjugation give $`J^*=J`$.

Let $`J_f=a_E(J)`$. The compatibility of the diagonal and adelic maps and the unitarity of $`u^{-1}`$ give
```math
\iota_{E'/E}(J_f)=a(k^*k)=k_f^*k_f=(u^{-1}k_f)^*(u^{-1}k_f)=\iota_{E'/E}(y^*y).
```
By injectivity, $`J_f=y^*y`$. Thus $`(y^{-1})^*J_fy^{-1}=I_n`$. At each infinite place $`w`$ of $`E`$, extend $`\Phi_w`$ to a complex embedding $`\widetilde\Phi_w:E'\to\mathbb C`$. Set $`k_w=\widetilde\Phi_w(k)`$. Since complex embeddings of CM fields intertwine CM conjugation with complex conjugation, applying $`\widetilde\Phi_w`$ to $`j(J)=k^*k`$ gives $`\Phi_w(J)=k_w^*k_w`$. Consequently $`(k_w^{-1})^*\Phi_w(J)k_w^{-1}=I_n`$.

Assemble the matrices $`k_w^{-1}`$ and $`y^{-1}`$ into the [adelic matrix](../definitions/grh_mk_adelic_gl.md) $`x=((k_w^{-1})_w,y^{-1})\in\mathrm{GL}_n(\mathbb A_E)`$. By assembling archimedean and finite adelic Gram identities, the component identities give the Gram condition for $`J`$ and $`x`$, with the sign function constantly $`+1`$. Thus $`(J,x)`$ defines a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of the same sign as the [standard space](../definitions/grh_std_space_2.md) $`I_n`$, whose Gram matrix is $`I_n`$. Applying [Landherr's theorem](grh_space_landherr.md) over $`E`$, which is stably unramified, gives $`\ell\in\mathrm{GL}_n(E)`$ such that $`\ell^*J\ell=I_n`$.

Set $`g=k\,j(\ell)`$. Its Gram matrix is
```math
g^*g=j(\ell)^*k^*k\,j(\ell)=j(\ell^*J\ell)=I_n,
```
so $`g\in U_n(E')`$. Because $`\sigma`$ fixes $`j(E)`$ entrywise, we have $`\sigma(g)=\sigma(k)j(\ell)=s^{-1}g`$, as required.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/UnitaryRoots.lean#L96-L118)

```lean
/-- Hasse principle for cocycles: for E stably unramified, E'/E Galois of prime degree, σ ≠ 1, a
rational point s of the standard definite U(n) over E' with twisted norm 1 that equals
uσ(u)⁻¹ over the finite adeles equals gσ(g)⁻¹ with g rational. -/
lemma U.hasse_principle_coboundary [IsCMField E']
    {E : Type} [Field E] [CMType E] [Algebra E E'] [IsGalois E E']
    {σ : Gal(E'/E)} (hσ : σ ≠ 1) [Fact (finrank E E').Prime] [StablyUnram E] {s} (u : Gf _ n) (hs :
  (map (algebraMap E' _)) s = u * (galoisGf σ u)⁻¹) (hN : twistedNorm (mapEnd (map_star_CM σ))
  (finrank E E') s = 1) : ∃ g, mapEnd (map_star_CM σ) g = s⁻¹ * g := by
  let a := algebraMap E' (𝔸f E')
  choose g _ hg _ using (isTameAtLevel_gal σ).hilbert90_gl (by tauto) s.1 (Y :=
    s - 1) (by simp) (by erw [← map_twistedNorm (U 1).subtype,
    orderOf_eq_prime (card_aut_eq_finrank E E' ▸ pow_card_eq_one')] <;> aesop)
  obtain ⟨⟨y, hy⟩, J, hJ⟩ := exists_gl_map_eq_of_fixed (adeleMap_injective _)
    (adeleMap_galois_descent hσ) (g := u.1⁻¹ * g.map a) (by ext1; simpa [a, (congr($hs.1.1) :
    s.1.1.map _ = _), comp_def, mul_assoc] using! congr(u⁻¹ * ($hg).map a)),
    exists_gl_map_eq_of_fixed (RingHom.injective _) (galois_descent_prime hσ) (g :=
    star g * 1 * g) (by ext1; simpa [star, conjTranspose_map _ (map_star_CM _),
    ← inv_val_eq_conjTranspose, mul_assoc, -RingHom.coe_coe] using congr($hgᴴ * $hg))
  choose l hl using Space.landherr ⟨J, _, gram_mkAdelicGL (fun w ↦ gram_inv_of_gram_eq (x :=
    g.map _) (by simpa [entrywise] using congr($hJ.symm.1.map (ComplexEmbedding.lift _ (Φ w)))))
    (gram_inv_of_gram_eq (Matrix.map_injective (adeleMap_injective (algebraMap _ E'))
    (by simpa [← hy, ↓map_conjTranspose_mul_mul, adeleMap_star] using (gram_mul_of_gram_eq u⁻¹.2
    (y := g.map a) (by simpa [entrywise, a] using congr($hJ.symm.1.map a))))))⟩ (stdSpace E n)
  use ⟨g * l.map (algebraMap ..),
    gram_mul_of_gram_eq congr($hJ.symm) (by simp [← map_conjTranspose_mul_mul, map_star_CM,
    hl])⟩, eq_inv_mul_of_mul_eq (by ext; simp_all [map, ← mul_assoc, comp_def])
```
