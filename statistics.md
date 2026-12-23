---
title: "Visitor statistics"
intro: "Aggregated statistics showing the reach of the CAIH Lab website."
permalink: /statistics/
---
{% assign analytics = site.data.site_analytics %}

<p class="statistics-privacy">These figures are collected using privacy-first Cloudflare Web Analytics. No personally identifiable visitor information is displayed.</p>

{% if analytics.updated %}
  <dl class="statistics-overview">
    <div><dt>Total visits</dt><dd>{{ analytics.visits }}</dd><small>Since {{ analytics.tracking_since }}</small></div>
    <div><dt>Page views</dt><dd>{{ analytics.page_views }}</dd><small>Since {{ analytics.tracking_since }}</small></div>
    <div><dt>Countries reached</dt><dd>{{ analytics.countries_reached }}</dd><small>Since {{ analytics.tracking_since }}</small></div>
  </dl>
{% else %}
  <p class="statistics-pending statistics-pending--initial"><strong>Initial statistics are being collected.</strong><br>Tracking began on {{ analytics.tracking_since }}. Aggregated figures will appear after the first authenticated update.</p>
{% endif %}

<section class="statistics-countries" aria-labelledby="countries-heading">
  <div class="statistics-heading-row">
    <h2 id="countries-heading">Visits by country</h2>
    {% if analytics.updated %}<p>Last updated: {{ analytics.updated }}</p>{% endif %}
  </div>

  {% if analytics.countries and analytics.countries != empty %}
  <ol class="country-statistics">
    {% for country in analytics.countries %}
    <li>
      <div class="country-statistics-label"><span>{{ country.name }}</span><strong>{{ country.visits }} {% if country.visits == 1 %}visit{% else %}visits{% endif %} · {{ country.percentage }}%</strong></div>
      <div class="country-statistics-track" aria-hidden="true"><span style="width: {{ country.percentage }}%"></span></div>
    </li>
    {% endfor %}
  </ol>
  <p class="small-text">All countries with recorded visits are shown. Bar lengths represent each country’s share of total visits.</p>
  {% else %}
  <p class="statistics-pending">Statistics are now being collected. Aggregated totals and the country breakdown will appear here after the first data update.</p>
  {% endif %}
</section>

<section class="statistics-about" aria-labelledby="statistics-about-heading">
  <h2 id="statistics-about-heading">About these statistics</h2>
  <p>Visit totals may differ from server logs or other analytics services. The public summary contains aggregated counts only and does not expose information about individual visitors.</p>
</section>
