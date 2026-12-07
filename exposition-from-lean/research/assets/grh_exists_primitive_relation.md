---
type: lemma
title: "Existence of a primitive relation with prescribed zero coordinates"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_primitive_relation"
  module: "Lib.ClassField.GaloisCohomology.DiscreteUnits"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GaloisCohomology/DiscreteUnits.lean"
  lines: "23-40"
  statement_hash: "4f05889b41ce"
  proof_hash: "9ceaf3b89690"
---

## Statement

Let $`\ell,r,k\in\mathbb N`$, with $`\ell`$ prime. Let $`Y`$ be an abelian group and $`I`$ a finite index set. Put $`A=\mathbb Z/\ell^r\mathbb Z`$. Let $`p:Y\to A^I`$ be an additive homomorphism and let $`t:\{0,\ldots,k-1\}\to I`$ be any map, where the domain is empty if $`k=0`$. Suppose $`r>0`$ and

```math
|Y[\ell]|\,\ell^{k+1}\le \ell^{|I|},
```

where $`Y[\ell]=\{y\in Y:\ell y=0\}`$ and its natural-number cardinality is taken to be $`0`$ if it is infinite. If $`Y`$ is finite, there exists a vector $`n\in A^I`$ such that $`\sum_{i\in I}p(x)_i n_i=0`$ for every $`x\in Y`$, $`n_{t(j)}=0`$ for every $`j\in\{0,\ldots,k-1\}`$, and $`n_i`$ is a unit of $`A`$ for at least one $`i\in I`$.

## Proof

Assume $`Y`$ is finite and write $`V=A^I`$ and $`J=\{0,\ldots,k-1\}`$. Define the additive homomorphism

```math
F:V\longrightarrow \mathrm{Hom}(Y,A)\times A^J,\qquad
F(n)=\left(x\longmapsto\sum_{i\in I}p(x)_i n_i,\ (n_{t(j)})_{j\in J}\right),
```

where $`\mathrm{Hom}`$ denotes additive homomorphisms. The first component is additive in $`x`$ because $`p`$ is additive and multiplication distributes over addition. Both components are additive in $`n`$. Thus $`\ker F`$ consists precisely of the vectors satisfying the two vanishing conditions.

Suppose no vector in $`\ker F`$ has a unit coordinate. Since $`\ell`$ is prime and $`r>0`$, a residue class modulo $`\ell^r`$ is a unit exactly when an integer representative is coprime to $`\ell^r`$, equivalently when it is not divisible by $`\ell`$. The nonunits therefore form $`\ell A`$, so $`\ker F\subseteq\ell V`$. Put $`B=\mathrm{im}F`$. The map $`F(n)\mapsto n+\ell V`$ is well defined because two preimages of the same element of $`B`$ differ by an element of $`\ker F`$. It is an additive surjection $`B\to V/\ell V`$ and kills $`\ell B`$. It therefore induces a surjection $`B/\ell B\to V/\ell V`$.

Coordinate reduction modulo $`\ell`$ identifies $`V/\ell V`$ with $`(\mathbb Z/\ell\mathbb Z)^I`$. Also, multiplication by $`\ell`$ on the finite group $`B`$ has image $`\ell B`$ and kernel $`B[\ell]=\{b\in B:\ell b=0\}`$. Counting its fibers gives $`|B/\ell B|=|B[\ell]|`$. Consequently,

```math
\ell^{|I|}=|V/\ell V|\le |B/\ell B|=|B[\ell]|.
```

If $`(f,a)\in B[\ell]`$, then $`f(\ell y)=\ell f(y)=0`$ for every $`y\in Y`$, and $`a_j\in A[\ell]`$ for every $`j\in J`$. Thus $`f`$ descends uniquely to a homomorphism $`\bar f:Y/\ell Y\to A`$. Composing $`\bar f`$ with the injective map $`\iota_{\ell^r}:A\to\mathbb Q/\mathbb Z`$, $`[m]\mapsto[m/\ell^r]`$, gives an injection

```math
B[\ell]\longrightarrow \mathrm{Hom}(Y/\ell Y,\mathbb Q/\mathbb Z)\times A[\ell]^J,
\qquad (f,a)\longmapsto(\iota_{\ell^r}\circ\bar f,a).
```

Here $`\iota_{\ell^r}`$ is the canonical embedding of $`\mathbb Z/\ell^r\mathbb Z`$ into $`\mathbb Q/\mathbb Z`$, which is injective. Equality of two images gives equality of the coordinate tuples and, by injectivity of $`\iota_{\ell^r}`$, equality of the descended homomorphisms. Composing with the quotient map $`Y\to Y/\ell Y`$ then recovers the original homomorphisms.

By counting homomorphisms to $`\mathbb Q/\mathbb Z`$, the first factor has cardinality $`|Y/\ell Y|`$. Multiplication by $`\ell`$ on $`Y`$ has kernel $`Y[\ell]`$ and image $`\ell Y`$, so the same fiber count gives $`|Y/\ell Y|=|Y[\ell]|`$. The elements of $`A[\ell]`$ are exactly the classes of the multiples of $`\ell^{r-1}`$, so $`|A[\ell]|=\ell`$. It follows that

```math
\ell^{|I|}\le |B[\ell]|\le |Y[\ell]|\,\ell^k.
```

The zero element belongs to $`Y[\ell]`$ and $`\ell>1`$, so the assumed bound now gives the contradiction

```math
|Y[\ell]|\,\ell^k<|Y[\ell]|\,\ell^{k+1}\le\ell^{|I|}\le |Y[\ell]|\,\ell^k.
```

Hence some vector in $`\ker F`$ has a unit coordinate, and its membership in $`\ker F`$ gives both vanishing conditions.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GaloisCohomology/DiscreteUnits.lean#L23-L40)

```lean
/-- Let ℓ be prime, r > 0, Y a finite abelian group, p: Y → (ℤ/ℓ^r)^ι additive, t: Fin k → ι,
and #Y[ℓ]·ℓ^{k+1} ≤ ℓ^{|ι|}. Then some vector n with a unit entry vanishes at all t(j) and
is orthogonal to p(Y). -/
lemma exists_primitive_relation {Y ι} [Fact ℓ.Prime] [AddCommGroup Y] [Fintype ι] (p : Y →+ ι →
  ZMod (ℓ ^ r)) (t :
  Fin k → ι) (hr : 0 < r) (h : .card (Submodule.torsionBy ℕ Y ℓ) * ℓ ^ (k + 1) ≤ ℓ ^ Fintype.card
  ι) : Finite Y → ∃ n, (∀ x, p x ⬝ᵥ n = 0) ∧ (∀ j, n (t j) = 0) ∧ ∃ i, IsUnit (n i) := by
  by_contra! ⟨_, H⟩
  have := (index_map_eq (.pi ⊤ fun _ ↦ range (ℓ • .id _)) (mk' (fun n ↦ (mk' (p · ⬝ᵥ n) (by simp), n
    ∘ t)) (by aesop)).rangeRestrict_surjective fun n e i _ ↦ ((@isUnit_natCast_iff_not_dvd_pow ℓ _
    (n i).val Fact.out hr).not_left.1 (by simp [H n (congr($e.1.1 ·))
    (congr($e.1.2 ·))])).natCast.imp (by aesop)).ge.trans ((index_antitone (by
    rintro _ ⟨⟨_, n, ⟨⟩⟩, ⟨⟩⟩; use ℓ • n, by tauto, map_nsmul ..)).trans (index_range (f := ℓ • .id
    _).trans_le (Nat.card_le_card_of_injective (fun x ↦
    ((ofZMod _).comp (QuotientAddGroup.lift (range (ℓ • .id _))
    x.1.1.1 (by simpa [LE.le] using (congr($(x.2).1.1 ·)))), fun j ↦ (⟨_, congr($(x.2).1.2 j)⟩ : ker
    (ℓ • .id _)))) fun x y e ↦ by ext z; exacts [ofZMod_injective congr($e.1 z), congr($e.2 z)])))
  erw [index_pi, index_range, Nat.card_prod, Nat.card_fun,
    IsAddCyclic.card_nsmulAddMonoidHom_ker] at *
  exact (h.trans (by simpa [Nat.gcd_eq_right, hr.ne', ← index_eq_card, index_range])).not_gt
    (mul_lt_mul_of_pos_left (Nat.pow_lt_pow_succ Fact.out) Nat.card_pos)
```
