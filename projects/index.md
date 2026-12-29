---
title: Projects
nav:
  order: 2
  tooltip: Research Focus, Projects, Software, etc.
---

# {% include icon.html icon="fa-solid fa-wrench" %}Projects

{% include section.html %}


## Current Research Focus:

{% capture text %}

We are researching effective and efficient deep learning based computer vision models for plant disease identification. Traditional manual field scouting is laborious, time intensive, and can be prone to errors, using DL vision models to find diseases can speed up scouting and reduce error rates, helping to reduce the loss in yield and improve food production and security. The current focus is on improving model architectures, reducing model size and distributed learning.
{% include tags.html tags="Digital Agriculture, AICONV, GITRC" %}

{% endcapture %}

{%
  include feature.html
  image="images/projects/digital_agriculture.jpg"
  title="Digital Agriculture"
  text=text
%}
<!-- (Photo by Mark Stebnicki: https://www.pexels.com/photo/hand-holding-piece-of-plant-16678079/) -->

{% capture text %}

Research Focus 2 description text...

{% endcapture %}

{%
  include feature.html
  image="images/tomato.jpg"
  title="Distributed AI"
  flip=true
  style="bare"
  text=text
%}

{% capture text %}

Research Focus 3 description text...


{% endcapture %}

{%
  include feature.html
  image="images/team.jpg"
  title="Research Focus 3"
  text=text
%}

<!-- 
<p class="center">
  <a href="#open-source-resources">Jump to Open-Source Resources</a>
</p>
 -->


{% include section.html %}



## Current Projects at DNS Lab

<p class="center">
Current Projects carried out at DNS Lab include:
</p>

{% include search-info.html %}

{% include list.html component="card" data="projects" style="keuper" %}


{% include section.html %}


## Open-Source Resources

<p class="center">
Resource Category:
</p>

{% include tags.html tags="dataset, model, publication" %}

{% include search-info.html %}

{% include list.html component="card" data="open-source" %}
