---
layout: page
title: Stefan Growth and Radiation-Dominated Cosmology
description: 
#img: assets/img/12.jpg
importance: 1
#category: work
#related_publications: einstein1956investigations, einstein1950meaning
---

- Supervisor: Prof. Federico Toschi (Eindhoven University of Technology)
- State: Ongoing
- Time: January 2026 - present
- Abstract: We develop a freezing analogue of radiation-dominated cosmology.  The
Stefan growth of an ice front gives $$R(t)\propto t^{1/2}$$ and hence
$$H_R^2\propto R^{-4}$$, the scaling of a radiation-dominated Friedmann universe.
We establish this as a potential-theoretic correspondence through a common
Poisson kernel and derive exact growth laws for spheres and ellipsoids.  We
further develop anisotropic freezing models with an actively cooled core,
buoyancy-driven convection and thermal forcing, relating the deformation of the
interface to Bianchi-type shear.  2D and 3D phase-field AFiD-MuRPhFi simulations
test the analytical growth laws, the geometric effects and the interface
deformation.
- [Download Part I](https://Arendelle-ftl.github.io/assets/pdf/Internship.pdf): internship report, *Spherical Freezing Analogy for Cosmology*
- [Download Part II](https://Arendelle-ftl.github.io/assets/pdf/Stefan%20Growth%20and%20Radiation-Dominated%20Cosmology.pdf): *Stefan Growth and Radiation-Dominated Cosmology: A Potential-Theoretic Correspondence*

#### The freezing-lake analogy

Ice on a lake thickens as $$s(t)\propto t^{1/2}$$, because the latent heat released
at the ice--water front has to be conducted to the cold air through the ice already
formed.  With the Hubble-like rate $$H_s=\dot s/s$$ this reads
$$H_s^2\propto s^{-4}$$: the Friedmann equation $$H^2\propto a^{-4}$$ of a flat,
radiation-dominated universe, with the ice thickness $$s$$ in the role of the scale
factor $$a$$ ([Faraoni 2020](https://doi.org/10.1103/PhysRevResearch.2.013187);
[Niehof et al. 2026](https://arxiv.org/abs/2602.24019)).  Each side follows from a
short classical argument.

<div class="d-flex flex-wrap justify-content-center align-items-center mt-3">
  <div class="mw-100 px-3 py-2">{% include figures/freezing_lake_schematic.svg %}</div>
  <div class="mw-100 px-3 py-2">{% include figures/freezing_lake_growth.svg %}</div>
</div>
<div class="caption">
    Ice of thickness \(s(t)\) grows on a lake under cold air, with \(s\propto t^{1/2}\).
</div>

**From Newtonian gravity and energy conservation.**  Take a homogeneous, isotropic
fluid with density $$\rho$$ (energy density divided by $$c^2$$) and pressure $$p$$,
and no cosmological constant.  A comoving sphere of radius $$r=a(t)\,\xi$$ holds the
mass $$M_\xi=\tfrac{4\pi}{3}\rho r^3$$ and expands at the rate
$$H=\dot a/a=\dot r/r$$.  The first law, $$\mathrm{d}(\rho c^2V)=-p\,\mathrm{d}V$$,
and Newtonian gravity sourced by the relativistic active density
$$\rho_{\mathrm{act}}=\rho+3p/c^2$$ give

$$
\begin{aligned}
\dot\rho&=-3H\left(\rho+\frac{p}{c^2}\right),\\[4pt]
\ddot r&=-\frac{4\pi G}{3}\,\rho_{\mathrm{act}}\,r .
\end{aligned}
$$

Together they conserve the Newtonian energy per unit mass at the surface of the
sphere, $$e_\xi=\tfrac12\dot r^2-GM_\xi/r$$.  This is the Friedmann equation, with
$$2e_\xi/\xi^2$$ in the place of the curvature term $$-kc^2$$:

$$
H^2=\frac{8\pi G}{3}\,\rho+\frac{2e_\xi}{a^2\xi^2}.
$$

Radiation has $$p=\rho c^2/3$$, so $$J=\rho a^4$$ is conserved, and the flat,
expanding case $$e_\xi=0$$ gives

$$
\begin{aligned}
a\dot a&=B=\sqrt{\frac{8\pi GJ}{3}},\\[4pt]
a^2&=a_0^2+2B(t-t_0),\\[4pt]
H^2&=\frac{B^2}{a^4}.
\end{aligned}
$$

**From the Stefan condition.**  Let $$\mathcal{L}$$ be the latent heat per unit
volume, $$T_m$$ the melting temperature, and $$k_i$$, $$k_w$$ the thermal
conductivities of ice and water.  Energy conservation at a front that advances into
the water with normal velocity $$v_n$$ is the Stefan condition: the latent heat
released equals the jump in the conductive heat flux,

$$
\mathcal{L}\,v_n=k_i\,\partial_nT_i-k_w\,\partial_nT_w ,
$$

where $$\partial_n$$ is the derivative along the normal from ice to water.  In the
lake the water stays at $$T_m$$ and carries no flux, the ice surface is held at the
air temperature $$T_a<T_m$$, and conduction in the ice is quasi-static, so its
temperature is linear and $$\partial_nT_i=(T_m-T_a)/s$$.  With $$v_n=\dot s$$,

$$
\begin{aligned}
s\dot s&=D_i=\frac{k_i(T_m-T_a)}{\mathcal{L}},\\[4pt]
s^2&=s_0^2+2D_i(t-t_0),\\[4pt]
H_s^2&=\frac{D_i^2}{s^4}.
\end{aligned}
$$

This is the radiation-era equation, with $$s$$ in the place of $$a$$ and $$D_i$$ in
the place of $$B$$.

#### The common Poisson kernel

The two sides share more than this reduced equation: both are built on one kernel,
the Green function of the Laplacian:

$$
\begin{aligned}
G_3(\mathbf{x},\mathbf{y})&=\frac{1}{4\pi\lvert\mathbf{x}-\mathbf{y}\rvert},\\[4pt]
-\nabla^2G_3&=\delta^{(3)}(\mathbf{x}-\mathbf{y}).
\end{aligned}
$$

Let $$\Omega(t)$$ be a region with boundary $$\Gamma$$ and indicator
$$\mathbf{1}_\Omega$$: the ice on the thermal side, a uniform comoving ball on the
gravitational side.  Gravity and freezing are two integrals of this kernel.

**Gravity** integrates the kernel over the bulk.  With the geometric volume
potential $$\mathcal{P}_\Omega$$ and the active density $$\rho_{\mathrm{act}}$$,

$$
\begin{aligned}
\mathcal{P}_\Omega(\mathbf{x},t)&=\int_{\Omega(t)}G_3(\mathbf{x},\mathbf{y})\,\mathrm{d}^3y,\\[4pt]
-\nabla^2\mathcal{P}_\Omega&=\mathbf{1}_\Omega,\\[4pt]
\Phi_g&=-4\pi G\rho_{\mathrm{act}}\,\mathcal{P}_\Omega .
\end{aligned}
$$

**Freezing** integrates the same kernel over the moving front.  Let the ice now
grow into an unbounded bath of water at $$T_\infty<T_m$$, the ice itself staying
at $$T_m$$.  The temperature potential $$\psi=k_w(T_w-T_\infty)/\mathcal{L}$$ is
then harmonic in the water and equals $$D=k_w(T_m-T_\infty)/\mathcal{L}$$ on the
front and throughout the ice.  The Stefan condition becomes
$$v_n=-\partial_n\psi$$, so the only source of $$\psi$$ is the latent heat released
at the front:

$$
\begin{aligned}
\psi(\mathbf{x},t)&=\int_{\Gamma(t)}G_3(\mathbf{x},\mathbf{y})\,v_n\,\mathrm{d}S_y,\\[4pt]
-\nabla^2\psi&=v_n\,\delta_\Gamma=\partial_t\mathbf{1}_\Omega .
\end{aligned}
$$

The source of $$\psi$$ is the time derivative of the source of
$$\mathcal{P}_\Omega$$, and both potentials decay at infinity.  This gives the
correspondence

$$
\boxed{\;\psi=\partial_t\mathcal{P}_\Omega=-\frac{1}{4\pi G}\,\partial_t\!\left(\frac{\Phi_g}{\rho_{\mathrm{act}}}\right)\;}
$$

The Eulerian time derivative converts the volume source of gravity into the
surface source of freezing.

#### Exact growth laws

For a sphere, $$\mathcal{P}_R(0)=\tfrac12R^2$$, so
$$\partial_t\mathcal{P}_R(0)=R\dot R$$.  Freezing fixes this quantity to $$D$$, and
the flat radiation era fixes it to a constant as well, so both sides obey the
same law:

$$
\begin{array}{ccc}
\text{Freezing} & & \text{Radiation}\\[6pt]
R\dot R=D & \longleftrightarrow & a\dot a=B\\[8pt]
H_R^2=\dfrac{D^2}{R^4} & \longleftrightarrow & H^2=\dfrac{B^2}{a^4}
\end{array}
$$

Here $$H_R=\dot R/R$$, and the comoving sphere has radius $$R=a\xi$$; $$a$$, $$H$$
and $$B$$ are those of the radiation era above.

Ellipsoids are exact homothetic solutions of the ideal Stefan problem.  All axes
expand at a common, FLRW-like rate set by the capacity $$C$$ of the ellipsoid:

$$
\begin{gathered}
H_1=H_2=H_3=H_V=\frac{DC}{3V},\\[6pt]
H_V^2R_V^4=D^2\mathcal{C}^2,
\qquad
\mathcal{C}=\frac{C}{4\pi R_V},
\end{gathered}
$$

where $$V$$ is the volume and $$R_V=(3V/4\pi)^{1/3}$$ the equal-volume radius;
$$\mathcal{C}=1$$ for a sphere.
