---
title: "4DVarNet: learning variational data assimilation end to end"
usemath: true
comments: true
date: 2023-04-19 00:00:00 -0000
layout: single
classes: wide
author_profile: true
header:
  teaser: /assets/images/post_4dvarnet/ssh_obs_truth.png
---

## 4DVarNet-SSH: end-to-end learning of variational interpolation schemes for nadir and wide-swath satellite altimetry

**Paper published in** *Geoscientific Model Development* (2023) | [Full Paper](https://doi.org/10.5194/gmd-16-2119-2023) | [Code](https://github.com/maxbeauchamp/4dvarnet-starter) | [Data challenge](https://github.com/ocean-data-challenges/2020a_SSH_mapping_NATL60)

*First post of a series that goes from learned variational assimilation to physical generative AI: [the whole story is on the blog page](/blog/).*

---

### The problem: mapping the ocean surface from a few satellite tracks

Satellite altimeters measure sea surface height (SSH) only along narrow ground tracks. On a given day, most of the ocean is not observed at all, and the wide-swath SWOT mission only partly fills the gaps. Operational products interpolate these tracks with optimal interpolation (OI), which smooths out the ocean mesoscale: structures below roughly 100 km and 10 days are lost.

![Observations and ground truth](/assets/images/post_4dvarnet/ssh_obs_truth.png)
*Fifteen consecutive days over the Gulf Stream in a simulation experiment: top, the along-track observations available each day (blank: no data); bottom, the field we want to recover.*

### The idea: keep 4D-Var, learn its ingredients

Classical variational assimilation (4D-Var) writes the reconstruction as the minimum of a cost that balances fit to the observations and a prior on the state:

$$\mathbf{x}^\star = \arg\min_{\mathbf{x}} \; \mathcal{J}_\Phi(\mathbf{x}) = \|\mathbf{y}-\mathbf{H}_\Omega\,\mathbf{x}\|^2 + \lambda\,\|\mathbf{x}-\Phi(\mathbf{x})\|^2 .$$

In 4D-Var, the prior comes from a numerical model and the minimisation from a hand-designed optimiser. **4DVarNet** keeps this structure but learns both ingredients from data:

- **the prior** $\Phi$ is a neural network (a residual CNN of about 0.5 M parameters) that plays the role of the dynamical model;
- **the solver** $\Gamma$ is a convolutional LSTM that turns the gradient of the cost into an update,
  $$\mathbf{x}^{(k+1)} = \mathbf{x}^{(k)} - \Gamma\!\left(\nabla_{\mathbf{x}} \mathcal{J}_\Phi(\mathbf{x}^{(k)})\right),$$
  unrolled over a few iterations (five in the paper).

Both are trained together, end to end, so that the output of the unrolled minimisation matches the reference field. The observation operator $\mathbf{H}_\Omega$ stays explicit: nadir tracks, SWOT swaths or any other sampling enter through the data term, without changing the network.

![4DVarNet scheme](/assets/images/post_4dvarnet/4dvarnet_scheme.svg)
*4DVarNet: a variational cost with a learned prior, minimised by a learned gradient solver, trained end to end.*

### Results

The paper evaluates 4DVarNet in observing system simulation experiments built on the NATL60 ocean simulation, for an energetic region (Gulf Stream) and an open-ocean region (OSMOSIS), with nadir altimetry alone and with nadir plus SWOT:

- the reconstruction error drops by about **30 to 60 %** relative to the operational OI;
- with nadir plus SWOT, the maps resolve scales below about **70 km and 7 days**;
- the same framework gives ensembles for uncertainty quantification.

### What came next

4DVarNet became the backbone of several follow-up works: ensemble-based uncertainty for SSH, multiscale SST products from satellite observations, and sea-ice reconstruction. Two limits also set the direction of the next steps:

1. **the prior is a black box**: $\Phi$ reconstructs well, but its parameters have no physical meaning;
2. **the output is a single estimate**: uncertainty has to be added afterwards.

The next post replaces the black-box prior by a stochastic PDE whose parameters are physical and which samples the posterior: [4DVarNet-SPDE]({% post_url 2025-12-01-test %}).

### Reference

Beauchamp M., Febvre Q., Georgenthum H. and Fablet R. (2023). *4DVarNet-SSH: end-to-end learning of variational interpolation schemes for nadir and wide-swath satellite altimetry.* Geoscientific Model Development, 16, 2119–2147. [doi:10.5194/gmd-16-2119-2023](https://doi.org/10.5194/gmd-16-2119-2023)
