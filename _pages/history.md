---
title: "History"
permalink: /history/
layout: single
author_profile: true
---

<ul class="ticker-history">
{% for item in site.data.ticker %}
  <li><strong>{{ item.date | date: "%d.%m.%Y" }}</strong> – {{ item.text }}</li>
{% endfor %}
</ul>