---
title: "Leak Watch Daily"
permalink: /leak-watch/
layout: single
author_profile: true
toc: false
---

**Leak Watch Daily** tracks what ransomware and extortion groups are *claiming* on their leak sites, summarized once a day by sector. Each edition shows which sectors were named in the last 24 hours and which groups posted them — a quick read on where extortion pressure is landing right now.

**These are claims, not confirmed breaches.** A listing means a group posted that it holds an organization's data. Sometimes that's accurate, sometimes it's an old breach re-posted, sometimes a bluff. Victim names are withheld, and a claim becomes a confirmed breach only when the organization itself confirms it.
{: .notice--warning}

**How to read an edition.** Counts are of unique claims per sector for that day. The *Groups* column lists the actors behind them, most active first. Posts with no clear sector show as "Not Found" or "Other".

Data aggregated from [ransomware.live](https://www.ransomware.live/), used under its terms for non-commercial use with attribution.

## Editions

{% assign editions = site.leakwatch | sort: "date" | reverse %}
<ul>
{% for e in editions %}
  <li><a href="{{ e.url | relative_url }}">{{ e.title }}</a></li>
{% endfor %}
</ul>

