---
layout: page
permalink: /publications/
title: publications
description: Papers, conference and journal venues, and citation counts from Google Scholar.
nav: true
nav_order: 1
---

{% if site.data.citations.metadata.last_updated %}
Citation counts last checked on {{ site.data.citations.metadata.last_updated | date: "%-d %B %Y" }}. [Google Scholar profile](https://scholar.google.com/citations?user=bflnHKQAAAAJ&hl=en)
{% endif %}

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

</div>
