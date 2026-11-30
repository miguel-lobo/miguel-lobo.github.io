---
title: Miguel Sousa Lobo
permalink: /
---
{% assign pr = site.data.profile %}

# {{ pr.name }}

{{ pr.title }}, {{ pr.affiliation }} ({{ pr.campus }})

<!-- TODO photo: <img src="{{ pr.photo | relative_url }}" alt="{{ pr.name }}"> -->

{{ pr.bio_long | markdownify }}

[Research]({{ '/research/' | relative_url }}) · [Publications]({{ '/publications/' | relative_url }}) · [Teaching]({{ '/teaching/' | relative_url }})

[{{ pr.email }}](mailto:{{ pr.email }}) · [INSEAD profile]({{ pr.links.insead }}) · [Google Scholar]({{ pr.links.google_scholar }})
