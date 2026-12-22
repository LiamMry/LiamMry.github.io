---
title:  "Getting Your Guidance Weights Right in Diffusion and Flow-Matching Posterior Sampling - ICLR 2027"
description: "SIMCA calibrates the guidance weights of training-free diffusion and flow-matching posterior samplers in closed form, and cuts diffusion sampling from 1000 to 50 steps."
image: /assets/simca/social.jpg
mathjax: true
layout: project
project: projects/simca.html
permalink: /simca/
---

**Authors**: L. Moroy<sup>1</sup>, J.-F. Giovannelli<sup>2</sup>, Y. Altmann<sup>1</sup>, S. McLaughlin<sup>1</sup>, F. Champagnat<sup>3</sup>, G. Bourmaud<sup>2</sup>  
**Affiliations**: <sup>1</sup>Heriot-Watt University, <sup>2</sup>IMS (Univ. Bordeaux – CNRS – BINP), <sup>3</sup>ONERA

<div style="border: 1px solid rgba(74,144,217,0.35); border-radius: 8px; padding: 1rem 1.2rem; margin: 1.2rem 0; background: rgba(74,144,217,0.05);">
  <div style="font-size:0.8rem; font-weight:600; text-transform:uppercase; letter-spacing:0.07em; color:#4a90d9; margin-bottom:0.5rem;">Key contribution</div>
  <p style="margin:0 0 0.5rem;"><strong>SIMCA</strong> — a closed-form, offline calibration of the guidance weights in training-free posterior sampling: one 2×2 linear system per timestep, with no retraining and no hand-tuning.</p>
  <p style="margin:0 0 0.5rem;"><strong>20× fewer sampling steps</strong> — calibrated diffusion samplers go from 1000 to 50 steps with no significant loss in reconstruction quality.</p>
  <p style="margin:0; font-size:0.88rem; opacity:0.75;">ICLR 2027 · Diffusion and flow matching · FFHQ, ImageNet, CelebA and AFHQ-Cat · <a href="https://arxiv.org/abs/2610.03503">arXiv</a> · <a href="https://github.com/LiamMry/simca">Code</a></p>
</div>

### 🧠 Overview

Methods such as DPS steer a pretrained generative model towards a measurement with **guidance weights** that are usually tuned by hand. We show that choosing them is a **two-dimensional least-squares problem** at each timestep, which can be solved from a single minibatch of sampling trajectories. The fitted weights are also informative: at each timestep, they measure how much the measurement explains beyond the pretrained model, almost nothing at high noise and more and more as the image takes shape.
