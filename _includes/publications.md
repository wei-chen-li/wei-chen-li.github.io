<h2 id="publications" class="publications-heading">Publications</h2>

<div class="publications">
<ol class="bibliography">

{% for link in site.data.publications.main %}

<li>
<div class="pub-row">
  <div class="col-sm-3 abbr{% unless link.image %} no-teaser{% endunless %}">
    {% if link.image %}
    <img src="{{ link.image }}" class="teaser img-fluid z-depth-1" style="width: 123px; height: 123px; max-width: none; object-fit: cover;" alt="{{ link.title | strip_html | escape }}" loading="lazy">
    {% endif %}
    {% if link.conference_short %}
    <abbr class="badge{% unless link.image %} badge-static{% endunless %}">{{ link.conference_short }}</abbr>
    {% endif %}
  </div>
  <div class="col-sm-9">
    <div class="title">{% assign title_url = link.doi | default: link.pdf %}{% if title_url %}<a href="{{ title_url | escape }}">{{ link.title }}</a>{% else %}{{ link.title }}{% endif %}</div>
    <div class="author">
      {%- for author in link.authors -%}
        {%- unless forloop.first %}, {% endunless -%}
        {%- assign author_url = site.data.authors[author] -%}
        {%- if author == site.title -%}
          <em>{{ author | escape }}</em>
        {%- elsif author_url -%}
          <a href="{{ author_url | escape }}">{{ author | escape }}</a>
        {%- else -%}
          {{ author | escape }}
        {%- endif -%}
      {%- endfor -%}
    </div>
    <div class="periodical"><em>{{ link.conference }}</em></div>
    <div class="links">
      {% if link.pdf %}
      <a href="{{ link.pdf }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">PDF</a>
      {% endif %}
      {% if link.code %}
      <a href="{{ link.code }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">Code</a>
      {% endif %}
      {% if link.page %}
      <a href="{{ link.page }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">Project Page</a>
      {% endif %}
      {% if link.bibtex %}
      <a href="{{ link.bibtex }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">BibTex</a>
      {% endif %}
      {% if link.notes %}
      <strong><i class="notes">{{ link.notes }}</i></strong>
      {% endif %}
      {% if link.video %}
      <a href="{{ link.video | escape }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">Video</a>
      {% endif %}
      {% if link.others %}
      {{ link.others }}
      {% endif %}
    </div>
  </div>
</div>
</li>
<br>

{% endfor %}

</ol>
</div>
