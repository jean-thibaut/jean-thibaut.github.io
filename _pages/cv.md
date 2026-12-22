---
layout: single
permalink: /cv/
title: "Curriculum vitae"
description: "Academic background, research contributions and scientific activities of Jean Thibaut."
author_profile: true
redirect_from:
  - /resume
---
**Jean Thibaut, PhD — Mathematical Physics**

{% assign cv_file = site.static_files | where: "path", "/files/CV_Jean_Thibaut_EN.pdf" | first %}
{% if cv_file %}
<div class="jt-actions"><a class="jt-button jt-primary" href="{{ cv_file.path | relative_url }}">Download academic CV (English, PDF)</a></div>
{% else %}
For a full academic CV, please [contact me by email](mailto:{{ site.author.email }}).
{% endif %}

## Education and research background

**PhD in Mathematical Physics, 2025**  
Aix-Marseille Université — Centre de Physique Théorique (CPT), Marseille, France.  
Geometry, Physics and Symmetries group.

Thesis: *Cartan geometry, characteristic classes, Lie algebroids: Applications to gravity and the BRST formalism*. [Full thesis (HAL)](https://hal.science/tel-05434467v1).

## Research interests

Cartan geometry, gravitation, characteristic classes, geometric gauge theories, Lie algebroids and groupoids, generalized connections, symmetry breaking, BRST/BV and higher gauge structures. See my [research programme]({{ '/research/' | relative_url }}).

## Selected journal publications

{% assign journal = site.data.research_outputs | where: "status", "journal" %}
{% for item in journal %}
- [{{ item.title }}]({{ item.doi }}). {{ item.authors }}. *{{ item.reference }}*.
{% endfor %}

[Full publication list]({{ '/publications/' | relative_url }})

## Scientific activities

Research seminars in France, Germany and Estonia, and conference presentations in Strasbourg and Göttingen. See [talks]({{ '/talks/' | relative_url }}) and [scientific activities]({{ '/events/' | relative_url }}) for details.

## Research networks

I am a member of the COST Actions [BridgeQG](https://www.cost.eu/actions/CA23130/) (WG1 and WG5), [THEORY-CHALLENGES](https://www.cost.eu/actions/CA22113/) (WG1 and WG2), and [COMETA](https://www.cost.eu/actions/CA22130/) (WG1). I was previously a member of [CaLISTA](https://www.cost.eu/actions/CA21109/) and [CosmoVerse](https://www.cost.eu/actions/CA21136/). I welcome scientific discussions and collaborations across mathematical and theoretical physics, and am currently open to postdoctoral and other research opportunities.

<!-- - [CaLISTA (CA21109)](https://www.cost.eu/actions/CA21109/)
- [BridgeQG (CA23130)](https://www.cost.eu/actions/CA23130/)
- [CosmoVerse (CA21136)](https://www.cost.eu/actions/CA21136/) -->

## Academic profiles

[ORCID]({{ site.author.orcid }}) · [INSPIRE-HEP]({{ site.author.inspire }}) · [ResearchGate]({{ site.author.researchgate }})
