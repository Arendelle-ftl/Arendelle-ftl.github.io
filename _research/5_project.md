---
layout: page
title: Predicting the Power-Law Tail of Tunneling Decay from the Resonance Width
description:
importance: 0
---

<style>
  @media (max-width: 575px) {
    .post-header .post-title {
      font-size: clamp(1.5rem, 7vw, 2.5rem);
      letter-spacing: -0.01em;
    }
    .post-header .post-title,
    article > p:first-of-type {
      text-wrap: balance;
    }
    article mjx-container[display="true"] > mjx-math {
      font-size: min(1em, 5vw);
    }
  }
</style>

A shorter tunneling lifetime can make it more likely to find the particle in the
well long after release.

- State: Proofs on arXiv and formalized in Lean 4; Letter in preparation
- AI-assisted mathematics for physics: I used AI to help develop the spectral argument
  and formalize the proofs in Lean&nbsp;4. One estimate in the proof suggests a picture
  of the barrier as a partially transmitting mirror for matter waves.
- [Companion paper](https://arxiv.org/abs/2612.17001): the proofs, *Threshold Amplitudes and Twilight Times for Half-line Tunnelling* (arXiv:2612.17001)
- [Lean 4 formalization](https://github.com/Arendelle-ftl/twilight-moving-window-lean4): release v1.0.0, with a [theorem index](https://github.com/Arendelle-ftl/twilight-moving-window-lean4/blob/v1.0.0/verification/statement-map.tsv) from each numbered statement of the paper to its Lean declarations

#### The matter-wave mirror

Prepare a particle of mass $$m$$ in the ground state of a box of length $$a$$. Keep
the hard wall at $$x=0$$ and replace the other wall with a barrier $$V(x)\ge0$$ on
$$a<x<b$$, with free space beyond. On each round trip the barrier reflects most of the
wave and transmits a small fraction, like a partially transmitting mirror.

<div class="d-flex flex-wrap justify-content-center align-items-center mt-3">
  <div class="mw-100 px-3 py-2">{% include figures/tunneling_mirror.svg %}</div>
  <div class="mw-100 px-3 py-2">{% include figures/tunneling_density.svg %}</div>
</div>
<div class="caption">
    The barrier on \(a&lt;x&lt;b\) acts as a weakly transmitting mirror.
    The density curves at release and at late times each integrate to one within the well.
</div>

The initial wave is $$\phi_1(x)=\sqrt{2/a}\,\sin(k_1x)$$, with $$k_1=\pi/a$$ and
$$E_1=\hbar^2k_1^2/(2m)$$. The probability of finding the particle
**anywhere in the well** decays approximately exponentially at intermediate times
and follows a power law at late times.

$$
\begin{aligned}
P_1(t)&=\int_0^a |\psi(t,x)|^2\,\mathrm{d}x\\[4pt]
&\simeq
\begin{cases}
A_1^2\,e^{-t/\tau_1} & \text{pole regime},\\[2pt]
C_1\,t^{-3} & \text{late times}.
\end{cases}
\end{aligned}
$$

Here $$\Gamma_1$$ is the resonance width, $$\tau_1=\hbar/\Gamma_1$$ its lifetime,
and $$A_1^2$$ the prefactor of the exponential.
For a point barrier the tail and its coefficient are known
([Winter 1961](https://doi.org/10.1103/PhysRev.123.1503);
[Dicus et al. 2002](https://doi.org/10.1103/PhysRevA.65.032116)). For a barrier of
finite width, the question is whether $$\Gamma_1$$ fixes $$C_1$$.

#### One transfer matrix at two energies

**From the Schrödinger equation.** The stationary equation is a first-order system in
$$x$$ for the value and slope of the wave. Integrating it from $$a$$ to $$b$$ gives
the transfer matrix $$T(E)$$:

$$
\begin{gathered}
-\frac{\hbar^2}{2m}\,\psi''+V\psi=E\psi,\\[6pt]
\frac{\mathrm{d}}{\mathrm{d}x}\binom{\psi}{\psi'}
=\begin{pmatrix}0&1\\[2pt] \tfrac{2m}{\hbar^2}(V\!-\!E)&0\end{pmatrix}
\binom{\psi}{\psi'},\\[6pt]
\binom{\psi(b)}{\psi'(b)}=T(E)\binom{\psi(a)}{\psi'(a)}.
\end{gathered}
$$

The generator has zero trace, so $$\det T=1$$.

**A high barrier.** Raise the barrier at fixed shape and width: $$V=V_0U$$ with
$$V_0\to\infty$$, for any bounded, piecewise continuous $$U\ge0$$ that vanishes on no
interval. The zero-energy solution with $$c(a)=1$$ and $$c'(a)=0$$ grows across the
barrier and leaves with slope $$K=c'(b)=T_{21}(0)$$. A bounded energy changes it only
by a factor that tends to one, so $$K$$ sets the scale of the whole matrix
([Proposition 4.4](https://arxiv.org/html/2612.17001v1#S4.Thmtheorem4),
[Proposition 4.6](https://arxiv.org/html/2612.17001v1#S4.Thmtheorem6)):

$$
\begin{aligned}
\ln(aK)&\sim S=\frac{1}{\hbar}\int_a^b\sqrt{2mV}\,\mathrm{d}x,\\[4pt]
\frac{T(E)}{K}&\longrightarrow
\begin{pmatrix}0&0\\1&0\end{pmatrix},
\end{aligned}
$$

uniformly on compact sets of complex energies. A slope computed at **zero energy**
thus also governs the resonance near $$E_1$$.

**Leakage at the resonance.** Send a unit wave of energy $$E_1$$ at the isolated
barrier, with reflected and transmitted amplitudes $$r$$ and $$u$$. Matching value and
slope, then solving with $$\det T=1$$ and the limit above, gives the transmission
probability $$\mathcal D_1$$:

$$
\begin{gathered}
T(E_1)\binom{1+r}{ik_1(1-r)}=\binom{u}{ik_1u},\\[6pt]
u\sim-\frac{2ik_1}{K},\qquad
\mathcal D_1=|u|^2\sim\frac{4k_1^2}{K^2}.
\end{gathered}
$$

The wave loses this fraction on each round trip, which lasts $$2a/v_1$$ with
$$v_1=\hbar k_1/m$$ ([Theorem 4.7](https://arxiv.org/html/2612.17001v1#S4.Thmtheorem7)):

$$
\begin{aligned}
\frac{\Gamma_1}{\hbar}&\sim\frac{\mathcal D_1}{2a/v_1},\\[4pt]
\frac{\Gamma_1}{E_1}&\sim\frac{\mathcal D_1}{\pi}\sim\frac{4\pi}{(aK)^2}.
\end{aligned}
$$

**Long waves at the threshold.** At zero energy the wave that vanishes at the wall is
$$s_0(x)=x$$ in the well. $$T(0)$$ carries it across the barrier, and its exit slope
is the zero-energy Jost function $$F(0)$$:

$$
\begin{gathered}
T(0)\binom{a}{1}=\binom{s_0(b)}{s_0'(b)},\\[6pt]
F(0)=s_0'(b)=aK+T_{22}(0).
\end{gathered}
$$

For small $$k$$ the same wave, $$\sin(kx)/k$$ in the well, is a sinusoid of amplitude
$$\sim F(0)/k$$ outside. Normalizing that amplitude to $$\sqrt{2/\pi}$$ gives the
standing wave per unit wave number in the well,

$$
\chi_k(x)\sim\sqrt{\frac{2}{\pi}}\,\frac{kx}{F(0)} .
$$

The long-wave amplitude is linear in $$x$$. Conditional on finding the particle in
the well, its density $$|\psi(t,x)|^2/P_1(t)$$ therefore approaches $$3x^2/a^3$$
at late times, as shown in the figure.

For long waves, the reflection phase to leading order is that of a hard wall at
$$a+\ell_0$$, where $$F(0)=K(a+\ell_0)$$. As the barrier rises, $$\ell_0/a\to0$$.

#### The tail and the twilight time

**The width enters twice.** Each standing wave appears twice in the
[spectral representation](https://arxiv.org/html/2612.17001v1#S5.Thmtheorem6) of the
wave in the well, at the point $$x$$ and in its overlap with $$\phi_1$$:

$$
\begin{aligned}
\psi(t,x)&=\int_0^\infty e^{-i\hbar k^2t/(2m)}\,\chi_k(x)\\[4pt]
&\qquad\times\langle\chi_k,\phi_1\rangle\,\mathrm{d}k .
\end{aligned}
$$

At late times only long waves, $$k\lesssim k_t=\sqrt{2m/(\hbar t)}$$, add in phase.
With $$J_1=\int_0^a y\,\phi_1(y)\,\mathrm{d}y=\sqrt{2}\,a^{3/2}/\pi,$$ each contributes
in proportion to $$k^2$$, and the Fresnel integral gives the tail:

$$
\begin{aligned}
\chi_k(x)\,\langle\chi_k,\phi_1\rangle&\sim\frac{2xJ_1}{\pi F(0)^2}\,k^2,\\[4pt]
\psi_{\rm tail}(t,x)&=\frac{e^{-3\pi i/4}\,xJ_1}{2\sqrt{\pi}\,F(0)^2}\,k_t^3,\\[4pt]
P_1(t)&\sim C_1t^{-3},\\[4pt]
C_1&=\frac{\pi^3}{6F(0)^4}\left(\frac{\hbar}{E_1}\right)^3 .
\end{aligned}
$$

As the barrier rises, $$F(0)\sim aK$$. The two factors of $$1/F(0)$$ supply one
transmission probability, and with it one power of the width:

$$
\frac{1}{F(0)^2}\sim\frac{1}{(aK)^2}
\sim\frac{\mathcal D_1}{4\pi^2}
\sim\frac{\Gamma_1}{4\pi E_1}.
$$

Inserted in $$C_1$$, this gives the
[ground-state prefactor](https://arxiv.org/html/2612.17001v1#S4.Thmtheorem12)

$$
\boxed{\;C_1 \sim \frac{\pi}{96}
  \left(\frac{\hbar}{E_1}\right)^3
  \left(\frac{\Gamma_1}{E_1}\right)^2\;}
$$

The slope $$K$$ has cancelled. Compare two wells that differ only in the height of an
already high barrier. A resonance twice as broad halves the lifetime, yet at a common,
sufficiently late time the probability in the well is about four times as large.

**The twilight time** $$t_\times=X\tau_1$$ is the late crossing of the two envelopes,
with $$X>3$$. As the barrier rises, $$A_1^2\to1$$ and $$\ln(E_1/\Gamma_1)\sim2S$$, so

$$
\begin{aligned}
A_1^2e^{-X}&=\frac{C_1}{(X\tau_1)^3},\\[4pt]
X^3e^{-X}&\sim\frac{\pi}{96}
\left(\frac{\Gamma_1}{E_1}\right)^5,\\[4pt]
X-3\ln X&\sim 10S,\qquad \frac{X}{S}\to 10 .
\end{aligned}
$$

In lifetimes, the twilight time is asymptotically ten times the barrier action: four
from the tail coefficient and six from the lifetime units.

As the barrier rises, the crossing moves to later times and eventually lies in the
window $$8S\le t/\tau_1\le 12S$$. Near the crossing, the two waves interfere.
[Theorem 5.1](https://arxiv.org/html/2612.17001v1#S5.Thmtheorem1) shows that the
coherent sum of the resonance and threshold waves predicts the probability in the
well with a relative error that tends to zero uniformly across this moving window.
