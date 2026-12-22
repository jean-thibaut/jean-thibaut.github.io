---
layout: single
permalink: /
title: "Geometry, gravity and gauge theories"
description: "Jean Thibaut, researcher in mathematical physics: Cartan geometry, gravitation, Lie algebroids and geometric gauge theories."
author_profile: true
---
I am an independent researcher in mathematical physics working at the intersection of differential geometry, gravitation and gauge theory. My research explores how gravitational dynamics, gauge interactions and symmetry-breaking mechanisms emerge from geometric and algebraic structures.

I obtained my PhD in Mathematical Physics in 2025 at Aix-Marseille Université, within the Geometry, Physics and Symmetries group of the [Centre de Physique Théorique (CPT)](https://www.cpt.univ-mrs.fr/) in Marseille.

<div class="jt-actions">
  <a class="jt-button jt-primary" href="{{ '/research/' | relative_url }}">Research programme</a>
  <a class="jt-button" href="{{ '/publications/' | relative_url }}">Publications</a>
  <a class="jt-button" href="{{ '/cv/' | relative_url }}">Curriculum vitae</a>
</div>

## Research directions

<div class="jt-directions">
  <a class="jt-direction" href="{{ '/research/#gravity' | relative_url }}"><span class="jt-kicker">01 · Gravitation</span><strong>Cartan geometry and gravitational dynamics</strong><span>Characteristic classes, moving geometries, curvature–torsion interactions and geometric origins of dynamical couplings.</span></a>
  <a class="jt-direction" href="{{ '/research/#gauge' | relative_url }}"><span class="jt-kicker">02 · Gauge theory</span><strong>Geometric gauge theories and symmetry breaking</strong><span>Generalized connections on Lie algebroids, Higgs sectors and the geometry of fundamental interactions.</span></a>
  <a class="jt-direction" href="{{ '/research/#higher' | relative_url }}"><span class="jt-kicker">03 · Mathematical structures</span><strong>Higher symmetries and foundations of field theory</strong><span>BRST/BV/BFV methods, Lie groupoids, algebroids and higher gauge structures.</span></a>
</div>

## Selected publications

{% assign selected = site.data.research_outputs | where: "status", "journal" %}
{% for item in selected %}
{% include jt-output.html item=item %}
{% endfor %}

[All publications and preprints]({{ '/publications/' | relative_url }})

## Recent news

<div class="jt-news">
{% for item in site.data.research_news limit:4 %}
  <div class="jt-news-item"><span class="jt-kicker">{{ item.date }}</span><div><strong><a href="{% if item.url contains '://' %}{{ item.url }}{% else %}{{ item.url | relative_url }}{% endif %}">{{ item.title }}</a></strong><p>{{ item.description }}</p></div></div>
{% endfor %}
</div>

## Scientific networks and contact

I am a member of the COST Actions [BridgeQG](https://www.cost.eu/actions/CA23130/) (WG1 and WG5), [THEORY-CHALLENGES](https://www.cost.eu/actions/CA22113/) (WG1 and WG2), and [COMETA](https://www.cost.eu/actions/CA22130/) (WG1). I also participated to the [CaLISTA](https://www.cost.eu/actions/CA21109/) and [CosmoVerse](https://www.cost.eu/actions/CA21136/) COST Actions. I welcome scientific discussions and collaborations across mathematical and theoretical physics, and am currently open to postdoctoral and other research opportunities.

[Email](mailto:{{ site.author.email }}) · [ORCID]({{ site.author.orcid }}) · [INSPIRE-HEP]({{ site.author.inspire }})
