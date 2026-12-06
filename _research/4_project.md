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

#### The common Poisson kernel

Both sides are built on one kernel, the Green function of the Laplacian:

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
potential $$\mathcal{P}_\Omega$$ and the active density
$$\rho_{\mathrm{act}}=\rho+3p/c^2$$,

$$
\begin{aligned}
\mathcal{P}_\Omega(\mathbf{x},t)&=\int_{\Omega(t)}G_3(\mathbf{x},\mathbf{y})\,\mathrm{d}^3y,\\[4pt]
-\nabla^2\mathcal{P}_\Omega&=\mathbf{1}_\Omega,\\[4pt]
\Phi_g&=-4\pi G\rho_{\mathrm{act}}\,\mathcal{P}_\Omega .
\end{aligned}
$$

**Freezing** integrates the same kernel over the moving front.  The temperature
potential $$\psi=k_w(T_w-T_\infty)/\mathcal{L}$$ is harmonic in the water and
equals $$D=k_w(T_m-T_\infty)/\mathcal{L}$$ on the front and throughout the ice.
With the Stefan condition $$v_n=-\partial_n\psi$$, where $$v_n$$ is the normal
velocity of the front, its only source is the latent heat released at the front:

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

Here $$H_R=\dot R/R$$, $$a$$ is the scale factor with $$H=\dot a/a$$,
$$B=\sqrt{8\pi GJ/3}$$, and $$J=\rho a^4$$ is conserved for radiation; the comoving
sphere has radius $$R=a\xi$$.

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
