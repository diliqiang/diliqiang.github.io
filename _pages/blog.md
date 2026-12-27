---
layout: page
title: blog
permalink: /blog/
description: "Notes on advanced power electronics by Jean Rodolphe Diligent (狄理強)."
nav: true
nav_order: 2
---

<style>
  .blog-item { margin: 1.25rem 0 1.75rem; }
  .blog-item h3 { margin-bottom: 0.25rem; font-size: 1.35rem; }
  .blog-date { font-size: 0.9rem; opacity: 0.75; margin-bottom: 0.25rem; }
</style>

## Advanced Power Electronics

This is where I will share what I learn about power converters, their control and where they are used.

### Articles

{% if site.posts.size > 0 %}
{% for post in site.posts %}
<div class="blog-item">
  <h3><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h3>
  <p class="blog-date">{{ post.date | date: "%-d %B %Y" }}</p>
  <p>{{ post.description }}</p>
</div>
{% endfor %}
{% else %}
The first article is coming soon.
{% endif %}

### Topics I plan to write about

- **Power semiconductors:** SiC and GaN devices, design rules and cooling
- **Electric vehicles (EV):** charging technology and powertrain efficiency
- **Data centers:** solid-state transformers for AI data centers
- **Smart grid integration:** grid-following and grid-forming control
- **Renewable energy:** connecting solar and other sources to the grid
- **Power converters:** flyback converters, three-level inverters and high-density design
