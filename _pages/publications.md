---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

* indicates equal contributions, † indicates corresponding author.

{% assign publications = site.publications | where: "show_on_publications", true | sort: "date" | reverse %}
{% for post in publications %}
  <div class="publication-entry">
    <h2><a href="{{ post.url }}">{{ post.title }}</a></h2>
    <p>Published in <i>{{ post.venue }}</i>, {{ post.date | date: "%Y" }}</p>
    {{ post.content }}
  </div>
{% endfor %}
