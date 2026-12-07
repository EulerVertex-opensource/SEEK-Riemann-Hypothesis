---
type: definition
definition_kind: assumption
title: "Assumption (Statement (P): the pairing is an inner product with the image; Bessel identity)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.8 §1, Statement (P), (III.223), p. 138"
depends_on: [word_family_record]
tags: [part-iii, rank, assumption, quoted]
---

# Assumption (Statement (P): the pairing is an inner product with the image; Bessel identity)

(Lean `BesselId`, a clause of `LinkDIV_at`.) For every record: (P1) for $\varphi\in\mathcal M_{\mathsf w,\mathbb L}$, $F\in\mathcal E_{\mathbb L}$, $\mathfrak B_{\mathsf w}(\varphi,F)=\mathfrak B^{\rm alg}_{\mathsf w}(\varphi,F)$ (read in $\mathbb C$ via the fixed embedding); (P2) there are a unitary $\Psi$ of $\mathcal E_0$ and, for each word, $\lambda_{\mathsf w}\in\mathbb C^\times$ and a unitary $\Psi_{\mathsf w}$ of $\mathcal M_{\mathsf w}$ with

$$
\mathfrak B_{\mathsf w}(\varphi,F)=\lambda_{\mathsf w}\langle\mathsf s\Psi F,P_{\mathsf w}\Psi_{\mathsf w}\varphi\rangle_{\mathcal H}\qquad(\varphi\in\mathcal M_{\mathsf w},F\in\mathcal E_0).
$$

Not proved in the paper. (These (P1), (P2) are not the (P1)–(P3) of §III.7.)

*Convention* (§III.8 of the source, used throughout that section): inner products $\langle\ ,\ \rangle_{\mathcal H}$ are conjugate-linear in the first variable and linear in the second. With the conjugate-linear map $\mathsf s$, the right side of (III.223) is then linear in $F$ and in $\varphi$, as the pairing $\mathfrak B_{\mathsf w}$ is.
