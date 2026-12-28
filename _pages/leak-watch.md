---
title: "Leak Watch Daily"
permalink: /leak-watch/
layout: single
author_profile: true
toc: false
---

Daily digest of ransomware leak-site claims, grouped by sector. Claims as posted by actors; unverified. Data aggregated from [ransomware.live](https://www.ransomware.live/), used under its terms for non-commercial use with attribution.

{% assign editions = site.leakwatch | sort: "date" | reverse %}
<ul>
{% for e in editions %}
  <li><a href="{{ e.url | relative_url }}">{{ e.title }}</a></li>
{% endfor %}
</ul>
