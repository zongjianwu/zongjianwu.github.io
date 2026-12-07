---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

* indicates equal contributions, † indicates corresponding author.

{% assign publications = site.publications | sort: "date" | reverse %}
{% for post in publications %}
  {% include archive-single.html %}
  {{ post.content }}
{% endfor %}
