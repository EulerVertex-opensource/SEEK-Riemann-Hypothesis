---
type: lemma
title: "Preservation of K-invariance under right composition with elementary matrix actions"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_unitary_casimir_ge, grh_is_k_invariant_form]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsKInvariantForm.mul_E"
  module: "Lib.DiscreteSeries.Rigidity.CasimirGrowth"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Rigidity/CasimirGrowth.lean"
  lines: "28-30"
  statement_hash: "f9cc71413eaf"
  proof_hash: "6ce0f82fb77c"
---

## Statement

Let $`n`$ and $`I`$ be finite index sets, let $`H`$ be a complex inner product space, and let $`\varepsilon:n\to\mathbb Z^\times=\{\pm1\}`$ and $`l:n\to\mathbb Z`$. Let $`\rho`$ be a $`\mathfrak{gl}_n(\mathbb C)`$-module structure on $`H`$, and write $`E_{ab}=\rho(e_{ab})`$ for the action of the elementary matrix $`e_{ab}`$ in position $`(a,b)`$. Products of endomorphisms denote composition, with the right factor applied first. Let $`J:I\to\mathrm{End}_{\mathbb C}(H)`$.

Assume that $`\rho`$ is [infinitesimally unitary with Casimir bounded below](../definitions/grh_is_unitary_casimir_ge.md) by $`\mathrm{cas}(l)`$. Explicitly, for every $`a,b\in n`$ and $`v,w\in H`$,
```math
\langle E_{ab}v,w\rangle=\varepsilon_a\varepsilon_b\langle v,E_{ba}w\rangle,
```
and for every $`y\in H`$,
```math
\mathrm{cas}(l)\|y\|^2\le\mathrm{Re}\langle y,\Omega y\rangle,
\qquad \Omega=\sum_{a,b\in n}E_{ab}E_{ba},
```
where $`\mathrm{cas}(l)=\frac14\sum_{a\in n}(l_a^2-r_a^2)`$ and $`r_a=\#\{b\in n:l_b< l_a\}-\#\{b\in n:l_a< l_b\}`$. The inner product is linear in its second variable.

A family $`(T_s)_{s\in S}`$ indexed by a finite set is $`K`$-invariant (that is, the form $`\sum_s\langle T_su,T_sv\rangle`$ is $`K`$-invariant [↗](../definitions/grh_is_k_invariant_form.md)) if there exists a complex-linear endomorphism $`D`$ of $`H`$ such that $`E_{ab}D=DE_{ab}`$ whenever $`\varepsilon_a=\varepsilon_b`$ and, for all $`u,v\in H`$,
```math
\sum_{s\in S}\langle T_su,T_sv\rangle=\langle u,Dv\rangle.
```
If $`(J_i)_{i\in I}`$ is $`K`$-invariant, then the family $`(J_iE_{qp})_{(p,q,i)\in n\times n\times I}`$ is $`K`$-invariant.

## Proof

Let $`D`$ witness the $`K`$-invariance of $`(J_i)`$ and put $`D'=\sum_{c,d\in n}\varepsilon_c\varepsilon_dE_{cd}DE_{dc}`$. The adjoint relation gives $`\sum_{p,q,i}\langle J_iE_{qp}u,J_iE_{qp}v\rangle=\sum_{p,q}\langle E_{qp}u,DE_{qp}v\rangle=\langle u,D'v\rangle`$. Moreover $`D'`$ commutes with $`E_{ab}`$ when $`\varepsilon_a=\varepsilon_b`$: expanding with $`[e_{ab},e_{cd}]=\delta_{bc}e_{ad}-\delta_{da}e_{cb}`$ and using that $`D`$ commutes with $`E_{ab}`$, the resulting terms cancel in pairs because $`\varepsilon_a=\varepsilon_b`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Rigidity/CasimirGrowth.lean#L28-L30)

```lean
lemma IsKInvariantForm.mul_E (h : IsUnitaryCasimirGe l ρ) : IsKInvariantForm ε ρ J →
  IsKInvariantForm ε ρ fun (p, q, i) ↦ J i * ρ.E q p := fun ⟨_, k, i⟩ ↦ ⟨_,
  (ρ.commute_E_sum_E_mul_mul_E (· * ·) ‹_› <| k · · ·), by simp_all [sum_prod_type, h.1, mul_comm]⟩
```
