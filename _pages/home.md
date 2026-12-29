---
layout: site
title: "Home"
permalink: /
---

## About me

I am a sea-going oceanographer working as a postdoctoral researcher at the University of Hawaiʻi at Mānoa under the supervision of [Prof. Hyodae Seo](https://www.hyodaeseo.com/). I primarily study upper ocean processes and air–sea interactions at small length and time scales.

[Read my story →](/about/)

<div class="photos">
{% include site/figure.html src="/images/web/Seo_Lab_2026.jpg" caption="With Prof. Hyodae Seo and the Seo Lab, UH Mānoa" %}
{% include site/figure.html src="/images/web/IMG_8423.jpg" caption="With Prof. Amit Tandon, colleagues and collaborators from WHOI, SMAST" %}
</div>

## Research

<div class="rows">
{% for s in site.data.studies %}
<a class="row" href="{{ '/research/' | relative_url }}#{{ s.anchor }}"><span class="body"><strong>{{ s.title }}</strong><span class="summary">{{ s.summary }}</span>{% include site/tags.html themes=s.themes %}</span><span aria-hidden="true">→</span></a>
{% endfor %}
</div>

{% include site/tools.html %}

## Recent papers

<ul class="papers">
{% for p in site.data.highlights %}
<li><a href="{{ p.url }}">{{ p.title }}</a><small>{{ p.journal }}</small></li>
{% endfor %}
</ul>
