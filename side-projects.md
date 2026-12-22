---
title: "Side Projects"
permalink: "/side-projects/"
layout: page
---

Outside of my academic research, I like applying generative modelling to other domains. Here are some of my side projects.

<div style="border:1px solid rgba(128,128,128,0.22);border-radius:8px;padding:1rem 1.2rem;margin:1.1em 0 1.5em">
  <div style="display:flex;align-items:baseline;gap:10px;flex-wrap:wrap;margin-bottom:0.4em">
    <span style="font-weight:600">Diffusion Models for Implied Volatility Surfaces</span>
    <a href="https://github.com/LiamMry/iv-surface-diffusion" target="_blank" style="font-size:0.85em">GitHub ↗</a>
  </div>
  <div style="font-size:0.9em;opacity:0.8;text-align:justify">
    A score-based diffusion model (VP-SDE, UNet with attention) trained on 3,500 daily SPY option surfaces (2010–2023) to generate realistic implied volatility surfaces from noise. Without any explicit no-arbitrage constraint, the generated surfaces learn financial consistency directly from data: calendar-spread and butterfly-spread violation rates approach the market baseline. Includes unconditional and conditional sampling pipelines and a comparison of ODE/SDE samplers (Euler, Heun, DPM-Solver) — the same sampler trade-offs explored in the demos on the home page, applied to quantitative finance.
  </div>
  <div style="margin-top:0.6em;display:flex;gap:6px;flex-wrap:wrap">
    <span style="font-size:0.75em;padding:2px 8px;border:1px solid rgba(128,128,128,0.3);border-radius:10px;opacity:0.7">Python</span>
    <span style="font-size:0.75em;padding:2px 8px;border:1px solid rgba(128,128,128,0.3);border-radius:10px;opacity:0.7">PyTorch</span>
    <span style="font-size:0.75em;padding:2px 8px;border:1px solid rgba(128,128,128,0.3);border-radius:10px;opacity:0.7">Score-based diffusion</span>
    <span style="font-size:0.75em;padding:2px 8px;border:1px solid rgba(128,128,128,0.3);border-radius:10px;opacity:0.7">Quantitative finance</span>
  </div>
</div>

<div style="border:1px solid rgba(128,128,128,0.22);border-radius:8px;padding:1rem 1.2rem;margin:1.1em 0 1.5em">
  <div style="display:flex;align-items:baseline;gap:10px;flex-wrap:wrap;margin-bottom:0.4em">
    <span style="font-weight:600">BasecodeDiffusion — A Base Code for Score-Based Diffusion Projects</span>
    <a href="https://github.com/LiamMry/BasecodeDiffusion" target="_blank" style="font-size:0.85em">GitHub ↗</a>
  </div>
  <div style="font-size:0.9em;opacity:0.8;text-align:justify">
    A base code for starting new score-based diffusion projects, built from first principles around three cleanly separated parts: the forward noising process (VP and VE SDEs), the score network (a time-conditioned U-Net for 1D signals, 2D images or 3D volumes) and the reverse-time samplers (Euler-Maruyama and DDPM-style ancestral sampling). Models are trained with denoising score matching and an EMA of the weights. Registries for SDEs, samplers, conditioning methods, measurement operators and noise models let a new project add components without touching the core; everything is selected from YAML configs. Includes Diffusion Posterior Sampling (DPS) for inverse problems, with Gaussian and Poisson noise models.
  </div>
  <div style="margin-top:0.6em;display:flex;gap:6px;flex-wrap:wrap">
    <span style="font-size:0.75em;padding:2px 8px;border:1px solid rgba(128,128,128,0.3);border-radius:10px;opacity:0.7">Python</span>
    <span style="font-size:0.75em;padding:2px 8px;border:1px solid rgba(128,128,128,0.3);border-radius:10px;opacity:0.7">PyTorch</span>
    <span style="font-size:0.75em;padding:2px 8px;border:1px solid rgba(128,128,128,0.3);border-radius:10px;opacity:0.7">Score-based diffusion</span>
    <span style="font-size:0.75em;padding:2px 8px;border:1px solid rgba(128,128,128,0.3);border-radius:10px;opacity:0.7">Inverse problems</span>
  </div>
</div>

<div style="border:1px solid rgba(128,128,128,0.22);border-radius:8px;padding:1rem 1.2rem;margin:1.1em 0 1.5em">
  <div style="display:flex;align-items:baseline;gap:10px;flex-wrap:wrap;margin-bottom:0.4em">
    <span style="font-weight:600">Simple RAG system</span>
    <a href="https://github.com/LiamMry/Scientific-RAG-system" target="_blank" style="font-size:0.85em">GitHub ↗</a>
  </div>
  <div style="font-size:0.9em;opacity:0.8;text-align:justify">
    A local, fully self-hosted Retrieval-Augmented Generation pipeline for querying arXiv papers, with no paid API required. Papers are downloaded from arXiv, parsed to structured TEI/JSON via GROBID, cleaned into title/authors/abstract/section records, and split into overlapping word-bounded chunks. Chunks are embedded with Sentence Transformers and indexed in ChromaDB for retrieval, and a local LLM served through Ollama generates answers grounded in the retrieved passages — the whole pipeline runs incrementally and entirely on-machine.
  </div>
  <div style="margin-top:0.6em;display:flex;gap:6px;flex-wrap:wrap">
    <span style="font-size:0.75em;padding:2px 8px;border:1px solid rgba(128,128,128,0.3);border-radius:10px;opacity:0.7">Python</span>
    <span style="font-size:0.75em;padding:2px 8px;border:1px solid rgba(128,128,128,0.3);border-radius:10px;opacity:0.7">RAG</span>
    <span style="font-size:0.75em;padding:2px 8px;border:1px solid rgba(128,128,128,0.3);border-radius:10px;opacity:0.7">ChromaDB</span>
    <span style="font-size:0.75em;padding:2px 8px;border:1px solid rgba(128,128,128,0.3);border-radius:10px;opacity:0.7">Local LLM (Ollama)</span>
  </div>
</div>
