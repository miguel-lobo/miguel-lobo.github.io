---
title: Research
permalink: /research/
# Streams and their papers (ids from _data/publications.yml), most recent first within each stream.
# Descriptions are neutral topic statements; TODO Miguel to revise.
streams:
  - name: Human judgment and the aggregation of estimates and forecasts
    description: >-
      The statistical distribution of errors in human judgment, and its
      implications for how estimates and forecasts from several judges should
      be combined.
    papers: [lobo-yao-2026]
  - name: Interpersonal affect in organizational networks
    description: >-
      How feelings toward colleagues shape who people choose to work with, and
      how relational affect relates to joint task performance.
    papers: [casciaro-etal-2022, casciaro-lobo-2015, casciaro-lobo-2008, casciaro-lobo-2005]
  - name: Sequential decision making in markets and operations
    description: >-
      Revenue management and pricing under uncertain demand, and trading,
      liquidity and portfolio liquidation in financial markets.
    papers: [brown-carlin-lobo-2010, devericourt-lobo-2009, carlin-lobo-viswanathan-2007, lobo-boyd-2003]
  - name: Convex optimization and applications in finance
    description: >-
      Second-order cone programming and its applications, and portfolio
      optimization with transaction costs and worst-case risk.
    papers: [lobo-fazel-boyd-2007, lobo-boyd-2000, lobo-2000-thesis, lobo-etal-1998]
---

# Research

{% for s in page.streams %}
## {{ s.name }}

{{ s.description }}

{% for pid in s.papers %}{% assign p = site.data.publications | where: "id", pid | first %}- {{ p.authors | join: ", " }} ({{ p.year }}). {{ p.title }}.{% if p.venue and p.venue != "" %} *{{ p.venue }}*.{% endif %}{% if p.doi %} [doi]({{ 'https://doi.org/' | append: p.doi }}){% endif %}
{% endfor %}
{% endfor %}

## Articles for INSEAD Knowledge

{% for a in site.data.writing %}- [{{ a.title }}]({{ a.url }}) ({{ a.authors | join: ", " }})
{% endfor %}
