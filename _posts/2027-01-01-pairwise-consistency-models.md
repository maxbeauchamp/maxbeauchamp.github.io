---
title: "Pairwise Consistency Models: one transport for diffusion models and variational assimilation"
usemath: true
comments: true
date: 2027-01-01 00:00:00 -0000
layout: single
classes: wide
author_profile: true
header:
  teaser: /assets/images/post_iclr/unified_timeline.png
---

## Pairwise Consistency Models for Bayesian Transport and Variational Data Assimilation

**Accepted at** *ICLR 2027 (International Conference on Learning Representations)* — with Ronan Fablet, Paul de Nailly, Suman Singha, Tore Wulf, Maël Le Guillouzic, Bertrand Bessagnet and Bertrand Chapron.

*Third post of the series, after [4DVarNet]({% post_url 2023-04-19-4dvarnet-ssh %}) and [4DVarNet-SPDE]({% post_url 2025-12-01-test %}). The whole story is on the [blog page](/blog/).*

---

### Two communities, one bottleneck

Score-based diffusion models and variational data assimilation are usually seen as two different worlds. Yet both move a state along a continuous transport field towards the posterior $p(\mathbf{x}\mid\mathbf{y})$:

- a diffusion model follows the score of a sequence of noised distributions, $\dot{\mathbf{x}} = \nabla_{\mathbf{x}}\log p_t(\mathbf{x}\mid\mathbf{y})$;
- 4D-Var, and learned solvers such as 4DVarNet, follow the gradient flow of a cost, $\dot{\mathbf{x}} = -\nabla_{\mathbf{x}}\mathcal{J}(\mathbf{x},\mathbf{y})$.

In both cases inference means integrating this field numerically, with tens to hundreds of network evaluations per sample.

![Diffusion-style and variational-style transport](/assets/images/post_iclr/diffusion_vs_variational.png)
*Diffusion models and variational optimisation both transport a state along a gradient flow; pairwise consistency models learn its jumps.*

### Learn the jumps, not the field

Instead of the infinitesimal field, we learn **finite-time transport operators** between any two solver times $t$ and $t'$:

$$g_\theta(\mathbf{x}^{(t)}, t, t') \approx \Phi_{t\to t'}(\mathbf{x}^{(t)}), \qquad \Phi_{t\to t''} = \Phi_{t'\to t''}\circ\Phi_{t\to t'} .$$

Training enforces the same semigroup property on $g_\theta$ ("pairwise consistency"), so that one big jump and several small ones agree. Sampling then takes a few jumps instead of an ODE integration.

The second ingredient comes from data assimilation: a **learned variational cost** $\mathcal{J}_\phi = \mathcal{J}_o + \mathcal{J}_b$. Each jump is conditioned on its gradient at the current state, which tells the transport how far that state is from the observations and from a learned prior. The observation operator stays explicit, exactly as in 4DVarNet, so sparse, gappy or multi-resolution observations need no change of network.

### Four models in one framework

| Model | Learns | Trained from |
|---|---|---|
| **Pairwise CM** | jumps $g_\theta(\mathbf{x}^{(t)},t,t',\mathbf{y})$ | a flow-matching teacher |
| **VarCM** | jumps driven by $\nabla\mathcal{J}_\phi$, and $\mathcal{J}_\phi$ itself | pairs (state, observations) only: no teacher, no forward diffusion |
| **DynCM** | jumps along a space–time trajectory | a dynamical flow-matching teacher |
| **DynVarCM** | the same, driven by $\nabla\mathcal{J}_\phi$ | pairs only |

The two teacher-free models (VarCM, DynVarCM) are trained with self-consistency and a proper scoring rule (CRPS) on the generated ensemble.

### Solver time becomes physical time

The space–time models make the link with physics explicit. A short spin-up takes pure noise to the initial condition; after that, **each jump is one physical time step**, one network evaluation per frame. Generating a sample and running a (smoothing) forecast become the same operation.

![Unified timeline](/assets/images/post_iclr/unified_timeline.png)
*Unified timeline: spin-up from noise to the initial condition (blue), then the solver time is the physical time (red), one frame per jump.*

### Results

On a Gaussian-process benchmark where the exact posterior is known, the four models give calibrated ensembles with a few network evaluations, and the teacher-free models are the most accurate of their families. On Gulf Stream sea surface height reconstruction from satellite altimetry (ensembles of 20 members):

| Method | RMSE ↓ | resolved scale $\lambda_x$ (°) ↓ | CRPS ↓ | spread/skill (→ 1) |
|---|---|---|---|---|
| 4DVarNet | 0.075 | 1.35 | – | – |
| Flow matching (20 Heun steps) | 0.059 | 1.12 | 0.030 | 0.82 |
| Pairwise CM | 0.062 | 1.12 | 0.033 | 0.88 |
| DynVarCM (1 jump per day) | **0.055** | 1.20 | **0.029** | 0.58 |

![SSH ensemble reconstruction](/assets/images/post_iclr/ssh_ensemble.png)
*Nine consecutive days over the Gulf Stream, Pairwise CM: observations, reference, ensemble mean, one member and ensemble spread. The spread follows the fronts and eddies, where the error is largest.*

On sea-ice concentration reconstructed from sparse SAR retrievals and a coarse passive-microwave product, DynVarCM is the best probabilistic model on all four scores, with a nearly flat rank histogram and a spread concentrated along the ice edge.

### Where this leads

This paper closes the loop started with 4DVarNet: the learned variational solver *is* a generative model, and its iterations can be read as physical time. The next step, **Physical Generator Matching** (in preparation), goes one step further: the generator itself becomes a physical stochastic dynamics (advection–diffusion, neural closure, transport noise), organised as a cascade of scales on nested HEALPix grids, with members that carry the non-Gaussian structures of the real system. More on the [blog page](/blog/).
