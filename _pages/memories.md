---
layout: page
title: memories
permalink: /memories/
description: Good moments from my time in Taiwan.
nav: true
nav_order: 4
---

<style>
  .memory-row { display: flex; flex-wrap: wrap; gap: 0.75rem; margin-bottom: 1rem; }
  .memory-row figure { margin: 0; flex: var(--ratio) 1 0; min-width: 0; }
  .memory-row img, .memory-row video { display: block; width: 100%; height: auto; border-radius: 6px; }
  .memory-row figcaption { font-size: 0.9rem; margin-top: 0.35rem; }
  @media (max-width: 576px) {
    .memory-row figure { flex: 1 1 40%; }
    .memory-row figure.wide { flex-basis: 100%; }
  }
  .memory-nav { display: flex; flex-wrap: wrap; gap: 0.5rem; }
  .memory-nav a { border: 1px solid var(--global-divider-color, #ccc); border-radius: 999px; padding: 0.25rem 0.8rem; font-size: 0.9rem; }
  .memory-section { margin-top: 2.5rem; padding-top: 1.5rem; border-top: 1px solid var(--global-divider-color, #ccc); scroll-margin-top: 4.5rem; }
</style>

<nav class="memory-nav" aria-label="Sections">
{% for s in site.data.memories.sections %}{% assign name = s.menu | default: s.title %}{% assign sid = s.id | default: name | slugify %}
  <a href="#{{ sid }}">{{ name | escape }}</a>{% endfor %}
</nav>

{% for s in site.data.memories.sections %}{% assign name = s.menu | default: s.title %}{% assign sid = s.id | default: name | slugify %}{% assign cell = 0 %}
<h2 id="{{ sid }}" class="memory-section">{{ s.title | escape }}</h2>
{% if s.intro %}<p>{{ s.intro | escape }}</p>{% endif %}
<div class="memory-row">
{% if s.video %}{% assign cell = 1 %}<figure class="wide" style="--ratio: 1.778"><video controls muted playsinline preload="{% if s.video_cover %}none{% else %}metadata{% endif %}" {% if s.video_cover %}poster="{{ s.video_cover | relative_url }}"{% endif %}><source src="{{ s.video | relative_url }}"></video><figcaption>{{ s.video_caption | escape }}</figcaption></figure>{% endif %}
{% for p in s.photos %}{% if p.image %}{% assign full = cell | modulo: 3 %}{% if cell > 0 and full == 0 %}</div><div class="memory-row">{% endif %}{% assign cell = cell | plus: 1 %}{% assign ratio = p.ratio | default: 1 %}
<figure {% if ratio > 1 %}class="wide"{% endif %} style="--ratio: {{ ratio }}"><img src="{{ p.image | relative_url }}" alt="{{ p.caption | escape }}" loading="lazy" style="aspect-ratio: auto {{ ratio }}"><figcaption>{{ p.caption | escape }}</figcaption></figure>
{% endif %}{% endfor %}
</div>
{% endfor %}

<script>
  // Fit each row to the real shape of the photos, including newly added ones.
  document.querySelectorAll(".memory-row img").forEach(function (img) {
    function fit() {
      if (!img.naturalWidth) return;
      var r = img.naturalWidth / img.naturalHeight;
      img.parentNode.style.setProperty("--ratio", r.toFixed(3));
      img.parentNode.classList.toggle("wide", r > 1);
    }
    if (img.complete) fit();
    img.addEventListener("load", fit);
  });
</script>
