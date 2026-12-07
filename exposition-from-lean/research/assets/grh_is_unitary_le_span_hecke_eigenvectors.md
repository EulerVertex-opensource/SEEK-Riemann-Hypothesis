---
type: lemma
title: "Joint eigenvector spanning for spherical Hecke operators"
status: draft
source:
  kind: note
depends_on: [grh_exists_eigenvector_of_commute, grh_hecke_split_comm, grh_hecke_split_adjoint]
uses_definitions: [grh_max_compact_at, grh_hecke_split]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "IsUnitary.le_span_hecke_eigenvectors"
  module: "Lib.Weil.Unramified.SphericalHecke"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/SphericalHecke.lean"
  lines: "106-116"
---

## Statement

Let $`E`$ be a CM number field and $`n`$ a finite index set. Write

```math
G_f(E,n)=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=I\},
```

where $`\mathbb A_{E,f}`$ is the ring of finite adeles of $`E`$, $`g^*`$ is the conjugate transpose, and $`I`$ is the identity matrix. Let $`W`$ be a complex vector space and $`\pi`$ a complex linear representation of $`G_f(E,n)`$ on $`W`$ that is unitary with respect to a positive-definite sesquilinear pairing $`B\colon W\times W\to\mathbb C`$ (conjugate-linear in the first argument, linear in the second, and $`G_f(E,n)`$-invariant). For a finite place $`w`$ of $`E`$, write $`\bar w`$ for its conjugate and call $`w`$ split if $`\bar w\ne w`$. Let $`p`$ be a predicate on finite places such that every $`w`$ satisfying $`p(w)`$ is split and satisfies $`p(\bar w)`$. Let $`U\subseteq W`$ be a finite-dimensional complex subspace such that:

1. for every $`w`$ with $`p(w)`$, every vector in $`U`$ is fixed by the [integral subgroup supported](../definitions/grh_max_compact_at.md) at $`w`$ and $`\bar w`$;
2. for every $`w`$ with $`p(w)`$ and every $`j\in\mathbb N`$, the [split Hecke operator](../definitions/grh_hecke_split.md) $`T_{w,j}`$ preserves $`U`$.

Then $`U`$ is contained in the complex span of the joint eigenvectors in $`U`$ of the family $`\{T_{w,j} : p(w),\ j\in\mathbb N\}`$.

## Proof

Let $`S\subseteq U`$ be the span of the joint eigenvectors of the original family in $`U`$, and suppose that $`S\subsetneq U`$. Write $`\mathcal I=\{(w,j):p(w),\ j\in\mathbb N\}`$. For $`(w,j)\in\mathcal I`$, the predicate also holds at $`\bar w`$, so $`T_{\bar w,j}`$ preserves $`U`$. By [commutativity of split Hecke operators](../assets/grh_hecke_split_comm.md), the restrictions of these operators to $`U`$ pairwise commute. The [common eigenvector lemma](../assets/grh_exists_eigenvector_of_commute.md) applied to this family and the proper subspace $`S`$ gives a scalar system $`c\colon\mathcal I\to\mathbb C`$ whose joint generalized eigenspace

```math
E_c=\left\{x\in U:\ \forall (w,j)\in\mathcal I,\ \exists k\in\mathbb N,\ (T_{\bar w,j}-c(w,j)I)^k x=0\right\}
```

is not contained in $`S`$. Here $`I`$ denotes the identity on $`U`$ and the operators act on $`U`$.

Fix $`(w,j)\in\mathcal I`$ and put $`N=T_{\bar w,j}-c(w,j)I`$ on $`U`$. By the spherical condition and the [adjointness of split Hecke operators at conjugate places](../assets/grh_hecke_split_adjoint.md), its adjoint with respect to $`B`$ is $`N^*=T_{w,j}-\overline{c(w,j)}I`$. Commutativity gives $`N^*N=NN^*`$. With $`\|z\|^2=B(z,z)`$, this yields

```math
\|Nz\|^2=B(z,N^*Nz)=B(z,NN^*z)=\|N^*z\|^2
```

for every $`z\in U`$.

We prove by induction on $`k`$ that $`N^k x=0`$ implies $`N^*x=0`$ for every $`x\in U`$. For $`k=0`$, we have $`x=0`$. If $`N^{k+1}x=0`$, then $`N^k(Nx)=0`$, so the induction hypothesis gives $`N^*Nx=0`$. Thus $`\|Nx\|^2=B(x,N^*Nx)=0`$. The norm identity and positive-definiteness give $`N^*x=0`$.

For each $`x\in E_c`$, applying the induction at every index gives $`T_{w,j}x=\overline{c(w,j)}x`$ for all $`(w,j)\in\mathcal I`$. Thus $`E_c\subseteq S`$, a contradiction.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/SphericalHecke.lean#L106-L116)

```lean
lemma IsUnitary.le_span_hecke_eigenvectors [Module ℂ W] {π B} (hB : IsUnitary π B) {p} (hp : ∀ w,
  p w → w.IsSplit ∧ p (star w)) {U : Submodule ℂ W} [Module.Finite ℂ U] (hU : ∀ w : FinPlace E,
  p w → U ≤ levelSpace π (maxCompactAt n w)) (h : ∀ w h j, ∀ x ∈ U,
  heckeSplit π (hp w h).1 j x ∈ U) : U ≤ .span ℂ {x ∈ U | ∃ c : Subtype p × ℕ
  → ℂ, ∀ i, heckeSplit π (hp _ i.1.2).1 i.2 x = c i • x} := U.comap_subtype_eq_top.1 (Not.imp_symm
  (exists_eigenvector_of_commute _ (fun i ↦ h _ (hp _ i.1.2).2 i.2) (by grind [heckeSplit_comm,
  IsConcreteLE.le_iff])) fun ⟨c, H, _⟩ ↦ H fun x a ↦ Submodule.subset_span ⟨x.2, star c,
    fun ⟨⟨w, o⟩, i⟩
  ↦ ((by simpa using a :) _ o i).elim (·.rec (by simp) (fun _ r x s ↦ sub_eq_zero.1 ((hB.1 _ ·
  |>.1.ne).mtr (by simp [heckeSplit_adjoint _ i B _ (hU w o _) hB.2, heckeSplit_comm, ↓hU _ _ _,
  hp w o, *, by simpa [sub_eq_iff_eq_add] using r _ s]; ring))) x)⟩)
```
