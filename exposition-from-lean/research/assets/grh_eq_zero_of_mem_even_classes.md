---
type: lemma
title: "Additive maps to the residue ring separate points for even Selmer cocycles"
status: draft
source:
  kind: note
depends_on: [grh_mem_selmer_module_iff]
uses_definitions: [grh_the_prime, grh_unram_cm_field, grh_even_classes, grh_z1, grh_cyc_inv]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "eq_zero_of_mem_evenClasses"
  module: "New.Selmer.ReciprocityLaw"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/ReciprocityLaw.lean"
  lines: "12-17"
  statement_hash: "871cd638434d"
  proof_hash: "11299f96b191"
---

## Statement

Let $`\ell`$ be a prime and let $`E`$ be a CM number field with a chosen embedding into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$. Assume that $`E`$ contains a primitive $`5040`$th root of unity. Let $`O`$ be the ring of integers of a finite Galois extension of $`\mathbb Q_\ell`$ inside the fixed algebraic closure of $`\mathbb Q_\ell`$, and let $`S`$ be any set of finite places of $`E`$. Let $`r,e\in\mathbb N`$, put $`n=\ell^r`$ and $`R=\mathbb Z/n\mathbb Z`$, and write $`G=\mathrm{Gal}(\Omega/E)`$ and $`A=\{*\}\to O/nO`$. The group $`A`$ has pointwise addition and is identified with $`O/nO`$ by evaluation at $`*`$. Let $`\chi_\ell\colon G\to\mathbb Z_\ell^\times`$ be the $`\ell`$-adic cyclotomic character and $`\chi_n\colon G\to R^\times`$ the cyclotomic character modulo $`n`$.

Take $`b\in A`$ and $`c\colon G\to A`$ with $`c\in\mathrm{Sel}^+_S((O/\ell^r)(-e))`$, the module of [even Selmer cocycles with Tate-twisted coefficients](../definitions/grh_even_classes.md). This means that $`c`$ is locally constant and satisfies

```math
c(gh)=c(g)+\chi_\ell(g)^{-e}c(h)\qquad(g,h\in G),
```

where the scalar acts through $`\mathbb Z_\ell\to O\to O/nO`$. Moreover, $`c`$ vanishes on the inertia groups at all places of $`\Omega`$ above finite places of $`E`$ outside the places dividing $`\ell`$ and the sets $`S`$ and $`\overline S`$, where $`\overline S`$ is the set of complex conjugates of places in $`S`$. It satisfies $`c(jgj)=c(g)`$ for every $`g\in G`$, where $`j`$ is the fixed complex conjugation of $`\Omega`$. Finally, for every valuation subring $`V`$ of $`\Omega`$ whose multiplicative valuation satisfies $`v_V(\ell)<1`$, the function $`c`$ vanishes on the intersection of the decomposition group of $`V`$ in $`G`$ with $`\ker\chi_\ell`$.

Suppose that for every additive homomorphism $`u\colon A\to R`$, if $`u\circ c`$ is continuous into the discrete ring $`R`$ and satisfies

```math
(u\circ c)(gh)=(u\circ c)(g)+\chi_n(g)^{-e}(u\circ c)(h)\qquad(g,h\in G),
```

then $`u(b)=0`$. Then $`b=0`$.

## Proof

Multiplication by $`n`$ kills $`O/nO`$ and therefore kills $`A`$ pointwise, as in the annihilation of a principal ideal quotient by a natural power. Fix any additive homomorphism $`u\colon A\to R`$. By the definition of $`\mathrm{Sel}^+_S`$ and [the description of membership in the Selmer module](grh_mem_selmer_module_iff.md), the function $`c`$ is locally constant. Hence $`u\circ c`$ is locally constant and thus continuous into discrete $`R`$.

For every $`y\in A`$ we have $`n\,u(y)=0`$ because $`R=\mathbb Z/n\mathbb Z`$. Fix $`g\in G`$ and $`x\in A`$, and choose $`a\in\mathbb N`$ representing $`\chi_n(g^{-1})\in R`$. Since $`\chi_n`$ is the reduction of $`\chi_\ell`$ modulo $`n=\ell^r`$, the difference $`\chi_\ell(g^{-1})-a`$ lies in the kernel $`n\mathbb Z_\ell`$ of $`\mathbb Z_\ell\to\mathbb Z/n\mathbb Z`$, so $`\chi_\ell(g^{-1})=nz+a`$ for some $`z\in\mathbb Z_\ell`$. Using the additivity of $`u`$ and the vanishing $`n\,u(zx)=0`$, we obtain

```math
u\bigl(\chi_\ell(g)^{-1}x\bigr)=u\bigl(\chi_\ell(g^{-1})x\bigr)=u\bigl(n(zx)+ax\bigr)=n\,u(zx)+a\,u(x)=\chi_n(g)^{-1}u(x),
```

since both cyclotomic characters are group homomorphisms and multiplication by $`a`$ on $`R`$ agrees with multiplication by its residue class $`\chi_n(g^{-1})=\chi_n(g)^{-1}`$. Iterating the equality $`e`$ times, with the identity action at $`e=0`$, gives $`u(\chi_\ell(g)^{-e}x)=\chi_n(g)^{-e}u(x)`$. The Selmer cocycle identity for $`c`$ uses the scalar $`\chi_\ell(g)^{-e}`$, by the definitions of the Tate twist $`(O/\ell^r)(-e)`$ and of the inverse cyclotomic character. Applying the additivity of $`u`$ and the scalar identity yields

```math
u(c(gh))=u(c(g))+\chi_n(g)^{-e}u(c(h)).
```

By the definitions of the module of [continuous](../definitions/grh_z1.md) $`1`$-cocycles and of the scalar representation $`R(\chi_n^{-e})`$, this identity and continuity are exactly the conditions needed to apply the hypothesis to $`u`$. Thus $`u(b)=0`$ for every additive $`u\colon A\to R`$.

Since $`n=\ell^r>0`$ and $`nA=0`$, the bijection on additive homomorphisms by postcomposition into $`\mathbb Q/\mathbb Z`$ gives a factorization of every additive homomorphism $`v\colon A\to\mathbb Q/\mathbb Z`$ as $`v=\iota_n\circ u`$, where $`u\colon A\to R`$ is additive and $`\iota_n([k])=[k/n]`$ is the embedding $`\mathbb Z/n\hookrightarrow\mathbb Q/\mathbb Z`$. It follows that $`v(b)=\iota_n(u(b))=0`$ for every such $`v`$. Since homomorphisms to $`\mathbb Q/\mathbb Z`$ separate points, $`b=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/ReciprocityLaw.lean#L12-L17)

```lean
/-- Let c lie in `evenClasses` for the twist −e modulo ℓ^r. If b is killed by every additive
map u to ℤ/ℓ^r for which u∘c is a continuous cocycle for cyc^{−e}, then b = 0. -/
lemma eq_zero_of_mem_evenClasses {ℓ} [ThePrime ℓ] {E} [Field E] [UnramCMField E] {O S r e b c} (k :
  c ∈ evenClasses (E := E) O S r e) (h : ∀ u : _ →+ ZMod (ℓ ^ r),
  (u <| c ·) ∈ Z1 (charRep _ (cycCharMod Ω (ℓ ^ r) ^ e)⁻¹) → u b = 0) : b = 0 :=
  QZ.eq_zero_of_forall_hom_eq_zero ((QZ.bijective_ofZMod_comp (funext <| nsmul_quot_eq_zero ∘' ·)
  ).2.forall.2 fun u ↦ by simp [h u ⟨(k.1.2.comp _).continuous, by simp [tateTwist, cycInv, charRep,
  CharP.cast_eq_zero, ↓← map_pow, ← map_inv, mem_selmerModule_iff.1 k.1, map_cycChar_smul u r]⟩])
```
