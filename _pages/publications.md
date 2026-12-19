---
layout: single
permalink: /publications/
title: Publications
description: "Journal articles, preprints and doctoral thesis by Jean Thibaut in mathematical physics and gravitational gauge theory."
author_profile: true
redirect_from:
  - /preprints/
---
My work is available through [INSPIRE-HEP]({{ site.author.inspire }}) and [ORCID]({{ site.author.orcid }}). The lists below distinguish journal publications from preprints and my doctoral thesis.

## Peer-reviewed journal articles

{% assign journal = site.data.research_outputs | where: "status", "journal" %}
{% for item in journal %}{% include jt-output.html item=item %}{% endfor %}

## Preprints

{% assign preprints = site.data.research_outputs | where: "status", "preprint" %}
{% for item in preprints %}{% include jt-output.html item=item %}{% endfor %}

## Doctoral thesis

{% assign theses = site.data.research_outputs | where: "status", "thesis" %}
{% for item in theses %}{% include jt-output.html item=item %}{% endfor %}
