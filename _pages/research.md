---
layout: page
title: Research
permalink: /research/
nav: true
nav_order: 1
_styles: >
  .research {
    margin-top: 1.25rem;
  }
  .research .card {
    border: 1px solid var(--global-divider-color);
    box-shadow: none;
    margin-bottom: 1.5rem;
  }
  .research .card-title {
    font-size: 1.4rem;
    margin-bottom: 0.75rem;
  }
  .research .card .card-body .card-text {
    color: var(--global-text-color);
    font-size: 1rem;
    font-weight: 300;
  }
  .research .intro {
    display: flex;
    flex-wrap: wrap;
    align-items: flex-start;
    gap: 0 1.5rem;
  }
  .research .intro .card-text {
    flex: 1 1 320px;
  }
  .research .intro figure {
    flex: 1 1 300px;
    margin: 0.25rem 0 1rem;
  }
  .research .intro .caption {
    color: var(--global-text-color-light);
    font-size: 0.8rem;
    line-height: 1.4;
    margin: 0.5rem 0 0;
    text-align: left;
  }
  .research .papers-label {
    font-weight: 500;
    margin-bottom: 0.25rem;
  }
  @counter-style bracketed {
    system: extends decimal;
    prefix: "[";
    suffix: "] ";
  }
  .research ol {
    list-style: bracketed;
    margin-bottom: 0;
    padding-left: 1.75rem;
  }
  .research li {
    margin-bottom: 0.25rem;
  }
  .research .cite {
    white-space: nowrap;
  }
  .research .venue {
    color: var(--global-text-color-light);
    white-space: nowrap;
  }
  .research .venue em {
    color: inherit;
  }
---

<!-- One card per research direction. To add a figure, put it in assets/img/ and use figure.liquid as in about.md. -->
<div class="research">
  <div class="card" id="wavefield-simulation">
    <div class="card-body">
      <h2 class="card-title">Machine-learned seismic wavefield modeling and inversion</h2>
      <div class="intro">
        <p class="card-text">Simulating seismic waves is central to imaging subsurface structure and understanding earthquakes, but its computational cost remains a bottleneck. This is especially true for full waveform inversion, which requires many forward simulations. I develop machine learning surrogates, such as neural operators and transformers, that solve the seismic wave equation orders of magnitude faster than conventional solvers. I use automatic differentiation to invert seismic data for velocity models, as an alternative to adjoint-state methods&nbsp;<span class="cite">[<a href="https://doi.org/10.1029/2025JB031624" title="Ambient Noise Full Waveform Inversion With Neural Operators">2</a>, <a href="https://doi.org/10.1093/gji/ggae342" title="Deep Neural Helmholtz Operators for 3-D Elastic Wave Propagation and Inversion">3</a>]</span>. I also work on making these surrogates memory-efficient&nbsp;<span class="cite">[<a href="https://doi.org/10.1093/gji/ggae342" title="Deep Neural Helmholtz Operators for 3-D Elastic Wave Propagation and Inversion">3</a>]</span> and consistent with physical laws such as source-receiver reciprocity&nbsp;<span class="cite">[<a href="https://doi.org/10.1785/0220260082" title="Enforcing Reciprocity in Operator Learning for Seismic Wave Propagation">1</a>]</span>.</p>
        {% include figure.liquid path="assets/img/research_wavefield.jpg" class="rounded" sizes="(min-width: 768px) 420px, 95vw" zoomable=true alt="Illustration of a seismic wavefield spreading from a surface source through a sedimentary basin and blending into a neural network" caption="Illustration: seismic waves from a source (star) spread through sedimentary basins (orange) and are recorded by receivers (triangles). A neural surrogate (right) learns to simulate them." %}
      </div>
      <p class="papers-label">Related papers</p>
      <ol>
        <li><a href="https://doi.org/10.1785/0220260082">Enforcing Reciprocity in Operator Learning for Seismic Wave Propagation</a> <span class="venue">(<em>SRL</em>, 2026)</span></li>
        <li><a href="https://doi.org/10.1029/2025JB031624">Ambient Noise Full Waveform Inversion With Neural Operators</a> <span class="venue">(<em>JGR Solid Earth</em>, 2025)</span></li>
        <li><a href="https://doi.org/10.1093/gji/ggae342">Deep Neural Helmholtz Operators for 3-D Elastic Wave Propagation and Inversion</a> <span class="venue">(<em>GJI</em>, 2024)</span></li>
      </ol>
    </div>
  </div>
  <div class="card" id="uncertainty-quantification">
    <div class="card-body">
      <h2 class="card-title">Learned generative priors and posterior sampling</h2>
      <div class="intro">
        <p class="card-text">Full waveform inversion is ill-posed and highly nonlinear, so its results depend strongly on prior assumptions about the subsurface. Conventional hand-crafted priors, such as smoothness, cannot fully capture geological complexity. Instead, I use flow matching to learn generative priors from datasets of velocity models&nbsp;<span class="cite">[1]</span>. Sampling the resulting Bayesian posterior yields models that both fit the seismic data and remain geologically plausible. The spread of these samples quantifies the uncertainty in the inversion.</p>
        {% include figure.liquid path="assets/img/research_prior.png" class="rounded" sizes="(min-width: 768px) 420px, 95vw" zoomable=true alt="Illustration of a neural network and seismic waveforms guiding random noise toward three layered velocity models, whose spread forms an uncertainty map" caption="Illustration: a learned prior (network) and seismic data (waveforms) guide random noise (left) toward plausible velocity models (middle). Their spread quantifies the uncertainty (right)." %}
      </div>
      <p class="papers-label">Related papers</p>
      <ol>
        <li>Data-Learned Priors via Flow Matching for Posterior Sampling in Full Waveform Inversion <span class="venue">(in preparation)</span></li>
      </ol>
    </div>
  </div>
  <div class="card" id="los-angeles-basin">
    <div class="card-body">
      <h2 class="card-title">Imaging urban basins for earthquake hazard assessment</h2>
      <div class="intro">
        <p class="card-text">The sedimentary basins beneath and north of Los Angeles can channel and amplify seismic waves from earthquakes on the San Andreas Fault. Knowing their geometry and seismic velocity is therefore important for predicting ground shaking. I image these basins by applying seismic interferometry to data from dense, temporary nodal arrays. Autocorrelations of ambient noise and distant earthquakes provide reflection images of basin shape and depth&nbsp;<span class="cite">[<a href="https://doi.org/10.1785/0220240140" title="Imaging the Northern Los Angeles Basins with Autocorrelations">2</a>]</span>. Full waveform inversion of ambient noise cross-correlations, accelerated by neural operators, recovers the velocity structure&nbsp;<span class="cite">[<a href="https://doi.org/10.1029/2025JB031624" title="Ambient Noise Full Waveform Inversion With Neural Operators">1</a>]</span>.</p>
        {% include figure.liquid path="assets/img/research_basin.jpg" class="rounded" sizes="(min-width: 768px) 420px, 95vw" zoomable=true alt="Illustration of seismic waves from an earthquake on a fault traveling through sedimentary basins toward a city, with a dense line of sensors at the surface" caption="Illustration: sedimentary basins (orange) can channel and amplify seismic waves from an earthquake (star) on a fault (dashed line), increasing and prolonging ground shaking in the city. Dense nodal arrays (triangles) are used to image the basins." %}
      </div>
      <p class="papers-label">Related papers</p>
      <ol>
        <li><a href="https://doi.org/10.1029/2025JB031624">Ambient Noise Full Waveform Inversion With Neural Operators</a> <span class="venue">(<em>JGR Solid Earth</em>, 2025)</span></li>
        <li><a href="https://doi.org/10.1785/0220240140">Imaging the Northern Los Angeles Basins with Autocorrelations</a> <span class="venue">(<em>SRL</em>, 2024)</span></li>
      </ol>
    </div>
  </div>
</div>
