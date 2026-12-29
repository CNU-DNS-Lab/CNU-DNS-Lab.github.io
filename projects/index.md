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

We are researching federated learning and distributed AI frameworks for privacy-preserving, scalable learning across decentralized data. Traditional centralized training requires pooling raw data in one place, which creates privacy, ownership, and bandwidth bottlenecks under non-IID conditions; federated learning lets edge nodes train collaboratively without sharing raw data, reducing yield loss and supporting food security. Our current focus is on adaptive clustering, sensitivity-aware fine-tuning, and balancing accuracy with network cost, as well as FL for speech recognition.   
{% include tags.html tags="Fed-Med, AICONV, GITRC" %}
{% endcapture %}

{%
  include feature.html
  image="images/projects/fedai.jpg"
  title="Distributed AI"
  flip=true
  style="bare"
  text=text
%}
<!-- Photo by Santhosh Kanthala: https://www.pexels.com/photo/futuristic-3d-network-structure-visualization-39612972/ -->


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
