---
type: lemma
title: "The modulus lift equals the local residue datum"
status: draft
source:
  kind: note
depends_on: [grh_modulus_residue_reduction]
uses_definitions: [grh_modulus_lift_fn, grh_residue_datum, grh_modulus_2, grh_vec_to_mat, grh_residue_or_zero, grh_modulus_places, grh_reduce_at_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "liftFn_eq_residueDatum"
  module: "Lib.Weil.Lift.Staircase"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Staircase.lean"
  lines: "122-125"
  statement_hash: "3a97bef23d84"
  proof_hash: "1386818e61ff"
---

## Statement

Let $`n`$ and $`n'`$ be finite index sets and let $`E`$ be a CM number field. Let $`\iota`$ be a finite index set and let $`w`$ map $`\iota`$ to the finite places of $`E`$, viewed as nonzero prime ideals of $`\mathcal O_E`$. Let $`\mathfrak m`$ be a [modulus](../definitions/grh_modulus_2.md), meaning a nonzero ideal of $`\mathcal O_E`$ such that $`\mathfrak m\subseteq v`$ implies $`\mathfrak m\nsubseteq\bar v`$ for every finite place $`v`$, where $`\bar v`$ is the conjugate place. Assume that its set of dividing places is
```math
S:=\{v:\mathfrak m\subseteq v\}=\{w(i):i\in\iota\}.
```
Write $`A=\mathbb A_{E,f}`$ for the finite adele ring, $`\widehat{\mathcal O}_E`$ for its subring of everywhere integral adeles, and $`\mathcal O_v`$ and $`k_v`$ for the ring of integers and residue field of the completion $`E_v`$. Let $`R=\mathcal O_E/\mathfrak m`$, let $`\mathrm{red}_{\mathfrak m}:\widehat{\mathcal O}_E\to R`$ be the chosen reduction map of $`\mathfrak m`$, and let $`q_i=\mathrm{red}^{\mathfrak m}_{w(i)}:R\to k_{w(i)}`$ be the residue map at $`w(i)`$, induced by the canonical map $`\mathcal O_E\to k_{w(i)}`$.

For any function $`f:\bigl(\prod_{i\in\iota}\mathrm{Mat}_{n'\times n}(k_{w(i)})\bigr)\to\mathbb C`$, define $`\Psi:R^{n'\times n}\to\mathbb C`$ by $`\Psi(y)=f\bigl(( [q_i(y(r,c))]_{r\in n',\,c\in n})_{i\in\iota}\bigr)`$. Here $`R^{n'\times n}`$ consists of functions on the index pairs, which are read as the [matrices](../definitions/grh_vec_to_mat.md) $`\mathrm{vec}^{-1}(y)`$. Then, as functions on $`A^{n'\times n}`$,
```math
\mathrm{infl}_{\mathfrak m}(\Psi)=f\circ\mathrm{red}_w,
```
where $`\mathrm{infl}_{\mathfrak m}`$ is the [inflation of residue functions](../definitions/grh_modulus_lift_fn.md) and $`f\circ\mathrm{red}_w`$ is the [residue datum](../definitions/grh_residue_datum.md) of $`(w,f)`$.
The lift sends $`x`$ to $`\Psi\bigl(p\mapsto\mathrm{red}_{\mathfrak m}(e_S x(p))\bigr)`$ if every $`e_S x(p)`$ belongs to $`\widehat{\mathcal O}_E`$, and to $`0`$ otherwise. Here $`e_S`$ is the idempotent finite adele with component $`1`$ at the places in $`S`$ and $`0`$ elsewhere. The residue datum sends $`x`$ to $`f`$ applied to the family of entrywise residue matrices at $`w(i)`$ if $`x(p)_{w(i)}\in\mathcal O_{w(i)}`$ for every $`i\in\iota`$ and every $`p\in n'\times n`$, and to $`0`$ otherwise. The entrywise map is the [reduction extended by zero](../definitions/grh_residue_or_zero.md) $`\mathrm{red}_{w(i)}\colon E_{w(i)}\to k_{w(i)}`$, which uses ordinary reduction on $`\mathcal O_{w(i)}`$ and takes the value $`0`$ outside it.

## Proof

Both functions vanish unless $`x(p)_v\in\mathcal O_v`$ for all $`v\in S=\{w(i)\}`$ and all $`p`$, since $`e_Sx(p)`$ is integral exactly then. Otherwise, fix $`i\in\iota`$ and $`p\in n'\times n`$. Since $`\mathfrak m`$ is a modulus, $`w(i)\in S=\{v:\mathfrak m\subseteq v\}`$, and $`e_Sx(p)\in\widehat{\mathcal O}_E`$, [compatibility of modulus reduction with reduction at a finite place](grh_modulus_residue_reduction.md) shows that $`q_i\bigl(\mathrm{red}_{\mathfrak m}(e_Sx(p))\bigr)`$ equals the [reduction](../definitions/grh_reduce_at_2.md) at $`w(i)`$ of $`e_Sx(p)`$, namely the residue in $`k_{w(i)}`$ of its $`w(i)`$-component $`(e_Sx(p))_{w(i)}`$. Since $`w(i)\in S`$, the idempotent $`e_S`$ has $`w(i)`$-component $`1`$, so $`(e_Sx(p))_{w(i)}=x(p)_{w(i)}`$. Because $`x(p)_{w(i)}\in\mathcal O_{w(i)}`$, the extended-by-zero reduction $`\mathrm{red}_{w(i)}\bigl(x(p)_{w(i)}\bigr)`$ agrees with this ordinary residue of $`x(p)_{w(i)}`$ in $`k_{w(i)}`$. Thus the two families of matrices agree entrywise for every $`i\in\iota`$, and both functions apply $`f`$ to the same argument.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Staircase.lean#L122-L125)

```lean
lemma liftFn_eq_residueDatum (hS : places 𝔪 = Set.range w) f :
  𝔪.liftFn ((f fun i ↦ .map · (modulusResidue _ (hS.ge ⟨i, rfl⟩))) ∘ @vecToMat n n' _) =
  residueDatum w f := by ext; simp_all [residueDatum, Modulus.liftFn, idem_mul_mem_Ô,
  @forall_comm ι, Matrix.map, vecToMat, reduceAt, ← residueOrZero_coe, RingHom.codRestrict]; congr
```
