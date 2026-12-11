---
layout: page
title: Publications
permalink: /publications/
---

<div class="row">
  <div class="col8">  

<h2 id="journal-articles">Journal Articles</h2>
<div role="list" aria-labelledby="journal-articles">
{% assign pubs = site.publications | sort: "year" | reverse -%}
{% for pub in pubs -%}
  {%- if pub.category == "journal" -%}
    {% include publication.html pub=pub %}
  {%- endif -%}
{%- endfor %}
</div>

<h2 id="conference-articles">Conference Articles</h2>
<div role="list" aria-labelledby="conference-articles">
{% for pub in pubs -%}
  {%- if pub.category == "conference" -%}
    {% include publication.html pub=pub %}
  {%- endif -%}
{%- endfor %}
</div>

<h2 id="workshop-and-poster-articles">Workshop and Poster Articles</h2>
<div role="list" aria-labelledby="workshop-and-poster-articles">
{% for pub in pubs -%}
  {%- if pub.category == "poster" or pub.category == "workshop" -%}
    {% include publication.html pub=pub %}
  {%- endif -%}
{%- endfor %}
</div>

<h2 id="patents">Patents</h2>
<div role="list" aria-labelledby="patents">
{% for pub in pubs -%}
  {%- if pub.category == "patent" -%}
    {% include publication.html pub=pub %}
  {% endif -%}
{%- endfor %}
</div>

<h2 id="theses">Theses</h2>
<div role="list" aria-labelledby="theses">
{% for pub in pubs -%}
  {%- if pub.category == "thesis" -%}
    {% include publication.html pub=pub %}
  {%- endif -%}
{%- endfor %}
</div>

<h2 id="other">Other</h2>
<div role="list" aria-labelledby="other">
{% for pub in pubs -%}
  {%- if pub.category == "other" -%}
    {% include publication.html pub=pub %}
  {%- endif -%}
{%- endfor %}
</div>

  </div>
  <div class="col4">
    <h2>About this list</h2>
    <p>This page lists all publications by Stefan Bischof, grouped by type. For more information, see the <a href="/">homepage</a>.</p>
  </div>
</div>
