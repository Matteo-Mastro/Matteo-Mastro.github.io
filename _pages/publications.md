---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% include base_path %}

You can also find my articles on {% if site.author.googlescholar %}[Google Scholar]({{ site.author.googlescholar }}), {% endif %}[ResearchGate]({{ site.author.researchgate }}) and [ORCID]({{ site.author.orcid }}).

{% for category in site.publication_category %}
  {% assign title_shown = false %}
  {% assign pubs = site.publications | sort: "date" | reverse %}
  {% for post in pubs %}
    {% if post.category != category[0] %}{% continue %}{% endif %}
    {% unless title_shown %}
<h2>{{ category[1].title }}</h2>
      {% assign title_shown = true %}
    {% endunless %}
<div class="list__item">
  <article class="archive__item pub__item">
    <h3 class="archive__item-title"><a href="{{ base_path }}{{ post.url }}" rel="permalink">{{ post.title }}</a></h3>
    <p class="pub__meta">{{ post.authors }}{% if post.venue %} &middot; <i>{{ post.venue }}</i>{% endif %}{% if post.venue != 'In preparation' %} ({{ post.date | date: "%Y" }}){% endif %}{% if post.doi %} &middot; DOI: <a href="https://doi.org/{{ post.doi }}">{{ post.doi }}</a>{% endif %}</p>
    {% include publication-links.html pub=post %}
  </article>
</div>
  {% endfor %}
{% endfor %}
