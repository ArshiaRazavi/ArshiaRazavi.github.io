---
title: "Projects"
permalink: /projects/
description: "Projects by Arshia Razavi: a C++ spiking neural network simulator, a self-hosted household finance app, and quantum computing hackathon projects in energy forecasting and optimization."
author_profile: true
---

These are personal and research projects outside my work at AltaML. Some of the code is private, and each card says where you can read more.

## Research & engineering

<div class="project-grid">

  <article class="project-card">
    <p class="project-card__kicker">M.Sc. research · paper in preparation</p>
    <h3 class="project-card__title">Spiking network simulator</h3>
    <p>A C++ re-implementation of the MATLAB model from my thesis: a recurrent network of Izhikevich neurons that learns memories through spike-timing-dependent plasticity.</p>
    <p>I validated it against the original thesis data before trusting it. Spike counts, active fraction and stabilization times all agree at 100 to 1,000 neurons, over 50 runs per size. It now runs the experiments for a paper I'm writing from the thesis.</p>
    <ul class="project-card__tags">
      <li>C++</li><li>CMake</li><li>MATLAB</li><li>Python</li><li>Computational neuroscience</li>
    </ul>
    <p class="project-card__links">
      <a href="/publication/2026-07-06-msc-thesis">Thesis</a>
      <span class="project-card__note">Code private until the paper is out</span>
    </p>
  </article>

  <article class="project-card">
    <p class="project-card__kicker">Personal project</p>
    <h3 class="project-card__title">PennyWise</h3>
    <p>A self-hosted household finance tracker. It imports the transaction exports banks provide and can also connect accounts through Plaid, syncing in the background every four hours.</p>
    <p>It's designed for security first:</p>
    <ul class="project-card__points">
      <li>Bank access tokens are encrypted with AES-256-GCM, and the keys are kept in the macOS Keychain.</li>
      <li>Passwords are hashed with scrypt, and Plaid credentials are used only in server code, so they never reach the browser.</li>
      <li>The database gets an encrypted backup every night.</li>
    </ul>
    <ul class="project-card__tags">
      <li>Next.js</li><li>TypeScript</li><li>SQLite</li><li>Drizzle</li><li>Plaid</li>
    </ul>
    <p class="project-card__links">
      <span class="project-card__note">Code private: it handles real bank data</span>
    </p>
  </article>

</div>

## Quantum computing hackathons

<div class="project-grid">

  <article class="project-card">
    <p class="project-card__kicker">GenQ 2025 · Winner, Calgary edition</p>
    <h3 class="project-card__title">GridSense: quantum reservoir load forecasting</h3>
    <p>Forecasts Ontario's electricity demand with a quantum reservoir computer. The load series drives a 5-qubit reservoir through a delay embedding and virtual nodes, and only a linear readout is trained.</p>
    <p>It ran on Qiskit Aer, with a pytket path to Quantinuum's H1-1E emulator. A Dash dashboard displays the forecasts.</p>
    <ul class="project-card__tags">
      <li>Qiskit</li><li>pytket</li><li>Python</li><li>Dash</li><li>Time series</li>
    </ul>
    <p class="project-card__links">
      <a href="/posts/genq-2025/">Write-up</a>
      <a href="https://github.com/sabahuddin-ahmad/energy-grid-stabilization-dashboard">Dashboard code</a>
    </p>
  </article>

  <article class="project-card">
    <p class="project-card__kicker">QAI Ventures hackathon 2024</p>
    <h3 class="project-card__title">Wind farm siting on a neutral-atom computer</h3>
    <p>Places wind turbines on a grid so they lose as little power as possible to each other's wakes. We posed the layout as a QUBO and solved it on Pasqal's neutral-atom platform.</p>
    <p>The atoms are positioned so that their Rydberg interactions encode the QUBO. An adiabatic pulse then finds good layouts, and sweeping the detuning sets how many turbines get placed.</p>
    <ul class="project-card__tags">
      <li>Pulser</li><li>Pasqal</li><li>QUBO</li><li>Python</li><li>Optimization</li>
    </ul>
    <p class="project-card__links">
      <a href="https://github.com/ArshiaRazavi/Hackaton_WindFarm_2024_QAIventure">Code on GitHub</a>
    </p>
  </article>

</div>
