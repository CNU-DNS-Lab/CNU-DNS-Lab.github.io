---
title: Projects
nav:
  order: 2
  tooltip: Software, datasets, and more
---

# {% include icon.html icon="fa-solid fa-wrench" %}Projects

{% include section.html %}


## Current Research Focus:

{% capture text %}

We are researching effective and efficient deep learning based computer vision models for plant disease identification. Traditional manual field scouting is laborious, time intensive, and can be prone to errors, using DL vision models to find diseases can speed up scouting and reduce error rates, helping to reduce the loss in yield and improve food production and security. The current focus is on improving model architectures, reducing model size and distributed learning.

<!-- {%
  include button.html
  link="research"
  text="See our publications"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%} -->

{% endcapture %}

{%
  include feature.html
  image="images/projects/digital_agriculture.png"
  <!-- link="research" -->
  title="Digital Agriculture"
  text=text
%}

{% capture text %}

For projects, code, datasets and other resources check the projects page.

{%
  include button.html
  link="projects"
  text="Browse our projects"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%}

{% endcapture %}

{%
  include feature.html
  image="images/tomato.jpg"
  link="projects"
  title="Our Projects"
  flip=true
  style="bare"
  text=text
%}

{% capture text %}

Meet the DNS Lab team.

{%
  include button.html
  link="team"
  text="Meet our team"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%}

{% endcapture %}

{%
  include feature.html
  image="images/team.jpg"
  link="team"
  title="Our Team"
  text=text
%}



{% include section.html %}



<p class="center">
  <a href="#open-source-resources">Jump to Open-Source Resources</a>
</p>

## Current Projects at DNS Lab

<p class="center">
Current Projects carried out at DNS Lab include:
</p>

{% include search-info.html %}

{% include list.html component="card" data="projects" style="keuper" %}

## Open-Source Resources

<p class="center">
Resource Category:
</p>

{% include tags.html tags="dataset, model, publication" %}

{% include search-info.html %}

{% include list.html component="card" data="open-source" %}
