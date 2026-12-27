---
layout: page
title: blog
permalink: /blog/
description: "Notes on advanced power electronics by Jean Rodolphe Diligent (狄理強)."
nav: true
nav_order: 2
---

<style>
  .blog-tools[hidden] { display: none !important; }
  .blog-tools { display: flex; flex-wrap: wrap; gap: 0.5rem; align-items: center; margin: 1rem 0; }
  .blog-tools input { flex: 1 1 100%; padding: 0.5rem 0.75rem; border: 1px solid var(--global-divider-color, #ccc); border-radius: 6px; background: transparent; color: inherit; font: inherit; }
  .blog-filter { border: 1px solid var(--global-divider-color, #ccc); border-radius: 999px; padding: 0.3rem 0.85rem; font: inherit; font-size: 0.9rem; background: transparent; color: inherit; cursor: pointer; }
  .blog-filter[aria-pressed="true"] { background: var(--global-theme-color, #b509ac); border-color: var(--global-theme-color, #b509ac); color: var(--global-bg-color, #fff); }
  .blog-item { display: flex; gap: 1.25rem; padding: 1.25rem 0; border-bottom: 1px solid var(--global-divider-color, #ccc); }
  .blog-item[hidden] { display: none; }
  .blog-item > div { flex: 1 1 0; min-width: 0; }
  .blog-item img { width: 180px; height: 120px; object-fit: cover; border-radius: 6px; }
  .blog-item h3 { margin: 0 0 0.25rem; font-size: 1.35rem; }
  .blog-item p { margin: 0 0 0.4rem; }
  .blog-meta { font-size: 0.9rem; opacity: 0.8; }
  .blog-topics { margin-top: 2.5rem; }
  @media (max-width: 576px) { .blog-item { flex-direction: column-reverse; } .blog-item img { width: 100%; height: 180px; } }
</style>

{% assign blog = site.data.blog %}
<h2>{{ blog.heading | escape }}</h2>
<p>{{ blog.intro | escape }}</p>

{% if site.posts.size > 0 %}
<div class="blog-tools" id="blog-tools" hidden>
<input type="search" id="blog-search" placeholder="Search articles" aria-label="Search articles">
<button type="button" class="blog-filter" data-topic="" aria-pressed="true">All ({{ site.posts.size }})</button>
{% for t in blog.topics %}{% assign found = site.posts | where: "topic", t.name %}{% if found.size > 0 %}
<button type="button" class="blog-filter" data-topic="{{ t.name | escape }}" aria-pressed="false">{{ t.name | escape }} ({{ found.size }})</button>
{% endif %}{% endfor %}
</div>
<div id="blog-list">
{% for post in site.posts %}{% assign minutes = post.content | strip_html | number_of_words | divided_by: 180 | floor | plus: 1 %}
<article class="blog-item" data-topic="{{ post.topic | escape }}">
<div>
<h3><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h3>
<p class="blog-meta">{{ post.date | date: "%-d %B %Y" }} · {{ minutes }} min read{% if post.topic %} · {{ post.topic | escape }}{% endif %}</p>
<p>{{ post.description | escape }}</p>
</div>
{% if post.cover %}<img src="{{ post.cover | relative_url }}" alt="" loading="lazy">{% endif %}
</article>
{% endfor %}
</div>
<p id="blog-empty" role="status" hidden>No articles match. Try another word or topic.</p>
{% else %}
<p>The first article is coming soon.</p>
{% endif %}

<div class="blog-topics">
<h3>{% if site.posts.size > 0 %}Topics{% else %}Topics I plan to write about{% endif %}</h3>
<ul>
{% for t in blog.topics %}<li><strong>{{ t.name | escape }}:</strong> {{ t.details | escape }}</li>
{% endfor %}</ul>
</div>

<p>Follow new articles with the <a href="{{ '/feed.xml' | relative_url }}">RSS feed</a>.</p>

<script>
  (function () {
    var tools = document.getElementById("blog-tools");
    if (!tools) return;
    var search = document.getElementById("blog-search");
    var buttons = Array.from(tools.querySelectorAll(".blog-filter"));
    var items = Array.from(document.querySelectorAll(".blog-item"));
    var empty = document.getElementById("blog-empty");
    var topic = "";
    function update() {
      var words = search.value.trim().toLowerCase().split(/\s+/);
      var shown = 0;
      items.forEach(function (item) {
        var text = item.textContent.toLowerCase();
        var ok = (!topic || item.dataset.topic === topic) && words.every(function (w) { return text.includes(w); });
        item.hidden = !ok;
        if (ok) shown++;
      });
      empty.hidden = shown > 0;
      buttons.forEach(function (b) { b.setAttribute("aria-pressed", String(b.dataset.topic === topic)); });
    }
    buttons.forEach(function (b) { b.addEventListener("click", function () { topic = b.dataset.topic; update(); }); });
    search.addEventListener("input", update);
    tools.hidden = false;
  })();
</script>
