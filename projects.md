---
layout: default
title: All Projects
permalink: /projects/
---

<section class="projects-hero">
  <div class="container">
    <h1 class="projects-page-title">All Projects</h1>
    <p class="projects-page-subtitle">
      Games and interactive experiences built with Unity and C#.
    </p>
    <span class="projects-count">2 Projects</span>
  </div>
</section>

<hr class="section-divider">

<section class="projects-page-section">

  <div class="filter-bar animate-in">
    <span class="filter-label">Filter</span>
    <button class="filter-chip active" data-filter="all">All <span class="chip-count">2</span></button>
    <button class="filter-chip" data-filter="game-jam">Game Jam <span class="chip-count">1</span></button>
    <button class="filter-chip" data-filter="experimental">Experimental <span class="chip-count">1</span></button>
    <button class="filter-chip" data-filter="unity">Unity <span class="chip-count">2</span></button>
  </div>

  <div class="projects-grid">

    <div class="project-tile animate-in" data-tags="unity game-jam">
      <div class="tile-header">
        <h3 class="tile-title">INTERVENE &mdash; An Original 2D RPG Demo</h3>
        <span class="tile-badge">Featured</span>
      </div>
      <p class="tile-description">
        A narrative-driven 2D RPG prototype built for the 20 Second Game Jam.
        Explores themes of moral choice and timing, forcing players to make
        difficult decisions under extreme time pressure.
      </p>
      <div class="tile-tags">
        <span class="tile-tag">Unity</span>
        <span class="tile-tag">C#</span>
        <span class="tile-tag">Game Jam</span>
        <span class="tile-tag">PC</span>
        <span class="tile-tag">Dec 2025</span>
      </div>
      <div class="tile-footer">
        <!-- TODO: update to the specific INTERVENE Itch.io page URL -->
        <a href="{{ site.itch }}" class="btn btn-primary btn-small" target="_blank" rel="noopener">Play on Itch.io</a>
        <!-- TODO: update to the specific INTERVENE GitHub repo URL -->
        <a href="{{ site.github }}" class="btn btn-outline btn-small" target="_blank" rel="noopener">View Source</a>
      </div>
    </div>

    <div class="project-tile animate-in" data-tags="unity experimental">
      <div class="tile-header">
        <h3 class="tile-title">Spaceship Shooter</h3>
        <span class="tile-badge">Project</span>
      </div>
      <!-- TODO: replace with the actual Spaceship Shooter description -->
      <p class="tile-description"></p>
      <div class="tile-tags">
        <span class="tile-tag">Unity</span>
        <span class="tile-tag">C#</span>
        <span class="tile-tag">Experimental</span>
        <span class="tile-tag">PC</span>
      </div>
      <div class="tile-footer">
        <!-- TODO: update to the specific Spaceship Shooter Itch.io page URL -->
        <a href="{{ site.itch }}" class="btn btn-primary btn-small" target="_blank" rel="noopener">Play on Itch.io</a>
        <!-- TODO: update to the specific Spaceship Shooter GitHub repo URL -->
        <a href="{{ site.github }}" class="btn btn-outline btn-small" target="_blank" rel="noopener">View Source</a>
      </div>
    </div>

  </div>
</section>
