---
title: Publications
permalink: /publications/
groups:
  - { type: journal,       label: Journal articles }
  - { type: magazine,      label: Practitioner articles }
  - { type: proceedings,   label: Conference proceedings }
  - { type: working-paper, label: Working papers }
  - { type: manuscript,    label: Manuscripts }
  - { type: thesis,        label: Dissertation }
  - { type: software,      label: Software and tutorials }
---
{% assign me = "Lobo, M. S." %}
{% assign me_bold = "**Lobo, M. S.**" %}

# Publications

[Google Scholar]({{ site.data.profile.links.google_scholar }}) · [BibTeX]({{ '/assets/files/publications.bib' | relative_url }})

{% for g in page.groups %}{% assign items = site.data.publications | where: "type", g.type | sort: "year" | reverse %}{% if items.size > 0 %}
## {{ g.label }}

{% for p in items %}- {{ p.authors | join: ", " | replace: me, me_bold }} ({{ p.year }}). {{ p.title }}.{% if p.venue and p.venue != "" %} *{{ p.venue }}*{% if p.volume %}, {{ p.volume }}{% if p.issue %}({{ p.issue }}){% endif %}{% endif %}{% if p.pages %}, {{ p.pages }}{% endif %}.{% endif %}{% if p.doi %} [doi:{{ p.doi }}](https://doi.org/{{ p.doi }}){% elsif p.url and p.url != "" %} [link]({{ p.url }}){% endif %}
{% endfor %}
{% endif %}{% endfor %}
