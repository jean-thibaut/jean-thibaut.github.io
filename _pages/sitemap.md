---
layout: single
title: Sitemap
permalink: /sitemap/
author_profile: true
---
## Main pages

- [Home]({{ '/' | relative_url }})
- [Research]({{ '/research/' | relative_url }})
- [Publications]({{ '/publications/' | relative_url }})
- [Talks]({{ '/talks/' | relative_url }})
- [Curriculum vitae]({{ '/cv/' | relative_url }})
- [Scientific activities]({{ '/events/' | relative_url }})

## Research outputs

{% for item in site.data.research_outputs %}
- [{{ item.title }}]({{ item.url | relative_url }})
{% endfor %}

[XML sitemap]({{ '/sitemap.xml' | relative_url }})
