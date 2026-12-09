---
layout: default
title: Catalogue
permalink: /catalogue/
---

# Catalogue

Quelques objets disponibles. Chacun renvoie, quand elle existe, à son histoire.

<ul class="catalogue">
{% for objet in site.data.catalogue %}
  <li id="{{ objet.id }}">
    {% if objet.image %}<img src="{{ objet.image | relative_url }}" alt="{{ objet.nom }}">{% endif %}
    <h2>{{ objet.nom }}</h2>
    <p class="meta">{{ objet.epoque }} · {{ objet.etat }}{% if objet.prix %} · {{ objet.prix }}{% endif %}</p>
    <p>{{ objet.description }}</p>
    {% if objet.histoire %}<p><a href="{{ objet.histoire | relative_url }}">Lire son histoire →</a></p>{% endif %}
  </li>
{% endfor %}
</ul>
