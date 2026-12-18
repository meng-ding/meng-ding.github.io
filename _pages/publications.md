---
layout: barron
permalink: /publications/
title: Publications
years: [2027, 2026, 2025, 2024]
venue_tags: true
venue_year: true
redirect_from:
  - /publications.html
---

<!-- Publications Section -->
<table class="section-table section-table--spaced">
  <tbody>
    <tr>
      <td class="section-cell">
        <h2>Publications</h2>
        <div class="pub-filters">
          <button type="button" class="section-chip is-active" data-filter="all">All</button>
          {%- for t in site.data.topics %}
          <button type="button" class="section-chip" data-filter="{{ t.key | escape }}">{{ t.key | escape }}</button>
          {%- endfor %}
          {%- for tag in site.data.tags %}
          <button type="button" class="section-chip" data-filter="{{ tag | escape }}">{{ tag | escape }}</button>
          {%- endfor %}
        </div>
        <p class="pub-legend">* indicates equal contribution, &dagger; indicates corresponding author, and <u>underlined</u> names indicate students I (co-)supervised.</p>

        <div class="pub-list">
        <h3 class="section-year">Preprints</h3>
        {% bibliography -f {{ site.scholar.bibliography }} -q @*[manuscript=true] %}
        {%- for y in page.years %}
        <h3 class="section-year">{{ y }}</h3>
        {% bibliography -f {{ site.scholar.bibliography }} -q @*[year={{y}}&&manuscript!=true] %}
        {%- endfor %}
        </div>
      </td>
    </tr>
  </tbody>
</table>

<script>
document.querySelectorAll('.pub-filters button').forEach(function (button) {
  button.addEventListener('click', function () {
    var filter = button.dataset.filter;
    document.querySelectorAll('.pub-filters button').forEach(function (other) {
      other.classList.toggle('is-active', other === button);
    });
    document.querySelectorAll('.pub-list .bibliography').forEach(function (list) {
      var shown = 0;
      list.querySelectorAll(':scope > li').forEach(function (item) {
        var tags = item.querySelector('[data-tags]').dataset.tags.split(';').map(function (tag) { return tag.trim(); });
        var match = filter === 'all' || tags.indexOf(filter) !== -1;
        item.hidden = !match;
        if (match) shown += 1;
      });
      list.hidden = shown === 0;
      var heading = list.previousElementSibling;
      if (heading && heading.classList.contains('section-year')) heading.hidden = shown === 0;
    });
  });
});
</script>
