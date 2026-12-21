---
layout: archive
title: "Torah Articles"
permalink: /publications/
author_profile: true
---

{% if author.googlescholar %}
  You can also find my articles on <u><a href="{{author.googlescholar}}">my Google Scholar profile</a>.</u>
{% endif %}

{% include base_path %}

<style>
.torah-index { display:grid; grid-template-columns:repeat(2, minmax(0, 1fr)); gap:1em; margin:1em 0 2em; }
.torah-index .torah-card { display:flex; flex-direction:column; padding:1em 1.15em .9em; background:#f7f8f8; border:1px solid #f2f3f3; border-left:3px solid #52adc8; border-radius:4px; transition:background .15s, border-color .15s, box-shadow .15s; }
.torah-index .torah-card:hover { background:#fff; border-color:#52adc8; box-shadow:0 2px 10px rgba(0,0,0,.07); }
.torah-index .torah-card h2 { font-size:.95em; line-height:1.35; margin:0 0 .35em; padding:0; border:0; }
.torah-index .torah-card h2 a { color:#494e52; text-decoration:none; }
.torah-index .torah-card h2 a:hover { color:#3e8296; }
.torah-index .torah-card .ex { flex:1; font-size:.78em; line-height:1.5; color:#7a8288; margin:0 0 .8em; }
.torah-index .torah-card .foot { display:flex; flex-wrap:wrap; align-items:center; gap:.45em .5em; font-size:.68em; }
.torah-index .torah-card .foot a.b { padding:0 .65em; line-height:1.8; font-weight:bold; color:#7a8288; text-decoration:none; background:#fff; border:1px solid #bdc1c4; border-radius:4px; }
.torah-index .torah-card .foot a.b:hover { color:#fff; background:#7a8288; border-color:#7a8288; }
.torah-index .torah-card .foot .m { color:#9aa0a5; }
.torah-index .torah-card .foot .m a { color:#52adc8; text-decoration:none; }
.torah-index .torah-card .foot .m a:hover { text-decoration:underline; }
.torah-index .torah-card .foot .m + .m::before { content:"·"; margin-right:.5em; color:#bdc1c4; }
@media (max-width:700px) { .torah-index { grid-template-columns:1fr; } }
</style>

<div class="torah-index">
{% for post in site.publications reversed %}
  <article class="torah-card">
    <h2><a href="{{ base_path }}{{ post.url }}">{{ post.title }}</a></h2>
    <p class="ex">{{ post.excerpt | markdownify | strip_html | strip }}</p>
    <div class="foot">
      <a class="b" href="{{ base_path }}{{ post.url }}">Read</a>
      <a class="b" href="{{ post.paperurl }}">Download</a>
      {% if post.venue %}<span class="m">{% if post.venueurl %}<a href="{{ post.venueurl }}">{{ post.venue }}</a>{% else %}{{ post.venue }}{% endif %}</span>{% endif %}
      {% if post.npages %}<span class="m">{{ post.npages }} pages</span>{% endif %}
    </div>
  </article>
{% endfor %}
</div>
