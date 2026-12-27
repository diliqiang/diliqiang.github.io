---
layout: page
title: projects
permalink: /projects/
description: "Projects by Jean Rodolphe Diligent in power electronics, control and robotics."
nav: true
nav_order: 1
display_categories: [Power electronics, Robotics and intelligent control, Thermal design]
---

<style>
  .project-group { margin-top: 2.25rem; padding-bottom: 0.4rem; border-bottom: 1px solid var(--global-divider-color, #ccc); }
  .project-item { margin: 1.25rem 0 2rem; }
  .project-item h3 { margin-bottom: 0.5rem; font-size: 1.35rem; }
  .project-item dl { display: grid; grid-template-columns: 7rem 1fr; gap: 0.35rem 1rem; margin: 0 0 0.5rem; }
  .project-item dt { font-weight: 600; }
  .project-item dd { margin: 0; }
  @media (max-width: 576px) {
    .project-item dl { grid-template-columns: 1fr; gap: 0; }
    .project-item dd { margin-bottom: 0.5rem; }
  }
</style>

{% for category in page.display_categories %}
<h2 class="project-group" id="{{ category | slugify }}">{{ category }}</h2>
{% assign items = site.projects | where: "category", category | sort: "importance" %}
{% for project in items %}
<div class="project-item">
  <h3><a href="{{ project.url | relative_url }}">{{ project.title }}</a></h3>
  <dl>
    <dt>Goal</dt><dd>{{ project.goal }}</dd>
    <dt>What I did</dt><dd>{{ project.work }}</dd>
    {% if project.tools %}<dt>Tools</dt><dd>{{ project.tools }}</dd>{% endif %}
    <dt>Status</dt><dd>{{ project.status }}</dd>
  </dl>
</div>
{% endfor %}
{% endfor %}
