---
layout: page
title: projects
permalink: /projects/
description: Some cool stuffs!
nav: true
nav_order: 3
---

{% include bib_search.liquid %}

<div class="publications project-list">
  {% bibliography --file projects --template project_bib %}
</div>
