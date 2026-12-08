{% assign articles = site.pages | where: "layout", "article" %}
{% assign writing = site.posts | concat: articles | sort: "date" | reverse %}
{% if writing.size > 0 %}
<h2 id="writing">Writing</h2>
<ul>
  {% for entry in writing %}
  <li><a href="{{ entry.url | relative_url }}">{{ entry.title | escape }}</a></li>
  {% endfor %}
</ul>
{% endif %}
