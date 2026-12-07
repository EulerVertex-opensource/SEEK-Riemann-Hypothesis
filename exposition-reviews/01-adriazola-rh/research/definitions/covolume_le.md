---
type: definition
title: "Definition (squared covolume bound CovolumeLe)"
status: draft
source:
  kind: paper
  paper_id: adriazola2026
  location: "Section 8, eq. (8.3), p. 16"
depends_on: [datum_spaces_and_maps, m_fold_twist_and_integrality]
tags: [part2_determinant]
---
For a finite indexed family $y=(y_i)$ in $Y_T$ and a real number $c$ (the coordinates and terminal class representatives are those fixed by the construction in the source; $\Theta_1$ is the chain at the trivial twist $1$):

Let $v_\sigma(z)$ be the vector obtained by applying
$\sigma\in\operatorname{Aut}(\mathbb C)$ to each of the prescribed
coordinates of $\Theta_1z$ at the terminal class representatives.
The class pairing has a rational positive definite matrix $G_{\rm cl}$
in these coordinates. Set $N_\sigma(z)=v_\sigma(z)^*G_{\rm cl}v_\sigma(z)$.
Then

$$
\operatorname{CovolumeLe}(y,c)\quad\Longleftrightarrow\quad
\left|\det\bigl(v_\sigma(y_i)^*G_{\rm cl}v_\sigma(y_j)\bigr)_{ij}\right|
\le e^c\qquad(\sigma\in\operatorname{Aut}(\mathbb C)). \tag{8.3}
$$

The Gram matrix is formed after acting on coordinates, so it is positive
semidefinite for every field automorphism. This order matters even with rational
$G_{\rm cl}$, since an arbitrary $\sigma$ can fail to commute with complex conjugation.
