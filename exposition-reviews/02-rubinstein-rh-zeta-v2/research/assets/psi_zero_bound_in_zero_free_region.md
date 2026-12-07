---
type: lemma
title: "Bound for psi_0(u, chi) (Step 4 of III.2)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.2, Step 4, (III.28), p. 67"
depends_on: [zero_free_region_as_used, truncated_explicit_formula_z3]
tags: [part-iii, estimate-c]
---

# Bound for psi_0(u, chi) (Step 4 of III.2)

Under the assumptions of Steps 2–3 (with $\chi$ primitive) there are $C_4$ and $c_2>0$, depending only on $c_0$, such that for $u\ge e$, with $v=\log u$,

$$
|\psi_0(u,\chi)|\le C_4\,u\,(v+\lambda)^2\exp\Big(-\frac{c_2\,v}{\lambda+\sqrt v}\Big).
$$

## Proof

Transcribed from the source:

*Proof.* Take $T=\exp(\sqrt v)$ in (Z3); then $2\le T\le u$. Put $c_2=\min(c/3,1)$ and $\mathcal E=\exp(-c_2v/(\lambda+\sqrt v))$. For $|\gamma|<T$ we have $\log(|\gamma|+3)\le\sqrt v+2$, so by (III.26) $\beta\le1-c/(\lambda+\sqrt v+2)\le1-c_2/(\lambda+\sqrt v)$, and $|u^\rho|\le u\mathcal E$. By Step 3, $\sum_{|\gamma|<T}|u^\rho/\rho|\le C_3(\lambda+\sqrt v)^2u\mathcal E$. The error terms of (Z3): $1/T=e^{-\sqrt v}\le\mathcal E$ because $c_2v/(\lambda+\sqrt v)\le\sqrt v$, and $\log(NuT)\le2(v+\lambda)$, so the first is at most $4(v+\lambda)^2u\mathcal E$. Since $u\mathcal E\ge1$, the second is at most $(v+\lambda)^2u\mathcal E$, and the third at most $C_3\lambda^2u\mathcal E$. 
