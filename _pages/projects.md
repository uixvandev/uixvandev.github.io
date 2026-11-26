---
layout: default
title: "Projects"
permalink: /projects/
---

<main id="main" class="home" role="main">
<div class="home__content">
<section class="card">

<h1 class="hero__name">PROJECTS</h1>

<p class="hint">Things I have built and designed, and what I am exploring through each of them.</p>

<div class="project-grid project-grid--three">
{% assign projects = site.portfolio | sort: "order" %}
{% for project in projects %}
{% include project-card.html project=project %}
{% endfor %}
</div>

</section>
</div>
</main>
