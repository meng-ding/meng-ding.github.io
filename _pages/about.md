---
layout: barron
title: About
permalink: /
venue_tags: true
venue_year: true
hide_topic: true
---

<!-- About Section -->
<table class="section-table section-table--spaced">
  <tbody>
    <tr>
      <td class="section-cell">
        <h2 id="about">About</h2>
        <p>I am an Assistant Professor in the Department of Computer Science at UMass Boston. I received my Ph.D. in Computer Science and Engineering from the State University of New York at Buffalo (UB).</p>
        <p>My research interests lie in trustworthy AI, particularly privacy, interpretability, and accountability. More specifically, I am interested in: 1) Theoretical foundations of machine learning; 2) Privacy-preserving machine learning; 3) More recently, privacy and attribution in LLM agents.</p>
        <p><span class="highlight"><b>[Pinned]</b> I am always open to collaboration and looking for self-motivated students to work on research projects. If you are interested in student research projects, please fill out <a href="https://docs.google.com/forms/d/e/1FAIpQLSeJq5s0k9hq4JVzcSncTThK8tnairlgNBtb4XJMPyuEA-nZ8g/viewform?usp=dialog">this form</a> before reaching out. <b>Please do not email me directly without filling out the form first.</b></span></p>
      </td>
    </tr>
  </tbody>
</table>

<!-- Research Section -->
<table class="section-table">
  <tbody>
    <tr>
      <td class="section-cell">
        <h2 id="research">Research</h2>
        <p>My research centers on trustworthy AI, with three connected directions:</p>

        <div class="research-pillars">
          <div class="pillar pillar--discovery">
            <div class="pillar-title">📐 Theoretical Foundations</div>
            <div class="pillar-sub">How models learn, generalize, and forget</div>
            <div class="pillar-detail">Analyzing learning dynamics and generalization, from <a href="https://arxiv.org/abs/2604.19724">benign overfitting in adversarial training</a> to <a href="https://arxiv.org/abs/2405.17583">forgetting in continual learning</a>, alongside a geometric framework for <a href="https://openreview.net/forum?id=5sU32OCxgZ">test-time adaptation</a>.</div>
          </div>
          <div class="pillar pillar--mitigation">
            <div class="pillar-title">🔒 Privacy-Preserving Learning</div>
            <div class="pillar-sub">Learning from data without exposing it</div>
            <div class="pillar-detail">Developing and analyzing differentially private methods for <a href="https://arxiv.org/abs/2503.06009">ReLU regression</a>, <a href="https://arxiv.org/abs/2310.07367">sparse linear regression</a>, and <a href="https://arxiv.org/abs/2502.17515">RLHF</a>, and studying <a href="https://arxiv.org/abs/2410.03833">machine unlearning</a>.</div>
          </div>
          <div class="pillar pillar--threat">
            <div class="pillar-title">🔍 Privacy in AI Agents</div>
            <div class="pillar-sub">What agents remember, infer, and reveal</div>
            <div class="pillar-detail">Studying how sensitive information can surface in AI systems, from <a href="https://arxiv.org/abs/2610.24359">latent privacy risks across agent sessions</a> to <a href="https://arxiv.org/abs/2506.00759">cross-lingual privacy leakage in LLMs</a>.</div>
          </div>
        </div>
      </td>
    </tr>
  </tbody>
</table>

<!-- News Section -->
<table class="section-table">
  <tbody>
    <tr>
      <td class="section-cell">
        <h2 id="news">News</h2>
        {% assign news = site.news | sort: 'date' | reverse %}
        {% assign news_size = news | size %}
        <ul class="list-compact news-list">
          {% for item in news limit: 5 %}
          <li><span class="news-date">{{ item.date | date: "[%Y.%m]" }}</span> {{ item.content | remove: '<p>' | remove: '</p>' | strip }}</li>
          {% endfor %}
        </ul>
        {% if news_size > 5 %}
        <div id="hidden-news" class="is-hidden">
          <ul class="list-compact news-list">
            {% for item in news offset: 5 %}
            <li><span class="news-date">{{ item.date | date: "[%Y.%m]" }}</span> {{ item.content | remove: '<p>' | remove: '</p>' | strip }}</li>
            {% endfor %}
          </ul>
        </div>
        <span class="news-toggle" onclick="toggleNews()">Show more news</span>
        {% endif %}
      </td>
    </tr>
  </tbody>
</table>

<!-- Selected Publications Section -->
<table class="section-table">
  <tbody>
    <tr>
      <td class="section-cell">
        <div class="section-head">
          <h2 id="publications">Selected Publications</h2>
          <a class="section-chip" href="{{ '/publications/' | relative_url }}">All publications &rarr;</a>
        </div>
        <p class="pub-legend">* indicates equal contribution, &dagger; indicates corresponding author, and <u>underlined</u> names indicate students I (co-)supervised.</p>
        <div class="pub-annotated">
        {%- for t in site.data.topics %}
        <h3 class="section-topic">{{ t.key | escape }}</h3>
        {% bibliography -f {{ site.scholar.bibliography }} -q @*[selected=true&&topic={{t.key}}] %}
        {%- endfor %}
        </div>
      </td>
    </tr>
  </tbody>
</table>

<!-- Service Section -->
<table class="section-table">
  <tbody>
    <tr>
      <td class="section-cell">
        <h2 id="service">Service</h2>
        <ul>
          {% for service in site.data.services %}
          <li><b>{{ service.title }}</b>: {{ service.abbrs }}</li>
          {% endfor %}
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<!-- Invited Talks Section -->
<table class="section-table">
  <tbody>
    <tr>
      <td class="section-cell">
        <h2 id="talks">Invited Talks</h2>
        <ul class="list-compact">
          {% for talk in site.data.talks %}
          <li>{{ talk.text }}, {{ talk.year }}</li>
          {% endfor %}
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<!-- Research Support Section -->
<table class="section-table">
  <tbody>
    <tr>
      <td class="section-cell">
        <h2 id="support">Research Support</h2>
        <div class="support-grid">
          <a class="support-item" href="https://access-ci.org/" target="_blank" rel="noopener">
            <img class="support-logo" src="{{ '/assets/img/support/access-ci.svg' | relative_url }}" alt="NSF ACCESS logo">
            <span class="support-caption">NSF ACCESS</span>
          </a>
          <a class="support-item" href="https://lambda.ai/" target="_blank" rel="noopener">
            <img class="support-logo" src="{{ '/assets/img/support/lambda.svg' | relative_url }}" alt="Lambda logo">
            <span class="support-caption">Lambda</span>
          </a>
          <a class="support-item" href="https://www.umb.edu/" target="_blank" rel="noopener">
            <img class="support-logo" src="{{ '/assets/img/support/umass-boston.svg' | relative_url }}" alt="UMass Boston logo">
            <span class="support-caption">UMass Boston</span>
          </a>
        </div>
      </td>
    </tr>
  </tbody>
</table>
