---
layout: default
title: Histoires
---

<section class="intro">
  <h1>Objets &amp; Mémoires</h1>
  <p>Chaque objet ancien ou d'occasion a un passé : qui l'a fabriqué, à quoi il servait, qui l'a possédé. Ici, on raconte ces histoires, à lire ou à écouter.</p>
</section>

<ul class="post-list">
{% for post in site.posts %}
  <li>
    <p class="meta">{{ post.date | date: "%d/%m/%Y" }}{% if post.epoque %} · {{ post.epoque }}{% endif %}{% if post.audio %} · 🎧 audio{% endif %}</p>
    <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
    <p>{{ post.resume | default: post.excerpt | strip_html | truncate: 180 }}</p>
  </li>
{% endfor %}
</ul>
